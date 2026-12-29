# `packages/schema`（`@earendil-works/pi-schema`）源码深度拆解

`packages/schema` 是 Pi 的**地基模块之一**，负责整个 Monorepo 中所有的 JSON Schema 构建、静态类型推导、运行时校验、错误信息解释以及面向大模型工具调用（Tool Calling）的参数容错类型转换（Coercion）。

---

## 一、为什么要自己造一个 Schema 引擎？

在引入 `packages/schema` 之前，Pi 主要依赖 **TypeBox**（以及类似 Ajv 的校验思路）。在 Agent 与跨端工作台（浏览器 / WebView / Cloudflare Workers / Node）的真实工程场景下，传统方案暴露出三个痛点：

1. **严格 CSP 环境禁用 `eval` / `new Function`**：TypeBox 和 Ajv 的高性能模式依赖动态代码生成（JIT），在严格内容安全策略（CSP）的浏览器、桌面 WebView 或边缘运行时中会被直接拦截。
2. **内存占用过大**：在多插件、多 MCP 工具场景下，系统可能同时持有数千个 Schema。实测编译 **3,200 个独立 Schema** 时，TypeBox JIT 占用 **54.7 MB** 内存，而 `pi-schema` 仅占用 **7.1 MB**。
3. **LLM 工具参数的容错刚需**：大模型输出 Tool Call 参数经常带“软错误”（例如给可选字段传 `null`、给数字字段传 `"42"`、给数组字段传单个元素），需要一套清晰可控、可按需开启的 Coercion 机制，以及对模型友好的 JSON Pointer 报错信息。

因此 `pi-schema` 的核心设计目标是：
* **零 `eval` / `new Function`**：一次性将 JSON Schema（完整支持 **Draft 2020-12** 和 **Draft 7**）编译为纯 JavaScript 闭包。
* **高合规性**：通过官方 `JSON-Schema-Test-Suite` 核心测试 **2,222 / 2,223**（完整套件 8,700+ 用例）。
* **逼近甚至超越 JIT 的性能**：经过内联分发与 V8 枚举缓存优化后，嵌套 Chord 参数校验从 535 ns 降至 **409 ns**（同期 TypeBox JIT 为 474 ns）；递归 `$ref` 校验达 **753 ns**；单次新 Schema 编译仅需 **21 µs**。
* **零外部依赖且平滑兼容 TypeBox 1.x**：不 `import "typebox"`，但 `Static<S>` 和校验/转换引擎都能直接吃下 TypeBox 构建的 Schema，从而让 `pi-ai`、`pi-agent-core`、`pi-durable` 彻底移除 `typebox` 依赖。

---

## 二、源码目录全景

`packages/schema/src/` 结构非常克制、职责边界清晰：

```text
packages/schema/src/
├── index.ts             # 对外统一导出入口（builders、compile、Validator、equal、types）
├── types.ts             # 核心接口（Check、CompileOptions、ValidationError、ParseResult 等）
├── builders.ts          # 声明式 Schema 构建器（str/num/int/bigint/obj/opt/union/recursive/unsafe 等）
├── typebox-static.ts    # 零依赖读取 TypeBox 1.x 类型形状的静态类型推导桥接层
├── compiler.ts          # 单遍 JSON Schema → 纯闭包编译器（含 Tagged Union 与位掩码优化）
├── checks.ts            # 原子检查闭包工厂、叶子编号内联分发（leafOk）、类型位掩码与 deepEqual
├── resolver.ts          # $id / $ref / $dynamicRef / $anchor URI 解析与惰性索引
├── annotations.ts       # Draft 2020-12 unevaluatedProperties / unevaluatedItems 注解追踪
├── validator.ts         # Validator<T> 与 CoercingValidator<T> 对外门面（check/errors/validate/coerce/parse）
├── explain.ts           # 慢路径错误解释器：按 RFC 6901 JSON Pointer 输出逐字段错误
├── coerce.ts            # 面向 LLM 工具参数的三阶段容错转换引擎（Copy-on-Write）
├── shared.ts            # 共享辅助工具（如跨 Schema 复用的 RegExp 缓存）
└── formats/             # 可选子入口 (@earendil-works/pi-schema/formats)
    ├── index.ts         # format 校验注册表（含 url、json-pointer-uri-fragment 等）
    └── typebox/         # 改编自 TypeBox (MIT) 的 RFC 格式校验器（date/email/ipv4/ipv6/idna 等）
```

