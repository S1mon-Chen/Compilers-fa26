# LEC 24–25 · 函数式语言（二）

SE3355 编译原理 · 2026 秋　[Functional Programming Languages (II) 课件（68 页）](../lectures/LEC-24&25-Functional-Programming-Languages-II.pptx)

[上一讲](LEC-23-Functional-Programming-Languages-I.md)用闭包 `⟨code, env⟩` 表示函数值。现在考虑连续两次求值 `f(3)`。即使两次调用拿到同一个闭包，若 `env` 中的计数器在第一次调用时被改写，第二次的结果就可能不同。编译器在什么条件下可以把第二次调用换成第一次的结果？

## 什么时候可以用值替换表达式（p.2–10）

**等价推理**（equational reasoning）允许在程序中用语义等价的表达式相互替换。判断一个表达式是否具有**引用透明性**（referential transparency），可以做一个替换测试。设 `e` 求得 `v`，将 `e` 替换为 `v`，整个程序的返回结果、外部效果和终止行为是否都保持不变？例如定义 `square(x) = x * x`，就可以逐步代换得到 `2 * square(3) + 1 = 2 * 9 + 1 = 19`。

**纯函数**的结果由输入决定，调用本身没有可观察的副作用。设全局变量 `counter` 初值为 0，下面的 `f` 每次先递增它，再返回 `x + counter`。

```text
f(x) {
    counter := counter + 1
    return x + counter
}
```

连续调用两次 `f(3)`，得到 4 和 5。即便只把第一次调用换成它的正确返回值 4，第二次调用也会因为少做了一次递增而得到 4。要保留这段计算，可以把**旧状态作为输入，新状态和结果一起返回**。

```text
step(x, n) =
    let n' = n + 1 in (x + n', n')

(a, n1) = step(3, 0)     // (4, 1)
(b, n2) = step(3, n1)    // (5, 2)
```

现在 `step(3, 0)` 总能替换成 `(4, 1)`，下一步也能从这个二元组里取得正确的 `n1`。测试时可以直接指定初始状态。运行时可以缓存相同输入的结果，而两次有状态依赖的调用仍须按依赖顺序执行。

## 从符号求导到高阶函数（p.11–15）

Fortran 面向数值计算，用数组、循环和赋值描述计算步骤。Lisp 面向符号计算，公式的每个子树仍是公式，程序可以按树的形状递归定义。例如对 `x` 求导，遇到变量 `x` 返回 1，遇到常数返回 0，遇到和式则有 `D(u + v, x) = D(u, x) + D(v, x)`。

Lisp / Scheme 支持高阶函数，也允许副作用。ML 发展了静态类型推断和代数数据类型，Haskell 结合了纯函数与惰性求值。Scala、F#、Clojure 以及加入 lambda 的 Java 和 C++ 都能把遍历与具体处理规则分开。例如下面的 Java 代码只给出筛选和转换规则，库可以在一次遍历中完成两步。

```java
xs.stream()
  .filter(s -> s.length() > 3)
  .map(String::toUpperCase)
  .toList();
```

高阶函数让规则可以组合。至于把两次遍历合成一次是否安全，还要看规则执行时有没有可观察的效果。

## 语言怎样约束状态与效果（p.16–25）

重新赋值可能让同名变量在不同时间表示不同的值。通过别名修改共享对象，其他引用也能看到变化。读时钟、取随机数或执行 I/O 还会引入外部状态。课件用四种设计说明编译器可以在哪一步发现或排除这些影响。

| 设计 | 编译器检查什么 | 例子 |
| --- | --- | --- |
| PureFunTiger（p.17） | 从文法删除赋值、`while`、`for` 和顺序表达式，解析器不再构造这些 AST 节点。 | 用递归代替循环，把每轮的状态作为实参传给下一轮。 |
| Haskell（p.18–22） | 绑定不可变。语义分析检查同一作用域中的重复定义，更新表达式产生新值。 | `a2 = a1 { balance = 110 }` 保留了原来的 `a1`。 |
| Koka（p.23） | **效果类型**（effect type）记录除正常返回外可能发生的行为。检查器比较推断的效果和声明允许的效果。 | 若 `divide : (int, int) → exn int`，调用它且未处理异常的 `bad` 也带有 `exn`。把 `bad` 声明为保证正常返回的 `total` 会报错。 |
| Clean（p.24） | **唯一性类型**（uniqueness typing）保证对某个对象只有一条仍可使用的引用。消费它后，旧引用不能再用。 | 给定 `a : *Array Int`，执行 `a1 = SetArray a 1 42` 后再读 `a.[1]` 会报错。旧值已不可观察，编译器可以原地复用存储。 |

