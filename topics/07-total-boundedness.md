# 专题二　完全有界性、有限 $\varepsilon$ 网与紧性

> 证明一个集合列紧，能不能先证明它具有有限 $\varepsilon$ 网？什么时候应该优先考虑这种方法？

当然可以，但这里涉及一个非常重要的条件——**完备性**。

## 一、从一个最简单的例子理解完全有界性

考虑实数轴上的三个集合：

$$
A=[0,1],\qquad B=(0,1),\qquad C=\mathbb R.
$$

现在给定 $\varepsilon=0.1$，我们希望找到有限多个点，使得集合中的每一个元素与某个选取的点之间的距离都小于 $0.1$。

对于 $A$，可以取

$$
0,0.1,0.2,\ldots,0.9,1.
$$

对于 $B$，也可以取

$$
0.05,0.15,\ldots,0.95.
$$

但是对于整个实数轴 $\mathbb R$，无论选择多少个有限的点，总能找到一个足够大的实数，远离这些点。

因此前两个集合有有限 $0.1$ 网，第三个集合没有。

如果我们将精度从 $0.1$ 提高到 $0.01$，乃至任意小的正数，前两个集合仍然具有有限网。

这就引出了完全有界性的定义。

### 1. 有限 $\varepsilon$ 网

设 $(X,d)$ 是度量空间，$A\subset X$。

若存在有限多个点 $x_1,\ldots,x_N\in A$，使得

$$
A\subset\bigcup_{i=1}^{N}B(x_i,\varepsilon),
$$

则称 $\{x_1,\ldots,x_N\}$ 是 $A$ 的一个有限 $\varepsilon$ 网。

用量词表示就是

$$
\forall x\in A,\quad
\exists i\in\{1,\ldots,N\},
\quad d(x,x_i)<\varepsilon.
$$

有些教材允许网点取在环境空间 $X$ 中，这不影响完全有界性的判定，必要时将覆盖半径先缩小一半即可。

### 2. 完全有界

若对任意 $\varepsilon>0$，集合 $A$ 都存在有限 $\varepsilon$ 网，则称 $A$ 完全有界（全有界）。

即

$$
\boxed{\forall\varepsilon>0,\ \exists x_1,\ldots,x_N\in A,\quad
A\subset\bigcup_{i=1}^N B(x_i,\varepsilon).}
$$

这里的 $N$ 可以依赖于 $\varepsilon$。

从逼近的角度看，完全有界意味着：

**无论要求多高的精度，总可以用有限多个元素近似整个集合。**

## 二、有界和完全有界究竟差在哪里？

普通有界性只要求

$$
\exists R>0,\quad A\subset B(x_0,R).
$$

完全有界性则要求任意小的半径都能实现有限覆盖。

在有限维赋范空间中，这两者等价。

但在无穷维空间中，两者有着本质的区别。

### 例 1　$\ell^2$ 中的标准单位向量集合

令

$$
A=\{e_1,e_2,\ldots\}\subset\ell^2.
$$

由于 $\|e_n\|_2=1$，所以 $A$ 有界。

另一方面，对任意 $n\neq m$，有

$$
\|e_n-e_m\|_2=\sqrt2.
$$

现在取 $\varepsilon=\frac12$。

任意一个半径为 $\frac12$ 的开球，至多包含一个 $e_n$。

否则，若同一个球同时包含 $e_n,e_m$，由三角不等式，

$$
\|e_n-e_m\|\leq\|e_n-x\|+\|x-e_m\|<1,
$$

矛盾。

因此，无论选取多少个有限的小球，都不可能覆盖整个 $A$。

故 $A$ 有界但不完全有界。

这实际上就是上一部分 Riesz 引理构造的序列所具有的性质。

### 例 2　稍微修改一下

令

$$
B=\left\{e_1,\frac{e_2}{2},\frac{e_3}{3},\ldots\right\}\cup\{0\}.
$$

对于任意 $\varepsilon>0$，选取 $N$，使得

$$
\frac1{N+1}<\varepsilon.
$$

则当 $n>N$ 时，

$$
\left\|\frac{e_n}{n}-0\right\|=\frac1n<\varepsilon.
$$

所以

$$
\boxed{\left\{0,e_1,\frac{e_2}{2},\ldots,\frac{e_N}{N}\right\}}
$$

就是一个有限 $\varepsilon$ 网。

