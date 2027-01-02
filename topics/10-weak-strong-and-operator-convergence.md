# 专题六　弱收敛、强收敛与算子收敛

对应第二章第 28～37 题。

上一专题我们反复使用了 Hahn–Banach 定理给出的范数公式

$$
\|x_n-x\|=\sup_{\|f\|\leqslant1}|f(x_n-x)|.
$$

现在假设每一个连续线性泛函都告诉我们，$x_n$ 正在趋近 $x$，也就是

$$
\forall f\in X^*,\qquad f(x_n)\longrightarrow f(x).
$$

既然所有的泛函合在一起能够完整地恢复范数，为什么还不能断定 $\|x_n-x\|\to0$？

先看 $\ell^2$ 中最简单的一列向量

$$
e_1=(1,0,0,\ldots),\quad e_2=(0,1,0,\ldots),\quad e_3=(0,0,1,\ldots),\ldots
$$

由 Riesz 表示定理，每个连续线性泛函都可写成 $f_y(z)=(z,y)$，其中 $y\in\ell^2$。约定内积对第一变量线性。固定任意 $y$，就有

$$
f_y(e_n)=(e_n,y)=\overline{y_n}\longrightarrow0,
$$

因为 $\sum_k|y_k|^2<\infty$。然而 $\|e_n\|_2=1$。范数公式中那个能够把 $e_n$ 的长度完整反映出来的泛函到哪里去了？

它一直都在。取 $f_n(z)=(z,e_n)$，就有 $\|f_n\|=1$，而且 $f_n(e_n)=1$。只是每当 $n$ 改变，我们也换了一个泛函。

**每一个固定的泛函在这列向量上的取值都趋于零，但每一项都有一个特别适合它的单位泛函，使取值等于 1。**

## 一、弱收敛与强收敛究竟相差在哪里

设 $X$ 是赋范线性空间。如果对每个 $f\in X^*$ 都有 $f(x_n)\to f(x)$，称 $x_n$ 弱收敛于 $x$，记作 $x_n\rightharpoonup x$。如果 $\|x_n-x\|\to0$，称为强收敛或按范数收敛。

把两种收敛都写成对单位球 $B_{X^*}$ 中泛函的要求。给定 $\varepsilon>0$，弱收敛要求

$$
\forall f\in B_{X^*},\quad \exists N=N(f,\varepsilon),\quad
n\geqslant N\Longrightarrow |f(x_n-x)|<\varepsilon.
$$

强收敛要求

$$
\exists N=N(\varepsilon),\quad \forall f\in B_{X^*},\quad
n\geqslant N\Longrightarrow |f(x_n-x)|<\varepsilon.
$$

强收敛允许用同一个 $N$ 同时控制整个对偶单位球。这正是数学分析中逐点收敛与一致收敛的区别。把上一专题的自然映射 $J_Xx(f)=f(x)$ 限制在 $B_{X^*}$ 上，就能直接看见这层关系。

### 第二章第 28 题　有限维空间中为什么三种收敛等价

设 $e_1,\ldots,e_m$ 是有限维赋范空间 $X$ 的一组基。写成

$$
x_n=\sum_{j=1}^m a_{nj}e_j,\qquad x=\sum_{j=1}^m a_je_j.
$$

**弱收敛推出按坐标收敛。** 想从一个向量中单独取出第 $j$ 个系数，就用第 24 题的坐标泛函

$$
p_j\left(\sum_{k=1}^m b_ke_k\right)=b_j.
$$

它是线性的，定义域有限维，所以连续。由弱收敛，

$$
a_{nj}=p_j(x_n)\longrightarrow p_j(x)=a_j.
$$

**按坐标收敛推出按范数收敛。** 直接估计

$$
\|x_n-x\|\leqslant\sum_{j=1}^m|a_{nj}-a_j|\|e_j\|\longrightarrow0.
$$

这里最重要的是求和项数 $m$ 固定。每一项都趋于零，有限项相加仍然趋于零。

**按范数收敛推出弱收敛。** 对任意固定的 $f\in X^*$，

$$
|f(x_n)-f(x)|\leqslant\|f\|\|x_n-x\|\longrightarrow0.
$$

这一方向对任意赋范空间都成立。三个方向连成一个循环，结论得证。

回头看 $\ell^2$ 中的 $e_n$。每个坐标泛函仍然连续，真正失效的是第二步。对每个固定的 $j$，$(e_n)_j$ 最终为零，但

