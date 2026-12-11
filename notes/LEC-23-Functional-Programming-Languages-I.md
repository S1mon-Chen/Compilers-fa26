# LEC 23 · 函数式语言（一）

SE3355 编译原理 · 2026 秋　[Functional Programming Languages (I) 课件（71 页）](../lectures/LEC-23-Functional-Programming-Languages-I.pptx)

页码按幻灯片顺序计数，封面为第 1 页。p.33–34 回顾寄存器分配和本讲前半部分，从 p.35 起，本文页码比课件页脚大 2。

## 一等函数与高阶函数（p.2–11）

函数可以在运行时创建、保存到变量、作为实参传递，也可以从另一个函数返回，这称为**一等函数**（first-class function）。**高阶函数**（higher-order function）描述的是某个函数的输入和输出，只要它接收函数或返回函数，就属于高阶函数。

例如，`map` 负责遍历列表，调用者提供“怎样变换一个元素”。课件把它写成一次接收一个参数的形式。

```text
map     : (α → β) → List α → List β
compose : (β → γ) → (α → β) → (α → γ)
compose(g)(f)(x) = g(f(x))

square(x) = x * x
squareAll = map(square)
squareAll([1, 2, 3]) = [1, 4, 9]
```

从 `Int`、`Bool` 等基本类型出发，可以用 `T₁ → T₂` 构造函数类型。箭头**右结合**，`A → B → C` 读作 `A → (B → C)`。所以把 `square` 传给 `map` 后，结果仍是函数，类型为 `List Int → List Int`。箭头左侧的括号也有含义，`map` 的第一个参数本身就具有 `α → β` 类型。

在类型环境 $\Gamma$ 中，`[FUN]` 把形参及其类型加入环境，用函数体的类型确定返回类型。`[APP]` 检查实参类型与形参类型是否相符。

$$
\frac{\Gamma, x:T_1 \vdash e:T_2}
     {\Gamma \vdash (\mathrm{fun}\ (x:T_1)\ \{e\}):T_1 \to T_2}
\;[\mathrm{FUN}]
\qquad
\frac{\Gamma \vdash f:T_1 \to T_2 \qquad \Gamma \vdash a:T_1}
     {\Gamma \vdash f(a):T_2}
\;[\mathrm{APP}]
$$

函数式风格倾向于用表达式产生结果、用不可变数据和高阶函数组合计算。如果一个纯表达式求值得到 `v`，就可以用 `v` 替换它来推导程序结果，这称为**等价推理**。多范式语言也能在一段程序中采用这种写法。

| 语言 | 课件中的例子 |
| --- | --- |
| Scala | 函数值配合不可变集合和模式匹配使用。 |
| JavaScript、Python | 对列表“保留正数，再乘以 `scale`”，前者写成 `xs.filter(x => x > 0).map(x => x * scale)`，后者可写成推导式 `[x * scale for x in xs if x > 0]`。 |
| Java | 若函数式接口 `IntOp` 的抽象方法是 `int apply(int x)`，则 `IntOp times10 = x -> x * 10` 从上下文获得目标类型，用 `times10.apply(3)` 调用。 |
| C++ | 每个 lambda 表达式有自己的匿名闭包类型。`auto times10 = [](int x) { return x * 10; };` 创建该类型的对象，`times10(3)` 得到 30。 |

## 为什么返回的函数还能读到外层变量（p.12–20）

顶层函数 `square(x) = x * x` 所需的数据全部来自实参，一个代码地址就足以让 `map` 调用它。C 的函数指针适用于这种情形。若把 `keep(x) = x > threshold` 交给 `filter`，不同调用可以选用同一段筛选代码，却需要各自的 `threshold`。C 回调接口可以为此另传一个上下文指针。

在**词法作用域**（lexical scope）下，从变量的使用处沿源码的嵌套层次向外查找，最近的同名绑定决定它指向谁。下面内层加法中的 `x` 指向 `makeAdder` 的形参。