### 不可变绑定在哪一步检查（p.18–19）

```haskell
a1 = Account { balance = 100 }
a2 = a1 { balance = 110 }
```

此时 `balance a1` 仍为 100，`balance a2` 为 110。若把第二行换成 `a1 = Account { balance = 110 }`，两行单独看都符合绑定的文法，解析器都能产生 `Bind(a1, exp)`。到[名字解析](LEC-8-AST&Name-Resolving.md)时，第一次定义已把 `a1` 加入当前作用域的符号表，第二次定义才暴露出冲突。

### 插入 11 需要复制整棵树吗（p.20–22）

在二叉搜索树 `t` 中插入键 `k`。若 `k < t.key`，命令式写法会改写 `t.left`。函数式写法先递归得到新左子树，再构造 `Tree(t.key, t.binding, 新左子树, t.right)`，直接沿用原来的右子树。向右插入同理。若键已存在，只需在该处替换绑定并保留两个子树，再沿原路重建祖先。

```text
          t                         t'
         12                        12'
        /  \                      /   \
       7    31 #A                7'    31 #A
      / \                       /  \
  3 #B   10                 3 #B    10'
                                       \
                                        11
```

查找 11 走过 `12 → 7 → 10`，最后落在 `10` 的空右子树。先创建 11，再依次构造 `10'`、`7'`、`12'`。撇号表示新节点，键值不变。图中两处 `#A` 指向同一个 31，两处 `#B` 指向同一个 3。**本次只分配 4 个节点**，从旧根仍能访问更新前的树。

这种更新后仍可访问旧版本的数据结构称为**持久化数据结构**（persistent data structure）。在上面的二叉搜索树中，若插入一个新键时经过 $d$ 个已有节点，利用**结构共享**就只需分配 $d+1$ 个节点。Roslyn 的不可变语法树、Git 中未变目录的 tree 对象和 Spark IndexedRDD 的基数树都利用了相同的共享思路。

## I/O 的先后顺序从哪里来（p.26–38）

### 用 World 串起状态版本（p.27–30）

输入流为 `"ab"` 时，连续两次 `getchar()` 依次得到 `'a'`、`'b'`。输出操作则说明**只比较返回值会漏掉效果**。普通的 `print("A")` 每次都返回 `()`，若把调用换成 `()`，屏幕上就少了一个 A。

仿照计数器，可以把外部状态也纳入计算。`World` 是表示外部状态版本的抽象令牌，传递它无需复制整个世界。

```text
putChar : Char × World → World
w1 = putChar('A', w0)
w2 = putChar('B', w1)
```

第二次输出需要第一次产生的 `w1`，这条**数据依赖**确定了输出顺序。若两次都传 `w0`，就没有表达出 B 必须在 A 之后。若由程序员手动传递状态，连输出一句问候语的 `greet` 都要接收 `World`，把每次输出后的新版本传给下一次输出，再返回最后的版本。

### 把求值上下文写成函数（p.31–33）

**续延**（continuation）描述当前计算得到结果后，程序接下来要做的事。直接风格中，这部分信息隐含在表达式结构和调用栈中。把完整计算写成 `E[e]`，抽走当前表达式 `e` 就得到带一个空位的**求值上下文** `E[ ]`。若 `e` 求得 `v`，接下来求值 `E[v]`，可把这一步写成函数 `k(v) = E[v]`。

```text
完整计算    2 * square(3) + 1
当前计算    e    = square(3)
求值上下文  E[ ] = 2 * [ ] + 1
续延        k(v) = 2 * v + 1
代入结果    k(9) = 19
```