$$
\lim_{n\to\infty}\sum_{j=1}^\infty |(e_n)_j|^2=1,\qquad
\sum_{j=1}^\infty\lim_{n\to\infty}|(e_n)_j|^2=0.
$$

这就是一个不能交换极限与无穷求和的具体例子。

## 二、第二章第 29 题　正弦函数为什么弱收敛于零

在 $L^2(0,1)$ 中令 $x_n(t)=\sin(n\pi t)$。证明 $x_n\rightharpoonup0$，但 $x_n$ 不强收敛于零。

按照定义，需要对每个 $g\in L^2(0,1)$ 证明

$$
\int_0^1\sin(n\pi t)\overline{g(t)}\,dt\longrightarrow0.
$$

直觉上，正弦振荡得越来越快，积分中正负部分会抵消。可是 $g$ 可能很不规则，直接分部积分还需要额外的光滑性。原答案抓住了这列函数比振荡更容易利用的性质，即两两正交。

### 1. 先证明一个一般结论

**Hilbert 空间中的任意标准正交列都弱收敛于零。**

设 $\{e_n\}$ 是标准正交列，固定 $g\in H$。把 $g$ 在前 $N$ 个正交方向上的分量取出来，

$$
P_Ng=\sum_{k=1}^N(g,e_k)e_k.
$$

由于 $g-P_Ng$ 与每个 $e_1,\ldots,e_N$ 正交，勾股定理给出

$$
\|g\|^2=\|g-P_Ng\|^2+\sum_{k=1}^N|(g,e_k)|^2.
$$

舍去第一项，令 $N\to\infty$，就得到 Bessel 不等式

$$
\sum_{k=1}^\infty|(e_k,g)|^2\leqslant\|g\|^2<\infty.
$$

收敛级数的通项趋于零，所以 $(e_n,g)\to0$。由 Riesz 表示定理，这已经检验了全部连续线性泛函。

这里不需要证明 $\{e_n\}$ 是一组完备的标准正交基。只用到 Bessel 不等式，完全不需要 Parseval 等式。

### 2. 回到原题

由积化和差公式，

$$
(x_n,x_m)=\frac12\int_0^1
\big[\cos((n-m)\pi t)-\cos((n+m)\pi t)\big]\,dt.
$$

对非零整数 $k$，$\int_0^1\cos(k\pi t)\,dt=0$。所以 $n\ne m$ 时 $(x_n,x_m)=0$，而 $n=m$ 时 $\|x_n\|_2^2=1/2$。

令 $e_n=\sqrt2\,x_n$，则 $\{e_n\}$ 为标准正交列。由刚才的结论，

$$
\boxed{x_n\rightharpoonup0,\qquad \|x_n\|_2=\frac1{\sqrt2}.}
$$

事实上这列函数连强收敛子列也没有。因为 $n\ne m$ 时，

$$
\|x_n-x_m\|_2^2=\|x_n\|_2^2+\|x_m\|_2^2=1.
$$

这与 Riesz 引理专题中构造彼此保持正距离的单位向量是同一种几何现象。这里借助正交性，距离可以精确算出来。

## 三、从向量列到算子列

设 $A_n,A\in\mathcal L(X,Y)$。首先固定输入 $x$，输出 $A_nx$ 就是 $Y$ 中的一列向量。于是自然有两种要求。还可以进一步要求对所有单位球中的输入同时成立。

| 名称 | 定义 |
|---|---|
| 弱算子收敛 | 对每个固定的 $x\in X$ 和 $f\in Y^*$，$f(A_nx)\to f(Ax)$ |
| 强算子收敛 | 对每个固定的 $x\in X$，$\lVert A_nx-Ax\rVert\to0$ |
| 一致算子收敛 | $\lVert A_n-A\rVert=\sup_{\lVert x\rVert\leqslant1}\lVert(A_n-A)x\rVert\to0$ |

三者依次有

$$
\boxed{\text{一致算子收敛}\Longrightarrow
\text{强算子收敛}\Longrightarrow\text{弱算子收敛}.}
$$

第一步用 $\|(A_n-A)x\|\leqslant\|A_n-A\|\|x\|$，第二步用 $|f((A_n-A)x)|\leqslant\|f\|\|(A_n-A)x\|$。