```text
let makeAdder = fun x { fun y { x + y } } in
let add3 = makeAdder(3) in
add3(4)
```

1. 调用 `makeAdder(3)` 时，这次调用的 `x` 为 3。求值内层的 `fun y { x + y }` 会产生一个函数值。
2. `makeAdder` 返回后，它的栈帧已经退出。假如 `x` 只存在该帧中，而返回值只保存内层函数的代码地址，稍后执行加法时就找不到 3。
3. **闭包**（closure）把代码指针和执行该代码所需的定义时环境组成一个函数值，记作 `⟨code, env⟩`。`add3` 的环境保存 `x = 3`，调用时再传入 `y = 4`，结果为 7。

`add8 = makeAdder(8)` 与 `add3` 共享同一个代码入口，但 `add8(4)` 从自己的环境读出 8，得到 12。这里的运行时环境 `env` 提供具体的值或存储位置。前面的编译期类型环境 $\Gamma$ 记录的是 `x : Int`，供类型检查器判断 `x + y` 是否合法。

## 编译器怎样做闭包转换（p.21–32）

### 用自由变量确定捕获项（p.26–28）

一个变量在表达式中出现，却没有在该表达式内部绑定，它就是相对于该表达式的**自由变量**（free variable）。例如 `FV(fun y { x + y }) = {x}`，而 `FV(fun x { x + y }) = {y}`。对嵌套函数而言，编译器要为用到的外层绑定安排一条运行时可访问的路径。

| 表达式 | 自由变量集合 |
| --- | --- |
| 常量 `c`、变量 `x` | `FV(c) = ∅`，`FV(x) = {x}` |
| 二元运算 `e₁ + e₂`、函数应用 `f(a)` | 取各子表达式的并集，如 `FV(f(a)) = FV(f) ∪ FV(a)` |
| 函数 `fun x { e }` | `FV(e) − {x}` |
| 非递归绑定 `let x = e₁ in e₂` | `FV(e₁) ∪ (FV(e₂) − {x})` |

`let` 新引入的 `x` 只在主体 `e₂` 中可见。因此 `let x = a + 1 in x + b` 的自由变量是 `{a} ∪ ({x, b} − {x}) = {a, b}`。如果右侧写成 `x + 1`，右侧的 `x` 指向更外层的绑定，仍要保留在自由变量集合里。

### 从嵌套函数到显式的代码、环境和调用（p.21–24、29–32）

以 `makeAdder` 为例，**函数提升**（hoisting）给内层函数一个独立的代码入口。**闭包转换**（closure conversion）给该入口加上隐藏形参 `env`，把函数体中的自由变量读取改写为环境字段读取，并在原来创建函数值的位置构造闭包。下面是编译器生成的伪代码。

```text
makeAdder_inner(env, y):
    return env.x + y

makeAdder(x):
    env = alloc_env()
    env.x = x
    return ⟨makeAdder_inner, env⟩

call_closure(c, arg):
    code = c.code
    env = c.env
    return code(env, arg)
```

编译期只生成一份 `makeAdder_inner` 和相应的构造、调用指令。运行时每次执行 `makeAdder(x)`，才为本次的 `x` 建立环境并返回闭包。环境须活到返回的函数最后一次使用它。源程序的 `add3(4)` 改写为 `call_closure(add3, 4)`，展开就是 `makeAdder_inner(add3.env, 4)`。调用者只需遵守同一个协议，由代码入口解释与它配对的环境。

### 同一函数类型可以有不同的环境布局（p.25）

设 `x, a, b` 都是整数。`f(y) = x + y` 和 `g(y) = a * y + b` 都具有 `Int → Int` 类型，故 `if cond then f else g` 的两个分支类型一致。但 `f` 的环境只含 `x`，`g` 的环境含 `a, b`。若把具体布局写进闭包类型，两个分支就分别产生 `Closure<Env_f, Int, Int>` 和 `Closure<Env_g, Int, Int>`。课件中的做法是先按源语言规则完成类型检查，再对调用方隐藏具体环境类型，以统一的代码指针和不透明环境指针表示这个函数值。

