# 从第一性原理拆解 `packages/schema`（`@earendil-works/pi-schema`）

读一个底层基础库，最容易迷失在 API 列表和代码细节里。本文换一种视角——**先忘掉 TypeBox、Ajv 和具体代码，从 AI Agent 系统最底层的物理与工程约束（第一性原理）出发**，一步步推导出 `packages/schema` 为什么必须长成现在这样，再把每一条推导一一落到真实源码上。

---

## 一、回归本质：Agent 里的 Schema 到底在解决什么根本矛盾？

在一个 AI Agent 系统中，数据流动的本质是**跨越一道不可逾越的边界**：

```mermaid
flowchart LR
    P["概率世界<br/>LLM 输出 / 外部 MCP / 网络 JSON<br/>(不可信、弱类型、常带软错误)"]
    B["边界：JSON Schema 引擎<br/>packages/schema"]
    D["确定性世界<br/>TypeScript 代码 / 本地工具 / SQLite<br/>(编译期强类型 + 运行期严契约)"]

    P -- "不可信数据 (unknown)" --> B
    B -- "可信类型值 (T) 或精准报错" --> D
    D -- "纯 JSON Schema 描述工具能力" --> P
```

把所有表象剥离干净，这个边界上只存在**三个不可再约简的基本对象**：
1. **纯数据契约（JSON Schema）**：大模型 API、MCP 协议、跨进程通信唯一共同认的“世界语”。
2. **编译期静态类型（TypeScript `T`）**：让工程师写工具 `execute(params)` 时有类型提示，写代码不出错。
3. **运行期未知值（`unknown`）**：真正流进来的原始数据，可能是合法的、轻微畸形的（如 `"42"` 代替 `42`），也可能是完全非法的。

因此，`packages/schema` 要解决的根本问题只有一句话：
> **如何在“安全沙箱（禁 `eval`）、低内存、纳秒级性能、LLM 容错”四重硬约束下，把“纯数据契约、静态类型、运行期校验与修复”统一到同一套极简机制里？**

下面我们从 **5 条不可动摇的工程公理** 出发，完整推导出 `packages/schema` 的全部架构。

---

## 二、从 5 条第一性原理公理，推导整个模块架构

### 公理 1：契约必须是“纯数据”，静态类型必须是“零运行时成本”

* **为什么？**
  Schema 要频繁序列化（`JSON.stringify`）发给大模型或跨进程传输，如果 Schema 对象挂满类实例、私有方法或循环引用，序列化和跨边界传递都会变得极其脆弱；同时，TypeScript 的类型系统只在编译期存在，不应该在运行期留下任何额外字节。
* **必然推导出的设计**：
  1. **Builder 只产普通 JSON 对象**：`builders.ts` 里的 `str()`、`int()`、`obj()`、`arr()`、`union()`、`recursive()` 返回的都是最纯粹的 JSON Schema 字面量对象（例如 `obj(...)` 默认生成 `{ type: "object", properties, required, additionalProperties: false }`）。
  2. **类型信息用“幽灵品牌”挂载**：通过 TypeScript 的 `declare const STATIC: unique symbol`，把类型 `T` 仅记录在类型系统的 `Schema<T>` 上，**运行时多一个属性都不存在**。
  3. **向后兼容也遵循“结构即类型”**：生态里还有大量用 TypeBox 1.x 写的 Schema。既然 TypeBox 对象在类型层面带有固定结构特征（`'~kind'`、`'~optional'`、`'~readonly'`、`'~unsafe'`），`typebox-static.ts` 直接用条件类型做结构匹配（Duck Typing），**完全不 `import "typebox"`**，就能让 `Static<typeof Type.Object(...)>` 推导出与 TypeBox 一模一样的静态类型。这一步让 `pi-ai`、`pi-agent-core`、`pi-durable` 彻底卸掉了 `typebox` 依赖。

---

### 公理 2：绝不能依赖 `eval` / `new Function`（安全约束），但性能不能退化回慢解释器（物理约束）

* **尖锐矛盾**：
  * 传统高性能 Schema 校验库（Ajv、TypeBox JIT）的核心原理是**动态拼 JS 代码字符串 + `new Function`**。但在浏览器、桌面 WebView、边缘运行时（如 Cloudflare Workers）的严格 CSP（内容安全策略）下，`eval` / `new Function` 会被直接禁止；而且大量 JIT 生成的函数会吃掉惊人内存（实测编译 **3,200 个独立 Schema**，TypeBox JIT 占用 **54.7 MB**）。
  * 如果退回到朴素的递归 AST 解释器，每次校验都要重新读 Schema 对象的键和关键字，性能又会断崖式下跌。