比较这两个集合：

$$
\{e_n\}\quad\text{与}\quad\left\{\frac{e_n}{n}\right\}\cup\{0\}.
$$

它们都涉及无穷多个线性无关的方向。

但第二个集合中，越靠后的方向对范数的贡献越小，因此在固定精度下，可以忽略充分靠后的所有方向。

**这个思想正是第三章紧算子第 2、3 题的核心。**

## 三、可分、完全有界、列紧、紧的关系

以下均在度量空间中讨论，列紧指每个序列都有收敛到集合内元素的子列。

```mermaid
flowchart TD
    A["紧"] <--> B["列紧"]
    B <--> C["完备且完全有界"]
    C --> D["完全有界"]
    D --> E["有界"]
    D --> F["可分"]
```

若环境空间 $X$ 完备，还有

$$
\boxed{A\text{ 相对紧}\iff A\text{ 完全有界}.}
$$

这里相对紧是指 $\overline A$ 紧。

### 1. 为什么完全有界能够推出可分？

这是一个非常经典的构造。

对于每个正整数 $n$，由完全有界性，可以选取一个有限的 $\frac1n$ 网

$$
F_n=\{x_{n1},\ldots,x_{nk_n}\}.
$$

令

$$
D=\bigcup_{n=1}^{\infty}F_n.
$$

由于可数个有限集的并是可数集，故 $D$ 可数。

下面证明 $D$ 在 $A$ 中稠密。

任取 $x\in A$ 以及 $\varepsilon>0$，选取充分大的 $n$，使得 $\frac1n<\varepsilon$。

由 $F_n$ 是 $\frac1n$ 网，存在 $y\in F_n\subset D$，使得

$$
d(x,y)<\frac1n<\varepsilon.
$$

所以 $D$ 在 $A$ 中稠密。故 $A$ 可分。

#### 这里有一个非常值得学习的构造

当题目要求证明一个集合可分时，最终需要的是一个可数稠密集。

但是直接构造这个可数稠密集可能很困难。

此时可以先分别解决精度为 $1,\frac12,\frac13,\ldots$ 的有限逼近问题，再将它们取并。

这样就把一个涉及任意精度的问题转化成了可数次有限构造。

### 2. 可分能否推出完全有界？

不能。

甚至**可分、有界、完备三个条件同时成立，也不能推出完全有界。**

仍然考虑

$$
A=\{e_n:n\in\mathbb N\}\subset\ell^2.
$$

- 它可数，所以可分；
- 它有界；
- 它是闭集，由于 $\ell^2$ 完备，故它完备；
- 它不完全有界。

可分性允许我们使用可数多个点进行逼近，而完全有界性要求在每一个固定精度下，只使用有限多个点。

两者的要求相差很大。

### 3. 完全有界能否推出列紧？

也不能。

例如 $A=(0,1)\subset\mathbb R$。

它完全有界，但是序列

$$
x_n=\frac1{n+1}
$$

的任意子列都收敛到 $0\notin A$。

所以它不列紧。问题出在它自身不完备。

## 四、核心定理：列紧当且仅当完备且完全有界

这个定理的证明尤其要注意充分性，因为其中包含一种以后经常用到的抽子列方法。

### 必要性

设 $A$ 列紧。

#### 第一步：证明 $A$ 完备

任取 $A$ 中的 Cauchy 列 $\{x_n\}$。

由于 $A$ 列紧，存在子列

$$
x_{n_k}\longrightarrow x\in A.
$$

由 Cauchy 列具有收敛子列则原列收敛，得到 $x_n\longrightarrow x\in A$。

故 $A$ 完备。

#### 第二步：证明 $A$ 完全有界

反设 $A$ 不完全有界。

则存在某个 $\varepsilon_0>0$，使得 $A$ 不存在有限 $\varepsilon_0$ 网。

任取 $x_1\in A$。

由于 $A\not\subset B(x_1,\varepsilon_0)$，存在

$$
x_2\in A\setminus B(x_1,\varepsilon_0).
$$

进而，由于

$$
A\not\subset B(x_1,\varepsilon_0)\cup B(x_2,\varepsilon_0),
$$

存在 $x_3\in A$，使得

$$
d(x_3,x_1)\geq\varepsilon_0,\qquad d(x_3,x_2)\geq\varepsilon_0.
$$