注意用语。向量列的强收敛就是范数收敛。算子列的强算子收敛只要求每个固定输入对应的输出按范数收敛。算子空间本身的范数收敛，原题称为一致收敛。这里的弱算子收敛也只检验 $A\mapsto f(Ax)$ 这一类泛函。

### 第二章第 30 题　左推移为何强收敛却不一致收敛

在 $\ell^2$ 中定义

$$
T(x_1,x_2,\ldots)=(x_2,x_3,\ldots),\qquad T_n=T^n.
$$

左移 $n$ 次，相当于直接丢掉前 $n$ 个坐标。固定 $x\in\ell^2$，

$$
\|T_nx\|_2^2=\sum_{k=n+1}^\infty|x_k|^2\longrightarrow0.
$$

这是收敛级数的尾和，所以 $T_n$ 强收敛于零算子。

现在考虑一致收敛。刚才的估计表明 $\|T_n\|\leqslant1$。要证明反向不等式，就想一想左移时究竟损失了哪一部分长度。丢掉的只有前 $n$ 个坐标，只要这些坐标本来就是零，长度就一点也不会损失。

最简单的选择正是 $e_{n+1}$。于是

$$
T_ne_{n+1}=e_1,\qquad
1\geqslant\|T_n\|\geqslant\|T_ne_{n+1}\|_2=1.
$$

所以 $\|T_n\|=1$ 对每个 $n$ 成立。

**为什么这里允许单位向量随 $n$ 改变？** 把两个结论并排写出来，

$$
\sup_{\|x\|\leqslant1}\lim_{n\to\infty}\|T_nx\|=0,\qquad
\lim_{n\to\infty}\sup_{\|x\|\leqslant1}\|T_nx\|=1.
$$

左边先固定 $x$ 再取极限。右边对每个 $n$ 重新在单位球中选取输入。若一直取同一个 $e_{100}$，那么无论开始时范数多大，到了 $n=100$ 它也会被移掉。取 $e_{n+1}$ 才能让非零坐标每次都恰好留在截断位置之后。

### 第二章第 36 题　把数列的尾和换成函数的尾积分

在 $L^p(\mathbb R)$ 上，$1\leqslant p<\infty$，令 $S_nu=\mathbf1_{[-n,n]}u$。证明 $S_n$ 强收敛于 $I$，但不一致收敛于 $I$。

显然 $S_n$ 线性且 $\|S_nu\|_p\leqslant\|u\|_p$。因为目标是 $I$，这次应该研究误差算子 $I-S_n$。固定 $u\in L^p$，

$$
\|(I-S_n)u\|_p^p=\int_{|t|>n}|u(t)|^p\,dt\longrightarrow0.
$$

由控制收敛定理可得上式，控制函数就是 $|u|^p$。因此 $S_n$ 强收敛于 $I$。

要找第 30 题中 $e_{n+1}$ 的对应物，只需找一个单位函数，使它的全部质量都在 $[-n,n]$ 外面。取

$$
u_n=\mathbf1_{[n+1,n+2]}.
$$

区间长度是 $1$，所以 $\|u_n\|_p=1$，而 $S_nu_n=0$。结合 $\|(I-S_n)u\|_p\leqslant\|u\|_p$，得到

$$
\boxed{\|I-S_n\|=1.}
$$

第 30 题和第 36 题都说明，每个元素自己的尾部可以充分小，整个单位球的尾部却不能一致地小。这正是有限 $\varepsilon$ 网专题中讨论过的一致尾部条件。

### 第二章第 31 题　右推移为何弱收敛却不强收敛

定义右推移

$$
S(x_1,x_2,\ldots)=(0,x_1,x_2,\ldots),\qquad S_n=S^n.
$$

右移只在前面补零，一个坐标都没有丢失。故 $\|S_nx\|_2=\|x\|_2$。取固定的 $x=e_1$ 就有 $S_ne_1=e_{n+1}$，范数恒为 $1$。所以 $S_n$ 不强收敛于零算子。

这里为了否定强收敛，必须找到一个固定输入。只找到随 $n$ 改变的输入，上一题已经告诉我们，完全可能与强收敛并存。

再证弱算子收敛。固定 $x,y\in\ell^2$，直接计算

$$
(S_nx,y)=\sum_{k=1}^\infty x_k\overline{y_{k+n}}=(x,T_ny),
$$

其中 $T_n$ 是第 30 题的左推移。于是

$$
|(S_nx,y)|\leqslant\|x\|_2\|T_ny\|_2\longrightarrow0.
$$