* **第一性原理破局——迎合 JS 引擎（V8）的真实执行物理规律**：
  既然不能在运行期生成 JS 源码，那就**在编译期把 Schema 一次性降维成“极简纯闭包 + 扁平整数指令表”**，把所有能在编译期算完的决策全部提前干掉：

  1. **零编译期状态残留（`compiler.ts`）**：每个生成的 `Check` 闭包只捕获自身运行所需的最小参数（边界、正则、子检查），**绝不捕获 `Compiler` 或 `Resolver`**。编译结束，编译期对象立刻被 GC 回收。结果：3,200 个编译后 Schema 从 54.7 MB 压到 **7.1 MB**。
  2. **为什么不直接循环调闭包，而要发明“叶子编号 `1..13`”？（`checks.ts`）**：
     在 V8 的物理执行模型里，数组里的多态间接函数调用（`checks[i](x)`）会导致调用点多态（megamorphic），无法内联；但**一个集中式的 `switch (code)` 可以被 V8 高效内联**。
     于是 `checks.ts` 用 `WeakMap<Check, Leaf>` 给 13 类高频原子检查登记 `(code, arg)`：
     * `1..6`：基础类型（`string` / `number` / `integer` / `boolean` / `null` / `always`）
     * `7`：原始 `const`（直接 `===`）
     * `8`：小型原始 `enum`（`<= 8` 项线性扫描）
     * `9`：多类型位掩码
     * `10 / 11`：整数 / 浮点数边界（`Bounds`）
     * `12`：字符串 Unicode 码点长度边界
     * `13`：字符串正则 `RegExp.test`
     在对象和数组的热循环中，命中叶子检查直接走 `leafOk(code, x, arg)` 的 `switch`，省去函数调用开销。
  3. **把对象校验做成 V8 隐藏类友好的扁平内存布局（`declaredObject`）**：
     * 每个对象 Schema 压成**单个扁平数组** `entries = [key, checkOrArg, flags, ...]`，`flags` 用位运算打包 `CODE(低4位) | REQUIRED(16) | INHERITED(32)`（其中 `INHERITED` 专门标记 `toString` 这类原型链同名属性）。
     * 遍历待校验对象时用 `for (const k in o)`，直接命中 V8 的 **Enum Cache**；并记住 `next = i + 3`，**优先按声明顺序探测下一个键**——绝大多数 JSON 对象键序与 Schema 一致，直接 O(1) 命中，乱序再回退线性查表。
  4. **把集合判定降维为位运算与 O(1) 标签分发**：
     * **位掩码（`TYPE_BITS`）**：为 10 种类型分配独立比特位（`string:1, number:2, integer:4, boolean:8, null:16, array:32, object:64, bytes:128, bigint:256, undefined:512`，整数占 `6`）。遇到 `anyOf`（如 `nullable(T)`），自动把所有裸类型分支合并为一次 `(typeBits(v) & mask) !== 0`（实测 `nullable` 属性提速 **45%**）。
     * **Tagged Union（`taggedCheck`）**：自动探测对象联合分支是否共享一个必填 `const` 鉴别字段（如 `kind: "text" | "image"`），直接按标签值分发而非逐个试错（实测提速 **30%**）。
  5. **没有 `$ref` 就不建索引（`resolver.ts`）**：大部分工具 Schema 根本没有 `$ref`，`Resolver` 只在遇到第一个 `$ref` 时才惰性扫描建表，单次编译耗时从 43 µs 直接砍半到 **21 µs**。

* **物理推演的最终验证**：在**零 `eval`** 的前提下，嵌套 Chord 参数校验达到 **409 ns**，反超 TypeBox JIT（**474 ns**）；递归 `$ref` 校验 **753 ns**；同时通过官方 `JSON-Schema-Test-Suite` 核心测试 **2,222 / 2,223**。

---

### 公理 3：99% 的校验是成功的，快路径绝不能为 1% 的失败路径买单

* **为什么？**
  校验器面临极端的不对称性：合法输入占绝大多数，它们只需要一个 `true`；只有失败输入才需要知道“错在 `/children/0/name`，违反了 `type`，期望 `string` 却收到 `integer`”。如果在主校验循环里维护路径栈、分配错误对象，99% 的正常请求都在白白制造 GC 垃圾。
* **必然推导出的设计（`validator.ts` & `explain.ts`）**：
  * **快路径 `check(value): value is T`**：纯布尔函数，正常通过时几乎零内存分配。
  * **慢路径 `errors(value): ValidationError[]`**：`Explainer` 实例**在首次校验失败时才惰性创建**（`this.explainer ??= new Explainer(...)`）。只要数据一直合法，慢路径代码和内存开销永远为 0。
  * **面向模型自愈的错误格式**：每条错误包含 `{ path, keyword, message }`，`path` 严格遵循 RFC 6901 JSON Pointer（转义 `~` → `~0`、`/` → `~1`），直接回填给 LLM 的 Tool Result 即可引导模型精准修正。
  * **组合门面 `validate(value)`**：把 `check` 和 `errors` 封装为 `{ ok: true, value } | { ok: false, errors }`，**严格不做任何数据修改**。