依此递归，可以构造序列 $\{x_n\}\subset A$，满足

$$
\boxed{d(x_n,x_m)\geq\varepsilon_0,\qquad n\neq m.}
$$

该序列不存在 Cauchy 子列，因而不存在收敛子列，与列紧性矛盾。

故 $A$ 完全有界。

#### 与 Riesz 引理的联系

这个证明与利用 Riesz 引理构造单位向量序列的证明十分相似。

| 不完全有界的证明 | Riesz 引理的应用 |
|---|---|
| 避开前面有限多个小球 | 远离前面向量张成的子空间 |
| 每次选一个新的点 | 每次选一个新的单位向量 |
| 得到两两分离的序列 | 得到两两分离的单位向量序列 |
| 排除收敛子列 | 排除收敛子列 |

这也给出了一个重要的等价判据：

$$
\boxed{A\text{ 不完全有界}\iff
\exists\varepsilon_0>0,\ \exists\{x_n\}\subset A,\ 
d(x_n,x_m)\geq\varepsilon_0\ (n\neq m).}
$$

以后证明不紧时，这个判据非常有用。

### 充分性

设 $A$ 完备且完全有界。

任取序列 $\{x_n\}\subset A$。

我们的目标是抽出一条收敛子列。既然已经知道 $A$ 完备，只需要抽出一条 Cauchy 子列。

#### 第一步

由完全有界性，$A$ 存在有限 $1$ 网。

于是 $A$ 可以被有限个半径为 $1$ 的球覆盖。

原序列有无穷多项，因此至少有一个球包含原序列的无穷多项。

取出这些项，得到子列 $\{x_n^{(1)}\}$。

该子列中任意两项之间的距离小于 $2$。

#### 第二步

再用有限个半径为 $\frac12$ 的球覆盖 $A$。

其中至少有一个球包含第一步子列中的无穷多项。

再次取出子列 $\{x_n^{(2)}\}\subset\{x_n^{(1)}\}$。

此时任意两项之间的距离小于 $1$。

#### 第三步

继续使用半径为 $\frac14,\frac18,\frac1{16},\ldots$ 的有限覆盖，得到逐层嵌套的子列。

最后取对角子列

$$
y_k=x_k^{(k)}.
$$

对任意 $m,n\geq k$，由于 $y_m,y_n$ 均属于第 $k$ 层子列，所以

$$
d(y_m,y_n)<\frac{2}{2^{k-1}}\longrightarrow0.
$$

因此 $\{y_k\}$ 是 Cauchy 列。

由 $A$ 完备，存在 $y\in A$，使得 $y_k\longrightarrow y$。

故 $A$ 列紧。证毕。

### 这个定理真正告诉了我们什么？

两个条件分别承担了不同的任务。

- **完全有界性负责抽出 Cauchy 子列。**
- **完备性负责保证 Cauchy 子列在集合中具有极限。**

所以以后看到列紧问题，可以将证明自然地分成这两部分。

## 五、回到第一章第 3 题

$$
u_n(t)=n^\alpha t^n(1-t),\qquad 0\leq t\leq1,
$$

令

$$
K_\alpha=\{0\}\cup\{u_n:n\geq1\}.
$$

求逐点极限、一致范数、有界性、一致收敛性以及列紧性。

这道题我们用两种方法处理列紧性。

### 1. 前面的计算

显然对每个固定的 $t\in[0,1]$，均有 $u_n(t)\longrightarrow0$。

求导得

$$
u_n'(t)=n^\alpha t^{n-1}[n-(n+1)t].
$$

最大值点为 $t_n=\frac{n}{n+1}$。于是

$$
\begin{aligned}
\|u_n\|_\infty
&=n^\alpha\left(\frac{n}{n+1}\right)^n\frac1{n+1}\\
&=n^{\alpha-1}\left(1+\frac1n\right)^{-n-1}\\
&\sim\frac1e n^{\alpha-1}.
\end{aligned}
$$

| 参数 | 范数极限 | 有界性 | 一致收敛性 |
|---|---|---|---|
| $\alpha<1$ | $0$ | 有界 | 是 |
| $\alpha=1$ | $1/e$ | 有界 | 否 |
| $\alpha>1$ | $+\infty$ | 无界 | 否 |

### 2. 方法一：直接抽取子列

当 $\alpha<1$ 时，$u_n\longrightarrow0$ 在一致范数意义下成立。