由 Riesz 表示定理，$S_n$ 弱收敛于零算子。

这一步恰好用到了上一专题的共轭算子。右移 $x$ 等价于在内积的另一个位置左移 $y$。由于 $S_n=T_n^*$，这两题还给出一个反例，

$$
T_n\xrightarrow{\mathrm{SOT}}0
\quad\not\Longrightarrow\quad
T_n^*\xrightarrow{\mathrm{SOT}}0.
$$

这里 $\mathrm{SOT}$ 表示强算子收敛。一致收敛则可以传给共轭算子，因为 $\|T_n^*-T^*\|=\|T_n-T\|$。

## 四、第二章第 32 题　同样的单位向量，换一个空间会怎样

把 $\ell^1$ 看成 $c_0$ 的对偶空间。证明 $e_n$ 弱星收敛于零，却没有弱收敛子列，并判断 $\ell^1$ 是否自反。

### 1. 弱收敛和弱星收敛到底在检验谁

设 $f_n,f\in X^*$。既然 $f_n$ 本身就是泛函，我们自然可以把每个 $x\in X$ 代进去。如果

$$
\forall x\in X,\qquad f_n(x)\longrightarrow f(x),
$$

就称 $f_n$ 弱星收敛于 $f$，记作 $f_n\overset{w^*}{\longrightarrow}f$。

另一方面，把 $X^*$ 本身当作一个赋范空间，按照弱收敛的定义，必须要求

$$
\forall G\in X^{**},\qquad G(f_n)\longrightarrow G(f).
$$

由上一专题，$f_n(x)=(J_Xx)(f_n)$。因此弱星收敛只检验 $J_X(X)$ 中的泛函，弱收敛检验整个 $X^{**}$。弱收敛必然推出弱星收敛。如果 $X$ 自反，两种检验完全相同。

### 2. 在 $\ell^1=c_0^*$ 中具体计算

弱星收敛要检验的是 $c_0$ 中的每个 $x$。由自然配对，

$$
e_n(x)=\sum_{j=1}^\infty(e_n)_jx_j=x_n\longrightarrow0.
$$

最后一步正是 $c_0$ 的定义。因此 $e_n\overset{w^*}{\longrightarrow}0$。

弱收敛则要检验 $(\ell^1)^*=\ell^\infty$ 中的全部元素。上一专题用过的常数列 $\mathbf1=(1,1,\ldots)$ 又出现了。它对应的泛函为

$$
F(z)=\sum_{j=1}^\infty z_j,\qquad |F(z)|\leqslant\|z\|_1.
$$

因为 $F(e_n)=1$，所以 $e_n$ 不弱收敛于零。

但题目要证明的是没有任何弱收敛子列。只排除零这个极限还不够。假设 $e_{n_k}\rightharpoonup a\in\ell^1$，对于每个固定的 $j$，坐标泛函 $p_j(z)=z_j$ 连续，故

$$
a_j=p_j(a)=\lim_{k\to\infty}p_j(e_{n_k})=0.
$$

这是因为严格递增的 $n_k$ 最终一定大于 $j$。所以唯一可能的极限是 $a=0$。再用刚才的 $F$，

$$
1=F(e_{n_k})\longrightarrow F(0)=0,
$$

矛盾。故 $\{e_n\}$ 没有弱收敛子列。

由于 $\|e_n\|_1=1$，由自反 Banach 空间中每个有界列都有弱收敛子列这一结论，得到

$$
\boxed{\ell^1\text{ 不自反}.}
$$

这里要仔细分清两件事。弱星收敛与弱收敛不同，直接说明作为原空间的 $c_0$ 不自反。要按原答案证明 $\ell^1$ 不自反，用的是 $\ell^1$ 中存在没有弱收敛子列的有界列。

### 3. 为什么同一个 $e_n$ 在三个问题中的表现不同

| 考察的收敛 | 用什么检验 | 结果 |
|---|---|---|
| $\ell^2$ 中的弱收敛 | $y\in\ell^2$ | $y_n\to0$，成立 |
| $\ell^1=c_0^*$ 中的弱星收敛 | $y\in c_0$ | $y_n\to0$，成立 |
| $\ell^1$ 中的弱收敛 | $y\in\ell^\infty$ | 可取 $y=\mathbf1$，不成立 |

向量的坐标从头到尾都没有变。改变的是允许我们拿来检验它的泛函。