## 一个闭包怎样调用另一个闭包（p.35–50）

```text
fun composeTwice(f) =
  let fun twice(x) = f(f(x))
  in fun (x) = twice(twice(x))
  end
```

`twice` 的自由变量是 `f`，返回的匿名函数的自由变量是 `twice`。这次捕获的值本身也是函数。先提升两个函数，再按依赖顺序构造它们的闭包。

```text
composeTwice_twice(env₁, x):
    f = env₁.f
    return call_closure(f, call_closure(f, x))

composeTwice_inner(env₂, x):
    twice = env₂.twice
    return call_closure(twice, call_closure(twice, x))

composeTwice(f):
    twice = ⟨composeTwice_twice, { f = f }⟩
    return ⟨composeTwice_inner, { twice = twice }⟩
```

令 `inc(x) = x + 1`、`g = composeTwice(inc)`。按统一的调用协议，无捕获的 `inc` 可以配一个空环境。执行完构造代码，`g` 能沿下图找到本次传入的 `inc`。

```mermaid
flowchart LR
    g["g 的闭包<br/>code = composeTwice_inner"] -->|env| e2["Env₂"]
    e2 -->|twice| t["twice 的闭包<br/>code = composeTwice_twice"]
    t -->|env| e1["Env₁"]
    e1 -->|f| i["inc 的闭包<br/>code = inc, env = ∅"]
```

若 `Env₂.twice` 只存代码地址，调用者就无法从它取出 `Env₁`，提升后的 `composeTwice_twice` 也就找不到 `f`。保存完整的 `twice` 闭包后，可以沿图手算 `g(10)`。

| 调用 | 取出的环境和计算 |
| --- | --- |
| `call_closure(g, 10)` | 进入 `composeTwice_inner(Env₂, 10)`，从 `Env₂.twice` 取出要调用两次的闭包。 |
| 第一次 `call_closure(twice, 10)` | 进入 `composeTwice_twice(Env₁, 10)`。取 `f = Env₁.f`，两次调用 `inc`，得到 `10 → 11 → 12`。 |
| 第二次 `call_closure(twice, 12)` | 复用同一闭包和 `Env₁`，得到 `12 → 13 → 14`。外层调用返回 **14**。 |

## 多层词法作用域怎样组织环境（p.51–52）

设 `outer(a)` 返回 `middle(b)`，后者又返回 `inner(c) = a + b + c`。`FV(inner) = {a, b}`。即便 `middle` 自己只负责构造 `inner`，它也要能取得 `a` 才能完成构造，所以 `FV(middle) = {a}`。两种布局都可以从 `middle.env = {a}` 出发。

| 布局 | 构造 `inner.env` | `inner` 怎样读到 `a` | 代价 |
| --- | --- | --- | --- |
| 平铺环境（flat environment） | `{a = middle.env.a, b = b}` | `env.a` | 读取直接。构造时要复制外层字段。 |
| 链接环境（linked environment） | `{b = b, parent = middle.env}` | `env.parent.a` | 复用父环境中的 `a`。读取多一次间接访问，父环境也要随之保持存活。 |

## 相互递归的闭包怎样构造（p.53–57）

`makeParity(limit)` 返回一对函数 `(even, odd)`。`even(0)` 返回布尔值 `limit`，`odd(0)` 返回 `not limit`。对正数，两者都把 `n - 1` 交给对方。分开看函数体，`even` 需要 `{limit, odd}`，`odd` 需要 `{limit, even}`。从整个递归组看，只有 `limit` 来自组外。如果要求先有对方的完整闭包才能构造自己的环境，选哪一个先构造都会卡住。

可以先为递归组**分配一个共享环境，再回填闭包**。下列伪代码中的空槽在返回给调用方之前就会填好。