---

## 三、核心架构与运行流水线

一个 Schema 从定义到校验/转换，在 `pi-schema` 中分为**编译期**与**运行期（快路径 / 慢路径 / 转换路径）**：

```mermaid
flowchart LR
    S["JSON Schema / Builders / TypeBox"] --> C["compile(schema, options)"]
    C --> R["Resolver<br/>(首个 $ref 时惰性建立索引)"]
    C --> COMP["Compiler<br/>(编译为纯闭包 + 叶子编号表)"]
    COMP --> V["Validator / CoercingValidator"]

    V --> FAST["快路径: check(val)<br/>纯布尔返回 / 零分配 / V8 内联 switch"]
    V --> SLOW["慢路径: errors(val)<br/>首次失败时惰性创建 Explainer<br/>输出 JSON Pointer 错误数组"]
    V --> COERCE["转换路径: coerce(val) / parse(val)<br/>(仅 coerce: true 时可用)<br/>3-Pass 容错转换 + Copy-on-Write"]
```

---

## 四、六大核心工程设计拆解

### 1. 纯闭包编译 + 零编译期状态残留（`compiler.ts` & `checks.ts`）
* 每个检查工厂函数只捕获自身运行所需的最小参数（例如边界值、正则对象、子检查数组），**绝不捕获 `Compiler` 或 `Resolver` 实例**。
* 编译完成后，整个编译期上下文可立刻被 GC 回收，这是 3,200 个 Schema 仅占 **7.1 MB** 内存的根本原因。
* `Resolver` 采用**惰性索引**：如果一个 Schema 从未出现 `$ref`，根本不会遍历建立引用表，从而把单个 Schema 的编译耗时从 43 µs 压到 21 µs。

### 2. 不用 `eval` 如何跑出 JIT 级速度？——叶子编号内联分发（`checks.ts`）
在 V8 中，循环里通过数组做多态函数调用（`checks[i](val)`）很难被内联优化；但**一个集中式的 `switch (code)` 可以被 V8 高效内联**。

`checks.ts` 的做法非常巧妙：
* 用 `WeakMap<Check, Leaf>` 给常见的“叶子检查”登记 `(code, arg)` 二元组（编号 `1 ~ 13`）：
  * `1 ~ 6`：基础类型（`string`、`number`、`integer`、`boolean`、`null`、`always`）
  * `7`：原始类型 `const`（直接 `x === arg`）
  * `8`：小型原始 `enum`（元素数 `<= 8` 时线性比对）
  * `9`：多类型位掩码（`(typeBits(x) & mask) !== 0`）
  * `10 / 11`：整数 / 浮点数范围边界（`Bounds` 对象）
  * `12`：字符串长度边界（按 Unicode code point 计数）
  * `13`：字符串正则（`RegExp.test`）
* 编译对象时，`Compiler` 把所有声明属性压平为**单个扁平数组** `entries = [key, checkOrArg, flags, ...]`，其中 `flags` 按位打包：
  * 低 4 位（`CODE = 15`）：叶子编号（`0` 表示非叶子，需调用闭包）
  * 第 5 位（`REQUIRED = 16`）：是否必填
  * 第 6 位（`INHERITED = 32`）：属性名是否与 `Object.prototype` 冲突（如 `toString`/`constructor`，命中时需用 `Object.hasOwn` 保护）