## 五、第二章第 37 题　内积中有两个变化的向量怎么办

设 $H$ 是 Hilbert 空间，$x_n\rightharpoonup x$，$y_n\to y$。证明 $(x_n,y_n)\to(x,y)$。若 $y_n$ 也只弱收敛，结论是否成立？

弱收敛可以直接给出 $(x_n,y)\to(x,y)$，因为 $y$ 固定。这就告诉我们在内积之差中应该加减哪一项，

$$
(x_n,y_n)-(x,y)=(x_n,y_n-y)+(x_n-x,y).
$$

第二项已经处理了。对于第一项，

$$
|(x_n,y_n-y)|\leqslant\|x_n\|\|y_n-y\|.
$$

已知第二个因子趋于零，现在缺的是 $\sup_n\|x_n\|<\infty$。

### 1. 为什么弱收敛列一定有界

这一步可以把共鸣定理、Hahn–Banach 定理和自然映射放在一起。设 $X$ 是任意赋范空间，$x_n\rightharpoonup x$。对每一个固定的 $f\in X^*$，数列 $f(x_n)$ 收敛，所以

$$
\sup_n|f(x_n)|<\infty.
$$

这很像一致有界原理中的逐点有界。但这里变化的是向量 $x_n$，怎样把它变成一族算子？上一专题已经准备好了这个构造，

$$
G_n=J_Xx_n:X^*\to\mathbb K,\qquad G_n(f)=f(x_n).
$$

现在 $G_n$ 逐点有界。由于 $X^*$ 总是 Banach 空间，一致有界原理给出 $\sup_n\|G_n\|<\infty$。又由自然嵌入的等距性，

$$
\boxed{\sup_n\|x_n\|=\sup_n\|J_Xx_n\|<\infty.}
$$

完备性用在 $X^*$ 上，因此原空间 $X$ 本身不必完备。原答案在 Hilbert 空间中直接取 $F_n(z)=(z,x_n)$，由 Riesz 表示定理得 $\|F_n\|=\|x_n\|$，也是同样的思路。

### 2. 回到内积

记 $M=\sup_n\|x_n\|$，则

$$
|(x_n,y_n)-(x,y)|\leqslant M\|y_n-y\|+|(x_n-x,y)|\longrightarrow0.
$$

如果两个向量都只弱收敛，取 $x_n=y_n=e_n$ 为 $\ell^2$ 中的标准正交列。两者都弱收敛于零，而 $(e_n,e_n)=1$。这正是开头那个随 $n$ 改变的泛函再次出现了。

顺便可得一个实用判据。Hilbert 空间中若 $x_n\rightharpoonup x$ 且 $\|x_n\|\to\|x\|$，则

$$
\|x_n-x\|^2=\|x_n\|^2+\|x\|^2-2\operatorname{Re}(x_n,x)\longrightarrow0.
$$

弱收敛已控制了交叉项，再补上范数收敛就够了。这个推导用到了内积结构。

## 六、第二章第 33 题　函数已经一致趋于零，为什么还不强收敛

把 $[0,1]$ 等分成 $n$ 个小区间。在第 $k$ 个区间 $[k/n,(k+1)/n]$ 上，$k=0,\ldots,n-1$，令

$$
u_n(t)=\min\left\{t-\frac{k}{n},\,\frac{k+1}{n}-t\right\}.
$$

这就是原题的锯齿形函数。每一小段从零出发，以斜率 $1$ 上升，到中点后以斜率 $-1$ 回到零。证明 $u_n$ 一致趋于零，并且在 $H^{1,2}(0,1)$ 中弱收敛于零，却不强收敛于零。

### 1. 先看两个范数分别测量了什么

每个小三角形的高度为 $1/(2n)$，故

$$
\|u_n\|_\infty=\frac1{2n}\longrightarrow0,\qquad
\|u_n\|_2\leqslant\|u_n\|_\infty\longrightarrow0.
$$

但 $H^{1,2}$ 还要求控制导数。$u_n$ 连续且分段线性，绝对连续，所以弱导数就是几乎处处的分段斜率。每个小区间前半段为 $1$，后半段为 $-1$。因此

$$
\|u_n'\|_2^2=\int_0^1 1\,dt=1,\qquad
\|u_n\|_{H^{1,2}}^2=\|u_n\|_2^2+1\longrightarrow1.
$$