```text
makeParity(limit):
    env = alloc_env(limit = limit, even = 未填, odd = 未填)
    even = ⟨makeParity_even, env⟩
    odd  = ⟨makeParity_odd,  env⟩
    env.even = even
    env.odd  = odd
    return (even, odd)

makeParity_even(env, n):
    if n == 0 then return env.limit
    return call_closure(env.odd, n - 1)

makeParity_odd(env, n):
    if n == 0 then return not env.limit
    return call_closure(env.even, n - 1)
```

例如 `even(2)` 经 `env.odd` 调用 `odd(1)`，再经 `env.even` 回到 `even(0)`，最终从同一环境读出 `limit`。这与处理递归类型 `IntList = Nil | Cons(Int, IntList)` 的顺序相似。类型检查器先建立 `IntList` 的类型身份，再补全构造器。这里则在运行时先取得 `env` 的地址，再把指回它的两个闭包填入字段。

## 可变绑定与各语言的捕获规则（p.58–71）

设 `x` 初值是 1，定义 `f = fun () { x }`，再把 `x` 改为 2。**按值捕获**在创建闭包时保存 1，此后 `f()` 返回 1。**共享绑定**让闭包访问外层赋值时更新的同一存储位置，故 `f()` 返回 2。语言也可以要求捕获的局部变量在初始化后不能重新赋值，此时两种方式读到的值相同。若该值是对象引用，闭包仍能观察到对象字段的变化。

| 语言 | 外层状态怎样共享 | 相互递归怎样表达 |
| --- | --- | --- |
| OCaml（p.61–62） | 普通 `let` 绑定不可变。`let count = ref 0` 创建可变单元，`inc` 执行 `count := !count + 1`，`get` 读取 `!count`。两者捕获同一个 `ref`。 | `let rec even n = ... and odd n = ...` 划定递归组，两个名字在两个函数体中都可见。 |
| C++（p.63–65） | `[x]` 按值，`[&x]` 按引用。`[x, &y]` 可逐项指定，`[=]`、`[&]` 设置默认方式。按引用捕获时，使用该引用的调用必须发生在所引用对象的生命周期内。 | 先声明两个 `std::function<bool(int)>` 变量 `even, odd`，再分别赋给它们按引用捕获对方的 lambda。在两者已赋值且仍然存活时调用。 |
| Java（p.66–67） | 捕获的局部变量必须是 `final` 或 *effectively final*。捕获 `Counter c` 时，`c` 可以一直指向同一对象，`inc` 与 `get` 通过该对象共享可变字段 `c.value`。 | 把 `even` 与 `odd` 写成同一局部类的两个方法。解析方法体时，两个成员名都已可见。 |
| Python（p.68–69） | 闭包在调用时读取外层绑定的当前值。用默认参数可以在每次创建函数时保存当时的值。 | `def` 执行时绑定函数名，函数体在调用时才查找对方。执行到互相调用的分支时，对方的名字必须已经绑定。 |

### C++ 计数器的生命周期（p.64）

若工厂函数返回的 lambda 引用了工厂的局部整数，工厂返回后该引用就悬空了。用初始化捕获 `[x = 0]` 把计数值保存在闭包对象里，`mutable` 允许每次调用时更新它。

```cpp
auto make_counter() {
    return [x = 0]() mutable { return ++x; };
}

int main() {
    auto next = make_counter();
    next();  // 1
    next();  // 2
}
```

### Python 循环中的三个函数（p.68）

在同一次 `make_funcs()` 调用里，每轮迭代给同一个局部绑定 `i` 赋值。循环结束后再调用闭包，它们都读到 2。

```python
def make_funcs():
    fs = []
    for i in range(3):
        fs.append(lambda: i)
    return fs

[f() for f in make_funcs()]  # [2, 2, 2]
```

把循环中的表达式换成 `lambda x=i: x`，得到的三个函数在无参调用时依次返回 `[0, 1, 2]`。每次创建函数都会求值默认参数表达式 `i`，函数体读取的是自己的形参 `x`。