任取 $K_\alpha$ 中的序列 $\{v_k\}$。

分两种情况。

**情况一**　某一个元素出现无穷多次。

直接取常值子列即可。

**情况二**　每个元素只出现有限多次。

此时可以抽取下标严格递增的子列

$$
v_{k_j}=u_{n_j},\qquad n_j\longrightarrow\infty.
$$

故 $v_{k_j}\longrightarrow0\in K_\alpha$。

于是 $K_\alpha$ 列紧。

当 $\alpha\geq1$ 时，若 $\{u_n\}$ 存在一致收敛子列，设 $u_{n_k}\longrightarrow u$ 一致成立。

由于一致收敛推出逐点收敛，而原序列逐点收敛到零，所以只能有 $u=0$。

这意味着 $\|u_{n_k}\|_\infty\longrightarrow0$，与前面的计算矛盾。

故

$$
\boxed{K_\alpha\text{ 列紧}\iff\alpha<1.}
$$

### 3. 方法二：构造有限 $\varepsilon$ 网

当 $\alpha<1$ 时，对于任意 $\varepsilon>0$，存在 $N$，使得

$$
n>N\Longrightarrow\|u_n\|_\infty<\varepsilon.
$$

因此所有充分靠后的函数，都落在零函数的 $\varepsilon$ 邻域中。

只需要将前面有限多个函数单独列出来，即得

$$
\boxed{F_\varepsilon=\{0,u_1,\ldots,u_N\}.}
$$

这就是 $K_\alpha$ 的有限 $\varepsilon$ 网。

于是 $K_\alpha$ 完全有界。

又因为 $K_\alpha$ 是一个收敛序列与其极限组成的集合，所以它是闭集，而 $C[0,1]$ 完备，故 $K_\alpha$ 完备。

因此 $K_\alpha$ 列紧。

### 这道题为什么适合使用有限网？

因为一旦知道 $u_n\longrightarrow0$，整个集合就可以分成两部分：

$$
K_\alpha
=\underbrace{\{u_1,\ldots,u_N\}}_{\text{有限部分}}
\cup\underbrace{\bigl(\{0\}\cup\{u_n:n>N\}\bigr)}_{\text{可以用一个小球覆盖}}.
$$

这种**有限部分加上可以统一控制的剩余部分**的结构，在泛函分析中非常常见。

## 六、$\ell^2$ 中相对紧集的判别

下面这个定理可以将我们刚才的有限网方法推广到一般的序列空间问题。

### 定理

设 $K\subset\ell^2$，则 $K$ 相对紧的充分必要条件为

1. $K$ 有界；
2. $K$ 的尾部一致趋于零，即

$$
\boxed{\lim_{N\to\infty}\sup_{x\in K}\sum_{n=N+1}^{\infty}|x_n|^2=0.}
$$

### 1. 为什么需要强调“一致”？

任何一个 $x\in\ell^2$ 都满足

$$
\lim_{N\to\infty}\sum_{n>N}|x_n|^2=0.
$$

用量词表示为

$$
\forall x\in K,\ \forall\varepsilon>0,\ \exists N=N(x,\varepsilon),\quad
\sum_{n>N}|x_n|^2<\varepsilon.
$$

但是定理要求的是

$$
\forall\varepsilon>0,\ \exists N=N(\varepsilon),\ \forall x\in K,\quad
\sum_{n>N}|x_n|^2<\varepsilon.
$$

要求整个集合共用一个截断位置。

例如 $K=\{e_1,e_2,\ldots\}$。

每个 $e_n$ 的尾部最终都等于零。

但是无论选择多大的 $N$，只需取 $e_{N+1}$，就有

$$
\sum_{n>N}|(e_{N+1})_n|^2=1.
$$

故

$$
\sup_{x\in K}\sum_{n>N}|x_n|^2=1.
$$

所以该集合不满足一致尾部条件。

### 2. 充分性的证明

定义截断算子

$$
P_Nx=(x_1,\ldots,x_N,0,\ldots).
$$

根据条件，对任意 $\varepsilon>0$，存在 $N$，使得

$$
\|x-P_Nx\|_2<\frac{\varepsilon}{2},\qquad \forall x\in K.
$$

现在考虑 $P_N(K)$。它具有两个性质：