函数的高度越来越小，斜率的绝对值却一点也没有减小。故在 $H^{1,2}$ 中不强收敛于零。

### 2. 为什么先用光滑测试函数

任取 $v\in H^{1,2}$，有

$$
(u_n,v)_{H^{1,2}}=(u_n,v)_{L^2}+(u_n',v')_{L^2}.
$$

第一项由 $\|u_n\|_2\to0$ 得到。若能证明 $u_n'\rightharpoonup0$ 于 $L^2$，就可以把固定的 $v'\in L^2$ 代入，处理第二项。

已知小的是 $u_n$，难处理的是 $u_n'$。最自然的想法是分部积分，把导数移到另一个因子上去。可是任意 $g\in L^2$ 未必有可用的导数，所以先取 $\varphi\in C_c^\infty(0,1)$。由弱导数定义，

$$
|(u_n',\varphi)|=|(u_n,\varphi')|
\leqslant\|u_n\|_2\|\varphi'\|_2\longrightarrow0.
$$

这里正是广义函数中把微分转移到测试函数上的做法。紧支撑还消去了边界项。

### 3. 为什么只在稠密子集上验证还不够

固定 $g\in L^2$，给定 $\varepsilon>0$，由稠密性取 $\varphi\in C_c^\infty(0,1)$ 使 $\|g-\varphi\|_2<\varepsilon$。于是