用于 I/O 时，`print("A", k)` 表示输出 A 完成后才把控制权交给 `k`。用状态传递来解释，执行 `k` 时外部状态已从 `w0` 变为 `w1`。源程序只需指定后续计算。

### 输入和输出需要怎样的续延（p.34–38）

```text
type Consumer<T> = T → Answer
type Cont        = () → Answer

getchar : Consumer<Char> → Answer
print   : (String, Cont) → Answer
exit    : Cont
```

- **输入**产生字符。`getchar` 接收一个 `consumer`，读到字符后由运行时调用 `consumer(c)`。例如 `getchar(fun c { if isDigit(c) then useDigit(c) else exit() })` 把分支写在续延里，两条路径都产生 `Answer`。
- **输出**完成后没有新数据要传，调用无参的 `next()` 即可。`exit` 本身就是一个 `Cont`，调用 `exit()` 才得到 `Answer`。

## 从 Answer 到屏幕上的 AB（p.39–44）

`World` 描述外部状态到了哪一步，`Answer` 描述接下来要执行什么操作。课件用带标签的结构体表示 `Answer`，其中的闭包保存操作完成后的计算。下面用三个构造器简写该结构体。

```text
exit()            = STOP
print(s, k)       = WRITE(s, k)
getchar(consumer) = READ(consumer)
```

**调用这三个接口函数时只构造数据。** 运行库的 `run` 检查标签，执行对应的外部操作，再调用闭包取得下一个 `Answer`。

```text
run(a):
    loop:
        match a:
            WRITE(s, next):
                runtime_print(s)
                a = call_closure(next)
            READ(consumer):
                c = runtime_getchar()
                a = call_closure(consumer, c)
            STOP:
                runtime_exit()
```

以连续输出 A、B 为例，源程序把第二次输出放在第一次的续延里。

```text
print("A", fun () {
    print("B", fun () { exit() })
})
```

按上一讲的闭包转换，把两个匿名函数提升成 `k1`、`k2`。这里把 `K2` 放在静态可访问的位置，两个闭包都无需捕获局部变量。

```text
k2(env) = exit()
K2      = ⟨k2, ∅⟩
k1(env) = print("B", K2)
K1      = ⟨k1, ∅⟩

run(print("A", K1))
```

| `run` 本轮收到的值 | 运行库执行的操作 | 怎样获得下一条请求 | 屏幕内容 |
| --- | --- | --- | --- |
| `WRITE("A", K1)` | 输出 A | `call_closure(K1)` 求值 `print("B", K2)`，得到 `WRITE("B", K2)`。 | `A` |
| `WRITE("B", K2)` | 输出 B | `call_closure(K2)` 求值 `exit()`，得到 `STOP`。 | `AB` |
| `STOP` | 结束程序 | 不再调用续延。 | `AB` |

`k1` 返回时屏幕上仍然只有 A。直到 `run` 在下一轮处理 `WRITE("B", K2)`，屏幕上才出现 B。对 `READ` 也可以这样区分职责。运行库负责读字符，编译器生成的闭包决定是否走 `useDigit` 分支。

## 从一个续延到整个程序的 CPS（p.45–48）

**续延传递风格**（Continuation-Passing Style，CPS）把“结果交给谁”写进每个函数的调用约定。若直接风格的函数 `f` 接收 `A` 并返回 `B`，CPS 版本额外接收一个能处理 `B` 的续延。

```text
f     : A → B
f_cps : (A, B → Answer) → Answer

直接风格    return v
CPS         k(v)
```

例如 `g(f(x))` 的最终结果要交给 `done`。先算 `f(x)`，拿到 `y` 后还要算 `g(y)`，因此传给 `f_cps` 的续延要包含对 `g_cps` 的调用。

```text
f_cps(x, fun y { g_cps(y, done) })
```

现在程序可以像处理其他函数值一样保存、选择或丢弃续延。