* **`declaredObject` 的两个 V8 亲和技巧**：
  1. 用 `for (const k in o)` 遍历输入对象键，直接命中 V8 的隐藏类 **Enum Cache**；
  2. 记录上一次命中的下标 `next = i + 3`，**优先按声明顺序探测下一个键**，顺序一致时直接 O(1) 命中，乱序时再回退线性查找。

### 3. 类型位掩码（`TYPE_BITS`）与 Tagged Union 优化
* **位掩码合并**：`checks.ts` 为 10 种类型分配了独立比特位：
  * `string(1)`、`number(2)`、`integer(4)`、`boolean(8)`、`null(16)`、`array(32)`、`object(64)`、`bytes(128)`、`bigint(256)`、`undefined(512)`。
  * 整数同时拥有 `number | integer`（`6`）。
  * 编译 `anyOf`（例如 `nullable(T)` 生成的 `{ anyOf: [T, { type: "null" }] }`）时，`compiler.ts` 自动把所有裸类型分支抽出来合并成一个位掩码，用一次 `(typeBits(v) & mask) !== 0` 搞定，实测可让 `nullable` 属性校验提速 **45%**。
* **Tagged Union（可辨识联合）**：如果 `anyOf` / `oneOf` 的所有对象分支都共享同一个必填 `const` 鉴别字段（如 `kind: "text" | "image"`），`compiler.ts` 自动编译为 `taggedCheck`，直接按标签分发到对应分支，实测提速 **30%**。

### 4. 快慢路径彻底分离（`validator.ts` & `explain.ts`）
* **`check(value): value is T`**：纯布尔快路径，正常通过的数据几乎零内存分配。
* **`errors(value): ValidationError[]`**：`Explainer` 实例是**首次校验失败时才惰性创建**的（`this.explainer ??= new Explainer(...)`），只要输入一直合法，永远不支付错误解释器的构建成本。
* **`validate(value): ParseResult<T>`**：组合 `check` 和 `errors`，返回 `{ ok: true, value } | { ok: false, errors }`，**不做类型转换**（严格区分于 `parse`）。
* **面向人类与模型的报错格式**：每条错误包含 `{ path, keyword, message }`，其中 `path` 严格遵循 RFC 6901 JSON Pointer（如 `/children/0/name`，自动转义 `~` → `~0`、`/` → `~1`），方便直接塞回 LLM 的 Tool Result 里让模型自我纠错。

### 5. 面向 LLM 工具参数的三阶段 Coercion（`coerce.ts`）
只有在调用 `compile(schema, { coerce: true })` 时才返回 `CoercingValidator<T>`，暴露 `coerce(value)` 和 `parse(value)`。`Coercer` 按顺序执行 **3 个 Pass**：

1. **Pass 1（清理可选 `null`）**：大模型常把未填写的可选参数输出为 `null`。若某属性是可选且其 Schema 不接受 `null`，则递归剥离该 `null` 属性。
2. **Pass 2（TypeBox `Value.Convert` 语义转换）**：按 JSON Schema 关键字执行精准转换：
   * `number` / `integer`：解析数字字符串（`"42"` → `42`，`integer` 会截断小数 `"3.5"` → `3`）；
   * `boolean`：`"true"`/`"false"`（不区分大小写）、`"1"`/`"0"`、`1`/`0`、`null` → `false`；
   * `bigint`：整数字符串（`"12"` / `"12n"`）、数字截断、布尔与 `null` → `0n`/`1n`；
   * `undefined`：`"undefined"`、`"null"`、`""`、`"0"`、`0`、`0n`、`false`、`null` → `undefined`；
   * `array`：单值自动包装为单元素数组（元组 `prefixItems` 除外，不自动包装）；
   * `const` / `enum` / `anyOf`：尝试按字面量或联合分支转换。
3. **Pass 3（Ajv 风格基础类型兜底转换）**：按 `type` 关键字做最后一层原始类型转换。

> **Copy-on-Write 原则**：`coerce()` 只拷贝真正发生改动的路径；如果整个输入无需任何转换，直接原样返回原对象引用，避免无谓深拷贝。