---

### 公理 4：“判断真假”与“修复脏数据”是两个正交职责，必须显式隔离

* **为什么？**
  * 在进程间契约、配置校验或存储写入场景，把 `"42"` 偷偷转成 `42` 是危险的——契约校验必须是非黑即白的严格判定。
  * 但在 LLM Tool Calling 入口，大模型天然是概率生成器：经常给可选参数填 `null`、把整数写成 `"10"`、把单元素数组写成单个元素。如果每次都打回让模型重来，既浪费 Token 又拖慢响应。
* **必然推导出的设计（`validator.ts` & `coerce.ts`）**：
  1. **能力在类型层显式隔离**：默认 `compile(schema)` 返回 `Validator<T>`，**根本没有 `coerce()` 和 `parse()` 方法**；只有显式传入 `{ coerce: true }` 才返回 `CoercingValidator<T>`。
  2. **按因果顺序分 3 个 Pass 执行容错转换**：
     * **Pass 1（清理可选 `null`）**：若属性可选且 Schema 不接受 `null`，递归删掉该 `null` 键（最先做，避免干扰后续类型判定）。
     * **Pass 2（关键字语义转换，对齐 TypeBox `Value.Convert`）**：按 JSON Schema 关键字处理 `number`/`integer`（截断小数）、`boolean`（`"true"`/`"1"`/`1`/`0`/`null`）、`bigint`（`"12n"`/数字/布尔）、`undefined`、`const`/`enum`、`anyOf` 分支，以及单值自动包装为单元素数组（元组 `prefixItems` 不包装）。
     * **Pass 3（Ajv 风格原始类型兜底）**：按 `type` 做最后一层原始类型转换。
  3. **Copy-on-Write（写时复制）**：`coerce()` 只克隆真正发生变动的路径；若整个输入无需修改，**直接原样返回原引用**，零多余拷贝。
  4. **`parse(value)` 的本质**：就是 `this.validate(this.coerce(value))`——先尽力修复，再严格验收，绝不放过修不好的非法值。

---

### 公理 5：外部 Schema 与输入不可信，校验器自身必须遵守数学真实且永不崩溃

* **为什么？**
  Agent 会动态挂载第三方 MCP Server，外部传来的 JSON Schema 可能存在悬空 `$ref`、嵌套相对 `$id` 或奇怪的 `multipleOf`；同时 JS 的 `number` 存在 `NaN`、`Infinity` 和 IEEE 754 浮点误差。校验器一旦自己抛异常，就会直接打断整个 Agent Loop。
* **必然推导出的边界防线**：
  1. **容忍悬空引用（`unresolvedRefs: "reject"`）**：`pi-ai` 校验工具参数时启用该选项——遇到解析不了的 `$ref`，编译期不抛异常，而是编译成一个“始终拒绝”的检查并在报错时清晰提示 `unresolved reference <ref>`。
  2. **相对根 `$id` 单次归约（修复 `#11697`）**：根 Schema 若带目录型相对 `$id`（如 `schemas/tool.json`），`Resolver` 统一从 `DEFAULT_BASE` 起步，所有遍历器只通过 `baseFor()` 应用一次 `$id`，杜绝相对 `$ref` 被拼接成 `schemas/schemas/tool.json` 的经典坑。
  3. **数学真实性**：
     * `num()` 拒绝 `NaN` 与 `Infinity`（JSON 规范中不存在非有限数）。
     * `isMultiple(v, d)` 专门修正浮点除法误差（例如 `0.0075 / 0.0001 === 74.99999999999999`）；涉及 `BigInt` 时走精确大整数取模，遇到除数 `0` 或小数安全返回 `false` 而非抛异常。
  4. **精确的 `undefined` 语义**：可选属性值为 `undefined` 视为缺席；**必填属性**显式设为 `undefined` 时，只有当该属性 Schema 明确接受 `undefined`（如 `Type.Undefined()`、`Unknown`、`Any`）才算合法，否则报 `missing`。

---

## 三、公理 → 源码文件映射全景图

把上面的 5 条公理映射回 `packages/schema/src/`，每个文件存在的理由就一目了然了：