- $P_N(K)$ 有界；
- $P_N(K)$ 包含在有限维空间 $\operatorname{span}\{e_1,\ldots,e_N\}$ 中。

由有限维空间中有界集完全有界，存在有限多个点 $y_1,\ldots,y_m\in P_N(K)$，使得对任意 $x\in K$，存在某个 $y_i$，满足

$$
\|P_Nx-y_i\|_2<\frac{\varepsilon}{2}.
$$

于是

$$
\begin{aligned}
\|x-y_i\|_2
&\leq\|x-P_Nx\|_2+\|P_Nx-y_i\|_2\\
&<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}\\
&=\varepsilon.
\end{aligned}
$$

因此 $K$ 完全有界。

由于 $\ell^2$ 完备，所以 $K$ 相对紧。

注意这里的网点允许取在环境空间中。

### 3. 必要性的证明

这一个方向更加值得注意，因为有限网在其中发挥了非常巧妙的作用。

设 $K$ 相对紧。

有界性显然成立。

给定 $\varepsilon>0$，由完全有界性，可以选取有限 $\varepsilon/2$ 网

$$
\{y_1,\ldots,y_m\}.
$$

现在，每个 $y_i\in\ell^2$，所以存在 $N_i$，使得当 $N\geq N_i$ 时，

$$
\|(I-P_N)y_i\|_2<\frac{\varepsilon}{2}.
$$

由于只有有限多个网点，可以取

$$
N_0=\max\{N_1,\ldots,N_m\}.
$$

于是对所有 $i=1,\ldots,m$，当 $N\geq N_0$ 时，都有

$$
\|(I-P_N)y_i\|_2<\frac{\varepsilon}{2}.
$$

任取 $x\in K$，由有限网性质，存在 $y_i$，使得

$$
\|x-y_i\|_2<\frac{\varepsilon}{2}.
$$

因此

$$
\begin{aligned}
\|(I-P_N)x\|_2
&\leq\|(I-P_N)(x-y_i)\|_2+\|(I-P_N)y_i\|_2\\
&\leq\|x-y_i\|_2+\|(I-P_N)y_i\|_2\\
&<\varepsilon.
\end{aligned}
$$

这里用到了 $\|I-P_N\|=1$。

从而尾部一致趋于零。证毕。

### 这个证明有什么深层意义？

原本对于无穷多个 $x\in K$，我们只能分别找到相应的 $N_x$。

这些 $N_x$ 未必存在统一的上界。

但是利用有限网，我们只需要处理有限多个代表元素，然后取

$$
N=\max\{N_1,\ldots,N_m\}.
$$

再通过三角不等式将结论推广到整个集合。

**这里利用紧性和截断误差算子的一致有界性，将逐点成立的性质提升为一致成立的性质。**

以后学习算子列收敛、微分方程、函数空间上的逼近理论时，还会不断见到这种证明。

## 七、将上述理论应用到第三章复习题

| 题号 | 算子 | 建议方法 |
|---|---|---|
| 第 1 题 | $Tx=(x_1,x_1/2,x_1/3,\ldots)$ | 按序列定义证明、有限秩 |
| 第 2 题 | $(Sx)_n=(x_{2n-1}+x_{2n})/n$ | 截断、计算算子范数 |
| 第 3 题 | $(Ax)_n=a_nx_n$ | 一致尾部估计、反例序列 |
| 第 4 题 | $(Vf)(x)=\int_0^xf(t)\,dt$ | Arzelà–Ascoli 定理 |

我们先处理与刚才理论联系最紧密的第 3 题，然后处理第 2 题。

### 第三章第 3 题　对角算子

设 $a=(a_n)\in\ell^\infty$，在 $\ell^2$ 上定义算子

$$
(Ax)_n=a_nx_n.
$$

证明

$$
\boxed{A\text{ 是紧算子}\iff a_n\longrightarrow0.}
$$

#### 第一步：证明有界性

显然 $A$ 线性，并且

$$
\begin{aligned}
\|Ax\|_2^2
&=\sum_{n=1}^{\infty}|a_n|^2|x_n|^2\\
&\leq\|a\|_\infty^2\sum_{n=1}^{\infty}|x_n|^2\\
&=\|a\|_\infty^2\|x\|_2^2.
\end{aligned}
$$

因此 $\|A\|\leq\|a\|_\infty$。

另一方面，取 $x=e_n$，有

$$
\|Ae_n\|_2=|a_n|.
$$