### 6. 零依赖兼容 TypeBox 静态类型（`typebox-static.ts`）
`builders.ts` 利用 TypeScript **纯类型级品牌**（`declare const STATIC: unique symbol`，运行时零字段）记录 Schema 对应的静态类型。
更巧妙的是，`Static<S>` 在条件类型中优先检测 TypeBox 1.x 的结构特征（`'~kind'`、`'~optional'`、`'~readonly'`、`'~unsafe'`）：
* 无需引入 `typebox` 依赖，就能对 `Type.String`、`Type.Number`、`Type.Integer`、`Type.Boolean`、`Type.Null`、`Type.Literal`、`Type.Array`、`Type.Object`（含 `Optional`/`Readonly`）、`Type.Union`、`Type.Record`、`Type.Enum`、`Type.Tuple`、`Type.BigInt`、`Type.Undefined`、`Type.Unsafe`、`Type.Unknown`、`Type.Any` 推导出与 TypeBox 完全一致的静态类型。
* 这使得下游业务/插件代码即使还在用 TypeBox 写工具定义，也能平滑迁移到 `pi-schema`。

---

## 五、核心 API 速查与用法示例

### 1. 常用 Builders
所有 Builder 返回的都是**纯 JSON Schema 普通对象**，可直接 `JSON.stringify` 发给大模型，且均支持 `title`、`description`、`examples`、`deprecated`、`default` 注解：

| Builder | 生成的 JSON Schema | 推导出的 `Static` 类型 |
| :--- | :--- | :--- |
| `str(opts)` / `num(opts)` / `int(opts)` / `bool(opts)` / `nul(opts)` | `{ type: "string" \| "number" \| ... }` | `string` / `number` / `boolean` / `null` |
| `lit(v)` / `oneOf([...])` | `{ const: v }` / `{ enum: [...] }` | 字面量类型 / 联合字面量 |
| `obj(props, opts)` | `{ type: "object", properties, required, additionalProperties: false }`（默认封闭，`{ open: true }` 允许额外字段） | `{ ... }` |
| `opt(schema)` | 标记 `obj` 中的可选字段 | `T \| undefined`（可选键） |
| `arr(item)` / `tuple([...])` / `map(val)` | `array` / `prefixItems` / `additionalProperties: val` | `T[]` / `[A, B]` / `Record<string, T>` |
| `union([...])` / `nullable(schema)` | `{ anyOf: [...] }` / `{ anyOf: [schema, { type: "null" }] }` | `A \| B` / `T \| null` |
| `bytes(opts)` / `bigint(opts)` | `{ type: "bytes" }` / `{ type: "bigint" }`（非 JSON 扩展类型） | `Uint8Array` / `bigint` |
| `recursive<T>(id, (self) => ...)` | 带 `$id: id`，内部 `self` 为 `{ $ref: id }` | `T` |
| `unsafe<T>(schema)` | 原样返回 `schema`（默认 `{}`） | `T`（不校验类型品牌） |

### 2. 编译、校验与容错解析示例

```typescript
import { arr, compile, int, obj, opt, recursive, str, type Static } from "@earendil-works/pi-schema";

// 1. 定义工具参数 Schema（同时获得 JSON Schema 与静态 TypeScript 类型）
const ReadFileParams = obj({
  path: str({ minLength: 1, description: "文件路径" }),
  offset: opt(int({ minimum: 0 })),
  tags: opt(arr(str())),
});
type ReadFileInput = Static<typeof ReadFileParams>;
// => { path: string; offset?: number; tags?: string[] }

// 2. 严格校验（不做转换）
const strict = compile(ReadFileParams);
strict.check({ path: "a.ts" });         // true（带类型守卫）
strict.validate({ path: 123 });         // { ok: false, errors: [{ path: "/path", keyword: "type", ... }] }

// 3. 容错解析（面向 LLM Tool Calling）
const lenient = compile(ReadFileParams, { coerce: true, unresolvedRefs: "reject" });
const res = lenient.parse({ path: "a.ts", offset: "10", tags: "core" });
// => { ok: true, value: { path: "a.ts", offset: 10, tags: ["core"] } }

// 4. 递归结构（如文件树）
type Tree = { name: string; children: Tree[] };
const TreeSchema = recursive<Tree>("Tree", (self) => obj({ name: str(), children: arr(self) }));
```