| 控制流 | 怎样处理续延 |
| --- | --- |
| 顺序执行 | 得到 `v` 后立即调用 `k(v)`。 |
| 异步 I/O | `readAsync(fd, k)` 保存 `k = fun data { parse(data) }`，事件循环继续处理其他任务。数据到达后调用 `k(data)`。 |
| 异常处理 | `divide_cps(10, 0, k_ok, k_exn)` 遇到零除，直接调用 `k_exn(DivByZero)` 进入 `handle`，跳过 `k_ok(x) = use(x)`。 |
| 回溯 | 保留多个候选续延，当前路径失败时选择另一条路径继续。 |

## Haskell 怎样把 I/O 组合起来（p.49–53）

可以把一次带状态的计算封装成一个**动作**（action），作为值传递和组合。以计数器为例，类型为 `CounterAction a` 的动作接收旧计数值，返回一个类型为 `a` 的结果和新计数值。把 `inc` 的新状态交给 `readCounter`，后者就能读到 11。

```text
CounterAction a = Int → (a, Int)
inc(n)          = ((), n + 1)
readCounter(n)  = (n, n)

inc(10)          = ((), 11)
readCounter(11)  = (11, 11)
```

把计数值推广到外部状态，可以用 `IO a ≈ World → (a, World)` 理解 Haskell 的 I/O。这里的 `World` 只用于解释语义。源码里的 `getChar` 具有 `IO Char` 类型，表示执行后能得到字符的动作。`putChar` 接受字符并构造一个输出动作。

```haskell
-- getChar :: IO Char
-- putChar :: Char -> IO ()

main :: IO ()
main = getChar >>= (\c -> putChar c)
```

`>>=`（bind）在 `IO` 上的类型是 `IO a → (a → IO b) → IO b`。左边是一个动作 `m`，右边是根据结果构造下一个动作的函数 `k`。用 `⟦m⟧` 表示动作 `m` 对应的状态变换，可以展开这个组合。

```text
⟦m >>= k⟧(w0) =
    let (v, w1) = ⟦m⟧(w0)
    in  ⟦k(v)⟧(w1)
```

读入 `'A'` 后，`v` 是 `'A'`，`w1` 是已经消耗该字符的外部状态。`k('A')` 构造动作 `putChar 'A'`，该动作从 `w1` 开始执行。**`k` 接收字符，`k` 产生的动作接收新状态**。用 `do` 记法可以把这两个动作按执行顺序写出来。

```haskell
main = do
  c <- getChar
  putChar c
```

回看这三种表示，CPS 用续延参数指定下一步，Haskell 在类型上区分动作 `IO a` 与其结果 `a`，用 `>>=` 组合动作，Koka 则用效果类型检查一次调用可能发生哪些效果。

## 纯函数给优化器提供了哪些依据（p.54–61）

### 内联怎样消去闭包（p.55–56）

`composeTwice` 在本讲 p.56 的定义是 `fun f { fun x { f(f(x)) } }`，只应用两次 `f`。[LEC 23](LEC-23-Functional-Programming-Languages-I.md) 中同名的例子先定义 `twice(x) = f(f(x))`，再计算 `twice(twice(x))`，共应用四次 `f`。因此同样取 `inc(x) = x + 1`、输入 10，本讲算出 12，上一讲算出 14。

```text
   let g = composeTwice(inc) in g(10)
⇒  let g = fun x { inc(inc(x)) } in g(10)    // 内联 composeTwice
⇒  inc(inc(10))                              // 内联 g
⇒  (10 + 1) + 1                              // 内联 inc
⇒  12                                        // 常量折叠
```

内联让优化器在调用位置看到了具体函数体和已知的函数实参。上例中 `g` 的唯一一次调用也被展开，运行时就无需为它分配闭包、读取环境或执行间接调用。

### 常量传播、GVN 与 CSE（p.57–59）

- 做**[常量传播](LEC-14-Global-Optim-I.md)**时，已知 `r = { a = 5, b = 7 }`，接着求值 `t = f(r)`。若 `f` 能通过别名改写字段，调用前的事实可能在此失效。若 `r` 不可变且 `f` 纯，调用后仍能把 `y = r.a + r.b` 折叠成 `y = 12`，同时保留后续需要的 `t`。
- **[全局值编号与公共子表达式消除](LEC-15-Global-Optim-II.md)**也适用于纯函数。对两次调用 `t1 = normalize(xs)` 和 `t2 = normalize(xs)`，GVN 用 `Call(normalize, VN(xs))` 查表。若 `xs` 的值编号相同，两次调用就能得到相同的值编号。若 `t1` 的定义支配第二次调用且值仍可用，CSE 可将第二次调用改写成 `t2 = t1`。