故 $\|A\|\geq\sup_n|a_n|$。综上，

$$
\boxed{\|A\|=\|a\|_\infty.}
$$

#### 第二步：充分性

设 $a_n\to0$。

记闭单位球为 $B=\{x\in\ell^2:\|x\|_2\leq1\}$。

要证明 $A$ 紧，只需要证明 $A(B)$ 相对紧。

由刚才的判别定理，只需证明其有界性与尾部一致趋于零。

有界性已经证明。对于任意 $x\in B$，

$$
\begin{aligned}
\sum_{n>N}|(Ax)_n|^2
&=\sum_{n>N}|a_n|^2|x_n|^2\\
&\leq\sup_{n>N}|a_n|^2\sum_{n>N}|x_n|^2\\
&\leq\sup_{n>N}|a_n|^2.
\end{aligned}
$$

于是

$$
\sup_{\|x\|\leq1}\sum_{n>N}|(Ax)_n|^2
\leq\sup_{n>N}|a_n|^2\longrightarrow0.
$$

因此 $A(B)$ 相对紧，故 $A$ 紧。

#### 第三步：必要性

反设 $a_n\not\to0$。

则存在 $\varepsilon_0>0$ 以及严格递增的子列下标 $n_k$，使得

$$
|a_{n_k}|\geq\varepsilon_0.
$$

取有界序列 $x^{(k)}=e_{n_k}$。则

$$
Ax^{(k)}=a_{n_k}e_{n_k}.
$$

当 $k\neq j$ 时，

$$
\begin{aligned}
\|Ax^{(k)}-Ax^{(j)}\|_2^2
&=|a_{n_k}|^2+|a_{n_j}|^2\\
&\geq2\varepsilon_0^2.
\end{aligned}
$$

因此

$$
\|Ax^{(k)}-Ax^{(j)}\|_2\geq\sqrt2\varepsilon_0.
$$

故像序列不存在收敛子列，与 $A$ 紧矛盾。

所以 $a_n\longrightarrow0$。证毕。

#### 有一个容易产生的误解

这里不要求

$$
\sum_{n=1}^{\infty}|a_n|^2<\infty.
$$

例如 $a_n=\frac1{\sqrt n}$，虽然

$$
\sum_{n=1}^{\infty}|a_n|^2=\sum_{n=1}^{\infty}\frac1n=\infty,
$$

但对应的对角算子仍然紧。

因此，遇到这种问题时，尽量利用 $\sup_{n>N}|a_n|$ 控制尾部，避免无意间引入比题目更强的条件。

## 八、第三章第 2 题　如何计算截断误差的算子范数？

设

$$
(Sx)_n=\frac{x_{2n-1}+x_{2n}}n,
$$

并定义

$$
(S_Nx)_n=
\begin{cases}
(Sx)_n,&1\leq n\leq N,\\
0,&n>N.
\end{cases}
$$

求 $\|S-S_N\|$，并由此证明 $S$ 是紧算子。

### 1. 为什么题目要定义 $S_N$？

由于

$$
S_Nx=\left(x_1+x_2,\frac{x_3+x_4}{2},\ldots,
\frac{x_{2N-1}+x_{2N}}N,0,\ldots\right),
$$

所以

$$
R(S_N)\subset\operatorname{span}\{e_1,\ldots,e_N\}.
$$

故 $S_N$ 的值域有限维。它有界，因此是紧算子。

题目希望我们证明

$$
\|S-S_N\|\longrightarrow0,
$$

再利用紧算子在算子范数下的极限仍为紧算子这一结论（这里陪域 $\ell^2$ 完备）。

### 2. 先求上界

注意

$$
((S-S_N)x)_n=
\begin{cases}
0,&n\leq N,\\
\dfrac{x_{2n-1}+x_{2n}}n,&n>N.
\end{cases}
$$

因此

$$
\begin{aligned}
\|(S-S_N)x\|_2^2
&=\sum_{n>N}\frac{|x_{2n-1}+x_{2n}|^2}{n^2}\\
&\leq\sum_{n>N}\frac{2(|x_{2n-1}|^2+|x_{2n}|^2)}{n^2}\\
&\leq\frac{2}{(N+1)^2}\sum_{n>N}(|x_{2n-1}|^2+|x_{2n}|^2)\\
&\leq\frac{2}{(N+1)^2}\|x\|_2^2.
\end{aligned}
$$