| 源码文件 | 对应公理 | 核心职责 |
| :--- | :---: | :--- |
| `builders.ts` | 公理 1 | 声明式构造纯 JSON Schema 对象 + `STATIC` 零成本类型品牌（含 `obj` / `opt` / `nullable` / `recursive` / `unsafe` / `bytes` / `bigint`） |
| `typebox-static.ts` | 公理 1 | 零依赖读取 TypeBox 1.x 结构特征（`'~kind'` 等），完成静态类型无缝兼容 |
| `compiler.ts` | 公理 2 | 单遍编译器：Schema → 零状态残留纯闭包、扁平对象属性表、Tagged Union、位掩码合并 |
| `checks.ts` | 公理 2、5 | 原子检查工厂、`WeakMap` 叶子编号（`1..13`）内联分发、`TYPE_BITS`、`for...in` 声明序探测、精确 `isMultiple` 与 `deepEqual`（导出为 `equal`） |
| `resolver.ts` | 公理 2、5 | Draft 2020-12 & 7 的 `$id`/`$ref`/`$dynamicRef`/`$anchor` 惰性索引与 `unresolvedRefs: "reject"` |
| `annotations.ts` | 公理 2 | Draft 2020-12 `unevaluatedProperties` / `unevaluatedItems` 的已评估键/下标追踪 |
| `validator.ts` | 公理 3、4 | `Validator<T>`（`check`/`errors`/`validate`）与 `CoercingValidator<T>`（`coerce`/`parse`）快慢与严格/容错门面 |
| `explain.ts` | 公理 3 | 惰性构建的慢路径解释器，输出 RFC 6901 JSON Pointer 逐字段报错 |
| `coerce.ts` | 公理 4 | 面向 LLM 工具调用的 3-Pass 容错转换引擎（Copy-on-Write） |
| `formats/` | 可选扩展 | 独立子入口 `@earendil-works/pi-schema/formats`（按需引入，不污染核心包体积，含 `date`/`email`/`ipv4`/`ipv6`/`url`/`idna` 等） |
| `shared.ts` / `types.ts` / `index.ts` | 公共契约 | 跨 Schema 复用的 `RegExp` 缓存、公共接口定义与统一导出 |

---

## 四、最小实战代码：感受三者合一的用法

```typescript
import { arr, compile, int, obj, opt, recursive, str, type Static } from "@earendil-works/pi-schema";

// 公理 1：一份纯 JSON Schema，同时给出编译期静态类型
const ReadFileParams = obj({
  path: str({ minLength: 1, description: "文件路径" }),
  offset: opt(int({ minimum: 0 })),
  tags: opt(arr(str())),
});
type ReadFileInput = Static<typeof ReadFileParams>;
// => { path: string; offset?: number; tags?: string[] }

// 公理 2 & 3：零 eval 编译，快路径零分配 check，慢路径按需 errors
const strict = compile(ReadFileParams);
strict.check({ path: "a.ts" });         // true（带 TS 类型守卫）
strict.validate({ path: 123 });         // { ok: false, errors: [{ path: "/path", keyword: "type", ... }] }

// 公理 4 & 5：LLM Tool Calling 入口显式开启容错转换 + 悬空引用安全拒绝
const toolValidator = compile(ReadFileParams, { coerce: true, unresolvedRefs: "reject" });
toolValidator.parse({ path: "a.ts", offset: "10", tags: "core" });
// => { ok: true, value: { path: "a.ts", offset: 10, tags: ["core"] } }

// 递归结构（$id + $ref 自引用）
type Tree = { name: string; children: Tree[] };
const TreeSchema = recursive<Tree>("Tree", (self) => obj({ name: str(), children: arr(self) }));
```

在 Pi 全仓库中的实际落点：
* **`packages/ai`**：`validateToolArguments` 用 `{ coerce: true, unresolvedRefs: "reject" }` 守住大模型 Tool Call 入口。
* **`packages/agent` & `packages/durable`**：工具定义（`AgentTool` / `defineTool`）用 `Static<TParameters>` 推导参数类型，并用 `pi-schema` 校验 `structuredOutput`。
* **`packages/mcp` & `packages/chord`**：校验 MCP 配置/入参/出参以及 Chord 跨进程对象契约。

---

## 五、迁移到自研 Agent 项目的 3 条第一性原理准则

如果你准备用自己熟悉的技术栈（如 Java / Python / Go / TypeScript）搭建 Agent 引擎，可以直接带走这三条底线设计：

1. **把“严格校验”与“LLM 容错解析”拆成两个显式入口**：内部模块间用严格校验防脏数据扩散；面对 LLM 的 Tool Call 入口统一做可控的 Coercion（清可选 `null`、字符串转数字/布尔、单值包数组），能立竿见影降低模型工具调用失败率。
2. **报错是为 LLM 写的，不只是为人写的**：不要把一整段框架异常堆栈塞回上下文，只返回 `JSON Pointer 路径 + 规则名 + 简明期望值`，让模型一轮就能修好参数。
3. **默认假设外部工具 Schema 是脏的**：接入外部 MCP 工具时，Schema 注册和编译阶段绝不能因为某个工具带了悬空 `$ref` 或怪异关键字就把整个 Agent 进程弄崩，必须降级为单个工具调用期的受控拒绝。