调用函数值 `f` 时，查表键要包含 `VN(f)`。例如 `makeAdder(3)` 和 `makeAdder(8)` 返回的闭包共享代码入口，却捕获了不同的数。若键里只放代码地址和实参 4，就会把结果 7 和 12 错误地合并。

### 消除中间列表与融合的条件（p.60–61）

严格求值下，`sum(map square (filter even xs))` 先构造偶数列表，再构造平方列表，最后求和。若 `xs = [1, 2, 3, 4]`，过程是 `[2, 4] → [4, 16] → 20`。两个中间列表都只供下一步消费，可以用**中间数据结构消除**（deforestation）把三次遍历融合成一次。

```text
acc = 0
for x in xs:
    if even(x):
        acc = acc + square(x)
return acc
```

融合可能改变调用顺序。设 `g`、`f` 在返回计算结果的同时还各自打印函数名，按从左到右的严格求值顺序比较下面两个程序。

| 表达式 | 调用顺序 | 打印结果 |
| --- | --- | --- |
| `map f (map g [1, 2])` | `a = g(1) → b = g(2) → f(a) → f(b)` | `ggff` |
| `map (fun x { f(g(x)) }) [1, 2]` | `a = g(1) → f(a) → b = g(2) → f(b)` | `gfgf` |

即便两边返回的列表完全相同，输出也变了。对这个有限列表，若 `f`、`g` 都纯且正常终止，逐元素组合就能保留结果并消除中间列表。

## 无副作用的计算一定能删吗（p.62–66）

设 `loop()` 没有副作用，却永远不会返回。严格求值下，`let x = loop() in 0` 会先执行 `loop()`，永远到不了 0。若仅凭 `x` 没有使用点就删除这个绑定，程序会立即返回 0。**终止性也是可观察行为**，删除计算时还要考虑语言的求值策略。

| 求值策略 | `let x = loop() in 0` | `let x = expensive() in x + x` |
| --- | --- | --- |
| 按值调用（call-by-value） | 建立绑定时求值，不终止。 | 先计算一次，再用这个值做加法。 |
| 按名调用（call-by-name） | 从未需要 `x`，返回 0。 | 每次用到 `x` 都重新计算，共两次。 |
| 按需调用（call-by-need） | 从未需要 `x`，返回 0。 | 第一次需要时计算，第二次读缓存，共一次。 |

这里假定 `expensive()` 正常返回。**惰性求值**（lazy evaluation）通常用按需调用实现，既把求值推迟到第一次需要结果时，又让后续使用共享结果。运行时可以让 `x` 指向一个 **thunk**，其中记录求值状态和一段捕获了所需环境的代码。下面是单线程下的简化实现。

```text
x = Thunk { state = Unevaluated, code = fun () { expensive() } }

force(t):
    if t.state == Unevaluated:
        t.value = t.code()
        t.state = Evaluated
    return t.value
```

求值 `x + x` 时，两次 `force(x)` 访问同一个 thunk。第一次把结果写回，第二次直接取值。若 `x` 从未被使用，连第一次 `force` 也不会发生。这与 CSE 的区别在于，CSE 需要证明两处表达式等值，按需调用则让同一个绑定的所有使用点共享一份计算。

## 延伸方向（p.67–68）

- 研究**函数式编译器**，可以比较 ANF、CPS、SSA 和 GHC Core 对求值顺序和控制流的表示，再看函数特化、部分求值和超编译（supercompilation）怎样利用已知输入。
- 研究**惰性运行时**，可以从 thunk 的共享继续追踪图归约、循环求值检测（black hole detection）和空间泄漏（space leak）。
- 研究**控制流与并行计算**，可以考察协程、生成器如何保存和恢复续延，以及缺少共享写入冲突的独立计算如何并行调度。