---

## 六、在 Pi 全仓库中的协同位置

* **`packages/ai`**：`validateToolArguments` 使用 `compile(schema, { coerce: true, unresolvedRefs: "reject" })` 校验并容错转换模型输出的 Tool Calls，避免悬空 `$ref`（常见于外部 MCP 工具 Schema）导致整个调用崩溃。
* **`packages/agent`**：`AgentTool<TParameters>` 使用 `Static<TParameters>` 为 `execute()` 和 `prepareArguments()` 自动推导 `params` 类型。
* **`packages/durable`**：内置工具定义（`defineTool`）与结构化输出（`structuredOutput`）全部由 `pi-schema` 校验。
* **`packages/mcp` & `packages/chord`**：用于 MCP 配置/入参/出参校验，以及 Chord 跨进程契约校验。

---

## 七、值得注意的边界细节与历史踩坑

读源码与提交记录时，有 4 个非常经典的工程边界细节值得重点留意：

1. **必填属性值为 `undefined` 的语义**：可选属性值为 `undefined` 视为缺失；但**必填属性**显式设为 `undefined` 时，如果其 Schema 本身允许 `undefined`（如 `Type.Undefined()`、`Type.Unknown()`、`Type.Any()`），则合法，否则报 `missing`。
2. **`num()` 拒绝 `NaN` 与 `Infinity`**：JSON 中不存在 `NaN`/`Infinity`，`num()` 在运行期会拒绝非有限数值。
3. **浮点数 `multipleOf` 精度陷阱与 `BigInt` 安全整除**：`checks.ts` 中的 `isMultiple` 专门处理了 IEEE 754 浮点误差（如 `0.0075 / 0.0001 === 74.99999999999999`）；涉及 `BigInt` 时改用精确大整数取模，且遇到除数为 `0` 或小数时安全返回 `false` 而非像 TypeBox 那样直接抛异常。
4. **相对根 `$id` 重复解析 Bug（#11697）**：如果根 Schema 的 `$id` 是带目录的相对路径（如 `schemas/tool.json`），`Resolver` 和各遍历器（`Compiler`/`Explainer`/`Coercer`）若各自应用一次 `$id`，会导致本地 `$ref` 解析到 `schemas/schemas/tool.json` 而失败。最终修复方案是将 `rootBase` 统一为 `DEFAULT_BASE`，由 `baseFor()` 在索引后只应用一次 `$id`。

---

## 八、给自研 Agent 项目的架构启发

回到本分支 `README.md` 的三个问题——**如果用自己的技术栈重写，核心设计该借鉴什么？**

1. **工具参数校验必须区分“严格校验”与“LLM 容错解析”**：内部服务契约用 `validate()`（零容错、零修改），面向大模型的 Tool Calling 入口统一走 `parse()`（开启 `coerce`，自动处理可选 `null`、数字字符串、单值转数组），能显著降低模型的工具调用重试率。
2. **错误提示要面向模型设计**：返回结构化的 `JSON Pointer + keyword + 人类可读 message`，直接回填给 LLM 的 Tool Error 消息，比抛出一长串堆栈更容易让模型一次改对。
3. **快慢路径分离 + 容忍外部脏 Schema**：外部 MCP 工具的 JSON Schema 质量参差不齐，支持 `unresolvedRefs: "reject"`（把无法解析的 `$ref` 编译为拒绝而非在注册阶段直接抛异常崩掉）是生产级 Agent 非常实用的防御设计。