于是

$$
\boxed{\|S-S_N\|\leq\frac{\sqrt2}{N+1}.}
$$

### 3. 如何想到下界的取等向量？

以后遇到任何求算子范数的问题，当上界已经得到时，可以尝试**倒过来检查每一步不等式的取等条件**。

刚才用了三个不等式。

第一个：

$$
|u+v|^2\leq2(|u|^2+|v|^2).
$$

什么时候取等？$u=v$。

所以希望 $x_{2n-1}=x_{2n}$。

第二个：

$$
\frac1{n^2}\leq\frac1{(N+1)^2},\qquad n>N.
$$

什么时候取等？$n=N+1$。

所以希望所有非零分量集中在第 $N+1$ 对坐标。

第三个：

$$
\sum_{n>N}(|x_{2n-1}|^2+|x_{2n}|^2)\leq\|x\|_2^2.
$$

要取等，就要求前面被忽略的坐标全部为零。

综合三个条件，应该选择

$$
x_{2N+1}=x_{2N+2},
$$

其他坐标均为零。

再利用单位向量条件 $\|x\|_2=1$，自然得到

$$
\boxed{x=\frac1{\sqrt2}(e_{2N+1}+e_{2N+2}).}
$$

这就是取等向量的来源。

### 4. 验证下界

对于上述单位向量，有

$$
(S-S_N)x=\frac{\sqrt2}{N+1}e_{N+1}.
$$

故

$$
\|(S-S_N)x\|_2=\frac{\sqrt2}{N+1}.
$$

结合上界，

$$
\boxed{\|S-S_N\|=\frac{\sqrt2}{N+1}.}
$$

### 5. 证明紧性

由于 $S_N$ 是有界有限秩算子，故 $S_N$ 紧。

又

$$
\|S-S_N\|=\frac{\sqrt2}{N+1}\longrightarrow0.
$$

因此 $S$ 紧。证毕。

## 九、第 2 题与第 3 题其实存在更直接的联系

定义

$$
(Ux)_n=\frac{x_{2n-1}+x_{2n}}{\sqrt2},
$$

以及

$$
(Dx)_n=\frac{x_n}{n}.
$$

那么

$$
S=\sqrt2 DU.
$$

其中 $\|U\|\leq1$。

而由第 3 题，考虑权重 $a_n=\frac1n\longrightarrow0$，知道 $D$ 是紧算子。

因此由紧算子与有界算子的复合仍紧，立即得到 $S$ 紧。

甚至还可以进一步发现，对于任意 $y\in\ell^2$，令

$$
x=\frac1{\sqrt2}(y_1,y_1,y_2,y_2,\ldots),
$$

则

$$
Ux=y,\qquad \|x\|_2=\|y\|_2.
$$

这意味着 $U$ 恰好将闭单位球映满闭单位球。

从而

$$
S(B)=\sqrt2 D(B).
$$

所以第 2 题中的算子，其单位球的像，恰好是第 3 题取 $a_n=1/n$ 时单位球像的 $\sqrt2$ 倍。

这也从另一个角度解释了为什么算子范数中会出现 $\sqrt2$。

## 十、究竟如何选择紧性证明方法？

| 题目中出现的结构 | 优先考虑的方法 |
|---|---|
| 一个收敛序列及其极限 | 直接抽子列、构造有限网 |
| 无穷维空间的单位球 | Riesz 引理 |
| 存在两两距离具有正下界的序列 | 直接否定相对紧性 |
| 有限维子空间中的有界集 | 有限维空间的紧性定理 |
| $\ell^2,c_0$ 等序列空间中的集合 | 有界性与一致尾部估计 |
| 算子输出只涉及有限个独立方向 | 有限秩算子 |
| 算子可以自然地截断 | 有限秩逼近与算子范数收敛 |
| 连续函数空间中的函数族 | Arzelà–Ascoli 定理 |
| 紧集上的逐点性质需要提升为一致性质 | 有限 $\varepsilon$ 网与三角不等式，检查误差能否统一控制 |

有限 $\varepsilon$ 网实际上有两个非常重要的用途。

第一，证明集合的紧性或相对紧性。

第二，利用集合已有的紧性，将无穷多个元素上的问题归结为有限多个元素上的问题。这一点往往比第一个用途更加巧妙。