$$
\begin{aligned}
|(u_n',g)|
&\leqslant |(u_n',g-\varphi)|+|(u_n',\varphi)|\\
&\leqslant \|u_n'\|_2\|g-\varphi\|_2+|(u_n',\varphi)|\\
&\leqslant \varepsilon+|(u_n',\varphi)|.
\end{aligned}
$$

先固定 $\varphi$ 让 $n\to\infty$，再令 $\varepsilon\downarrow0$，得到 $(u_n',g)\to0$。于是 $(u_n,v)_{H^{1,2}}\to0$，由 Riesz 表示定理得到弱收敛。

刚才阻止强收敛的 $\|u_n'\|_2=1$，在这里反而提供了控制逼近误差所需的一致有界性。

这个条件确实不能随手省略。在 $\ell^2$ 中取 $z_n=ne_n$，则对每个有限支撑向量 $y$，$(z_n,y)$ 最终为零。有限支撑向量在 $\ell^2$ 中稠密，但取 $y=(1,1/2,1/3,\ldots)\in\ell^2$ 就有 $(z_n,y)=1$。问题在于 $\|z_n\|=n$ 可以把很小的逼近误差放大。

## 七、第二章第 34 题　平移为什么能产生弱收敛

设 $1<p<\infty$，$0\ne f\in L^p(\mathbb R)$，令 $f_n(t)=f(t+n)$。证明 $f_n$ 弱收敛于零，但不强收敛于零。

先取 $f=\mathbf1_{[0,1]}$。此时 $f_n=\mathbf1_{[-n,1-n]}$。这个区间向左移动，长度始终为 $1$。若 $g$ 只在某个有界区间上非零，充分大的 $n$ 会使两个支撑分离，于是 $\int f_ng=0$。

一般的 $f,g$ 未必有紧支撑，怎样把刚才的直觉变成估计？

首先由平移换元，

$$
\|f_n\|_p^p=\int_{\mathbb R}|f(t+n)|^p\,dt=\|f\|_p^p>0.
$$

所以不强收敛于零。令 $q=p/(p-1)$，由 $\sigma$-有限测度空间上的 $L^p$ 对偶表示定理，只需对任意固定的 $g\in L^q(\mathbb R)$ 证明 $\int f_ng\to0$。复数情形可将共轭并入 $g$。

固定 $R>0$，把积分分成 $[-R,R]$ 内外两部分，分别用 Hölder 不等式，

$$
\begin{aligned}
\left|\int_{\mathbb R}f(t+n)g(t)\,dt\right|
&\leqslant
\left(\int_{n-R}^{n+R}|f(s)|^p\,ds\right)^{1/p}\|g\|_q\\
&\quad+\|f\|_p\|g\mathbf1_{\{|t|>R\}}\|_q.
\end{aligned}
$$

在区间外利用 $g$ 的尾部小。在区间内，固定 $R$ 后有

$$
\int_{n-R}^{n+R}|f(s)|^p\,ds\leqslant\int_{n-R}^\infty|f(s)|^p\,ds\longrightarrow0.
$$

故先对 $n$ 取上极限，得到

$$
\limsup_{n\to\infty}\left|\int f_ng\right|
\leqslant\|f\|_p\|g\mathbf1_{\{|t|>R\}}\|_q.
$$

再令 $R\to\infty$，由 $q<\infty$ 得右端趋于零。这就证明了 $f_n\rightharpoonup0$。

为什么题目排除 $p=1$？此时对偶中允许 $g\equiv1$。取前面的 $f=\mathbf1_{[0,1]}$，则 $\int f_ng=1$ 恒成立。这个反例与第 32 题中的常数列 $\mathbf1$ 完全对应。

## 八、第二章第 35 题　连续函数逐点收敛，是否就弱收敛

在 $C[0,1]$ 中取一致范数。

### 1. 弱收敛推出逐点收敛

固定 $t\in[0,1]$，点值泛函 $\delta_t(u)=u(t)$ 满足 $|\delta_t(u)|\leqslant\|u\|_\infty$。若 $x_n\rightharpoonup x$，则

$$
x_n(t)=\delta_t(x_n)\longrightarrow\delta_t(x)=x(t).
$$

这和第 28 题取坐标泛函是同一个思路。注意在 $L^p$ 中不能照搬，改变一个点的函数值不会改变 $L^p$ 中的元素。

### 2. 逐点收敛为什么还不够

要否定弱收敛，只需找一个固定的连续线性泛函，使它的取值不收敛到零。最熟悉的选择是 $F(u)=\int_0^1u(t)\,dt$，它满足 $|F(u)|\leqslant\|u\|_\infty$。

于是问题变成了怎样让每一个固定点最终都取零，却让图形下的面积始终为 $1$。

把三角形的底放在 $[0,1/n]$，两个端点处取零。底长 $1/n$，面积要等于 $1$，高度就得取 $2n$。这正是原答案的构造

$$
x_n(t)=2n\max\{1-|2nt-1|,0\}.
$$

在 $t=0$ 处恒为零。对每个固定的 $t>0$，充分大的 $n$ 使 $t>1/n$，故也最终为零。然而

$$
F(x_n)=\frac12\cdot\frac1n\cdot2n=1.
$$

所以 $x_n$ 不弱收敛于零。

### 3. 加上 $\sup_n\|x_n\|_\infty<\infty$ 以后呢

此时可以推出弱收敛。要检验所有连续线性泛函，不能只考虑 Lebesgue 积分。由 Riesz–Markov 表示定理，每个 $F\in C[0,1]^*$ 都可写成

$$
F(u)=\int_{[0,1]}u\,d\mu,
$$

其中 $\mu$ 是有限符号测度或复测度，其全变差测度 $|\mu|$ 有限。设 $\|x_n\|_\infty\leqslant M$。由逐点收敛及控制收敛定理，

$$
|F(x_n)|\leqslant\int_{[0,1]}|x_n|\,d|\mu|\longrightarrow0.
$$

控制函数是常数 $M$，它关于 $|\mu|$ 可积。结合第 37 题中证明的弱收敛列必有界，得到完整判据。对 $x_n,x\in C[0,1]$，

$$
\boxed{x_n\rightharpoonup x
\iff
\begin{cases}
x_n(t)\to x(t),&\forall t\in[0,1],\\
\sup_n\|x_n\|_\infty<\infty.
\end{cases}}
$$

例如把上面三角形的高度从 $2n$ 改为 $1$，就得到一个弱收敛于零、却不按一致范数收敛于零的连续函数列。

## 九、把几个反例放在一起看

把第 29、37、30 题中的单位向量放在一起看，就能看清量词对证明的影响。

第 29 题中，每个固定的 $g$ 都满足 $(e_n,g)\to0$，但令 $g=e_n$ 就能恢复它的范数。第 37 题中，如果内积的两个位置都随 $n$ 变化，便不能直接套用弱收敛。第 30 题中，对每个固定的 $x$ 都有 $\|T_nx\|\to0$，但令 $x=e_{n+1}$ 就能让输出范数一直等于 $1$。

因此看到一个收敛命题，先写出极限式中哪些对象必须固定。证明不一致收敛时，可以随 $n$ 选取单位向量。否定强算子收敛时，要找一个固定的输入。否定向量列的弱收敛于指定极限时，则要找一个固定的连续线性泛函。这个区别直接决定了一个反例是否有效。
