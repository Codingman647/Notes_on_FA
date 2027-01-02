# 专题七　线性算子的谱

对应第二章第 38～40 题。

先不急着背点谱、连续谱和剩余谱的定义。我们先解一个方程

$$
t u(t)=1.
$$

如果要求 $u\in C[0,1]$，代入 $t=0$，立即得到 $0=1$，无解。

如果要求 $u\in L^2(0,1)$，我们已经不能用刚才的理由了。一方面 $0$ 甚至不在开区间 $(0,1)$ 中，另一方面 $L^2$ 中的等式只要求几乎处处成立。直接除以 $t$ 得到 $u(t)=1/t$，可是

$$
\int_0^1\frac{1}{t^2}\,dt=\infty,
$$

所以还是无解。

现在把问题稍微放宽一点。既然无法精确地解出方程，能不能让 $tu(t)$ 任意接近常函数 $1$？

取一个在两个空间中都合法的函数

$$
u_n(t)=\frac1{t+1/n}.
$$

于是误差为

$$
1-tu_n(t)=\frac1{1+nt}.
$$

在 $C[0,1]$ 中，误差在 $t=0$ 处始终等于 $1$，所以

$$
\|1-tu_n\|_\infty=1.
$$

事实上，无论怎样选择连续函数 $u$，在 $t=0$ 处的误差都等于 $1$。

但在 $L^2(0,1)$ 中，同一个误差满足

$$
\|1-tu_n\|_2^2
=\int_0^1\frac{dt}{(1+nt)^2}
=\frac1n\left(1-\frac1{1+n}\right)
=\frac1{n+1}\longrightarrow0.
$$

**同一个方程，在两个空间中都没有精确解。在一个空间中，误差至少是 1。在另一个空间中，误差可以任意小。**

这就是第 38、39 题要我们比较的现象。当然，目前只讨论了右端为 $1$ 的情形。要证明值域稠密，还必须让任意右端都能被逼近。

---

## 一、从矩阵的特征值到算子的谱

在线性代数中，给定一个复方阵 $A$，下列命题等价，

$$
\lambda\text{ 是特征值}
\iff \ker(A-\lambda I)\ne\{0\}
\iff A-\lambda I\text{ 不可逆}.
$$

其中有一步依赖于有限维。一个有限维空间到自身的线性映射只要是单射，就必然是满射。

上一专题的右推移算子已经给出了无穷维中的反例。取

$$
S(x_1,x_2,\ldots)=(0,x_1,x_2,\ldots).
$$

由 $Sx=0$ 可以推出 $x=0$，所以 $0$ 不是 $S$ 的特征值。但是 $Sx=e_1$ 无解，因为输出的第一个坐标永远是零。于是 $S$ 不可逆。

如果只研究特征值，我们就会漏掉这种不可逆的情形。

### 1. 谱与预解集

设 $X$ 是复 Banach 空间，$A\in\mathcal L(X)$。沿用复习题的记号，

$$
B_\lambda=A-\lambda I,\qquad \lambda\in\mathbb C.
$$

若 $B_\lambda$ 是双射且逆算子有界，则称 $\lambda$ 属于预解集 $\rho(A)$。其补集称为谱，

$$
\sigma(A)=\mathbb C\setminus\rho(A).
$$

这里可以直接用前面复习过的有界逆定理。由于 $B_\lambda$ 是 Banach 空间到自身的有界线性算子，只要它是双射，逆就自动有界。

因此本专题的三道题都可以围绕一个方程进行讨论，

$$
\boxed{(A-\lambda I)u=g.}
$$

### 2. 从方程的可解性理解三类谱

记 $R(B_\lambda)$ 为值域。沿用原题的互不相交的分类方式。

| 类别 | 条件 | 方程的含义 |
|---|---|---|
| 点谱 $\sigma_p(A)$ | $\ker B_\lambda\ne\{0\}$ | 齐次方程有非零解 |
| 连续谱 $\sigma_c(A)$ | 单射，值域稠密但不满 | 每个右端都可任意逼近，有些右端无法精确达到 |
| 剩余谱 $\sigma_r(A)$ | 单射，值域不稠密 | 存在一个右端连任意逼近都做不到 |
| 预解集 $\rho(A)$ | 双射 | 每个右端都有唯一解，且逆有界 |

这里“任意逼近”的准确含义是

$$
\forall g\in X,\quad\forall\varepsilon>0,\quad
\exists u\in X,\quad\|B_\lambda u-g\|<\varepsilon.
$$

所以，找到一个无解的右端只能说明不满射。找到一个与整个值域保持正距离的右端，才能说明值域不稠密。反过来，若已有非零齐次解，就直接归入点谱。

---

## 二、第 38、39 题共同的第一步　先把能直接求逆的情形处理掉

两题都有

$$
(Au)(t)=tu(t),\qquad (B_\lambda u)(t)=(t-\lambda)u(t).
$$

第 38 题取复值连续函数空间 $C[0,1]$，赋予一致范数。第 39 题取 $L^2(0,1;\mathbb C)$。两题都要求证明 $A$ 是有界线性算子，并求三类谱。

### 1. 有界性与算子范数

乘以一个固定函数显然保持线性。由于 $0\leqslant t\leqslant1$，

$$
\|Au\|_\infty\leqslant\|u\|_\infty,\qquad
\|Au\|_2^2=\int_0^1t^2|u(t)|^2\,dt\leqslant\|u\|_2^2.
$$

两个空间中均有 $\|A\|\leqslant1$。

在 $C[0,1]$ 上，取 $u\equiv1$，则 $\|Au\|_\infty=1$，故 $\|A\|=1$。

在 $L^2$ 上，同样取 $u\equiv1$，却只能得到 $\|Au\|_2=1/\sqrt3$。怎样使乘以 $t$ 以后长度损失得尽可能少？把函数集中在 $t$ 接近 $1$ 的地方。这与第 25 题计算 $L^1$ 上泛函范数的构造相同，只是归一化方式变了。取

$$
v_n=\sqrt n\,\mathbf1_{(1-1/n,1)}.
$$

则 $\|v_n\|_2=1$，而 $\|Av_n\|_2\geqslant1-1/n$。令 $n\to\infty$，同样得到 $\|A\|=1$。

### 2. 当 $\lambda\notin[0,1]$ 时

解方程

$$
(t-\lambda)u(t)=g(t)
$$

自然想到直接除以 $t-\lambda$。由于 $[0,1]$ 是闭集，

$$
d=\operatorname{dist}(\lambda,[0,1])>0.
$$

所以对每个 $t\in[0,1]$ 都有 $|t-\lambda|\geqslant d$。于是

$$
(B_\lambda^{-1}g)(t)=\frac{g(t)}{t-\lambda}.
$$

若 $g$ 连续，商仍然连续。若 $g\in L^2$，由 $|g(t)/(t-\lambda)|\leqslant d^{-1}|g(t)|$ 知商仍然平方可积。两个空间中均有

$$
\|B_\lambda^{-1}g\|\leqslant\frac1d\|g\|.
$$

因此 $\mathbb C\setminus[0,1]\subseteq\rho(A)$。到这里只能断定 $\sigma(A)\subseteq[0,1]$。接下来要逐个考察 $\lambda\in[0,1]$。

---

## 三、第二章第 38 题　为什么在连续函数空间中全部落入剩余谱

固定 $\lambda\in[0,1]$。

### 1. $t-\lambda$ 在一点等于零，为什么还没有特征向量

若 $B_\lambda u=0$，则

$$
(t-\lambda)u(t)=0,\qquad t\in[0,1].
$$

对每个 $t\ne\lambda$，都有 $u(t)=0$。在 $t=\lambda$ 处，原方程变成 $0=0$，似乎可以随意指定 $u(\lambda)$。

但 $u$ 连续。取 $t_k\ne\lambda$ 且 $t_k\to\lambda$，得到

$$
u(\lambda)=\lim_{k\to\infty}u(t_k)=0.
$$

端点处取单侧逼近即可。于是 $\ker B_\lambda=\{0\}$，所以 $\lambda$ 不属于点谱。

### 2. 怎样一眼看出值域不稠密

所有能够写成 $g(t)=(t-\lambda)u(t)$ 的连续函数，都满足

$$
g(\lambda)=0.
$$

如果只写“常函数 $1$ 不满足这个条件”，就只证明了它不在值域里。还要排除一列值域中的函数一致收敛到 $1$ 的可能性。

任取 $u\in C[0,1]$，在 $t=\lambda$ 处检查误差，

$$
\|1-B_\lambda u\|_\infty
\geqslant |1-(B_\lambda u)(\lambda)|=1.
$$

再取 $u=0$ 就达到这个下界。因此

$$
\boxed{\operatorname{dist}(1,R(B_\lambda))=1.}
$$

所以 $R(B_\lambda)$ 不稠密。结合单射性，$\lambda\in\sigma_r(A)$。综上，

$$
\boxed{\sigma_p(A)=\varnothing,\qquad
\sigma_c(A)=\varnothing,\qquad\sigma_r(A)=[0,1].}
$$

### 3. 用第 21 题和第 35 题重新看一次

第 35 题告诉我们，点值泛函 $\delta_\lambda(g)=g(\lambda)$ 是连续线性泛函，而且 $\|\delta_\lambda\|=1$。现在

$$
\delta_\lambda(B_\lambda u)=0,\qquad \delta_\lambda(1)=1.
$$

这正是第 21 题中用来分离一个点和一个子空间的泛函。由连续性，

$$
\overline{R(B_\lambda)}\subseteq\ker\delta_\lambda
=\{g\in C[0,1]:g(\lambda)=0\}.
$$

甚至还可以用第 26 题的共轭算子来表述。按 Banach 空间对偶算子 $A^*f=f\circ A$ 的定义，

$$
(A^*\delta_\lambda)(u)=(Au)(\lambda)
=\lambda u(\lambda)=\lambda\delta_\lambda(u).
$$

所以 $A$ 没有特征值，$A^*$ 却以区间中的每个 $\lambda$ 为特征值。那条妨碍值域稠密的限制，恰好由共轭算子的特征向量记录了下来。

### 4. 补充　值域与值域的闭包相同吗

上面得到的包含关系实际上是等号。若 $g(\lambda)=0$，我们想将 $g$ 除以 $t-\lambda$，又不想在 $\lambda$ 附近产生奇性。令

$$
u_n(t)=\frac{(t-\lambda)g(t)}{(t-\lambda)^2+1/n}.
$$

它是连续函数，且

$$
g(t)-(B_\lambda u_n)(t)=\frac{g(t)}{1+n(t-\lambda)^2}.
$$

给定 $\varepsilon>0$，由 $g(\lambda)=0$ 和连续性，取 $\delta>0$ 使 $|t-\lambda|<\delta$ 时 $|g(t)|<\varepsilon$。在这部分误差小于 $\varepsilon$。在其余部分误差不超过 $\|g\|_\infty/(1+n\delta^2)$，也会趋于零。于是

$$
\boxed{\overline{R(B_\lambda)}=\{g\in C[0,1]:g(\lambda)=0\}.}
$$

但 $g(t)=\sqrt{|t-\lambda|}$ 虽然在 $\lambda$ 处为零，却不属于值域，因为 $|g(t)/(t-\lambda)|=1/\sqrt{|t-\lambda|}$ 在 $\lambda$ 附近无界。因此

$$
R(B_\lambda)\subsetneq\overline{R(B_\lambda)}
\subsetneq C[0,1].
$$

证明剩余谱只需要前两步。后面这个例子说明，值域不稠密和值域不闭可以同时发生。

---

## 四、第二章第 39 题　为什么到了 $L^2$ 中全部变成连续谱

仍固定 $\lambda\in[0,1]$，仍研究同一个方程

$$
(t-\lambda)u(t)=g(t).
$$

### 1. 单射性保留了下来，理由却发生了变化

若 $(t-\lambda)u(t)=0$ 几乎处处成立，由于 $t-\lambda$ 几乎处处非零，得到 $u=0$ 几乎处处。因此 $B_\lambda$ 单射。

在上一题中，连续性迫使那个点的值也为零。在这一题中，即使单独改变一个点的值，得到的仍是 $L^2$ 中的同一个元素。

### 2. 为什么常函数 $1$ 仍然不属于值域

如果 $B_\lambda u=1$，则

$$
u(t)=\frac1{t-\lambda}\quad\text{a.e.}
$$

此时不能说“分母有一个零点，所以没有解”。即使把零点处的值随意补好，仍要检查邻域中的平方积分。

在 $\lambda$ 的至少一侧，总可以取到一段正长度的区间，使平方积分包含

$$
\int_0^\delta\frac{ds}{s^2}=\infty.
$$

当 $\lambda=0$ 时取右侧，$\lambda=1$ 时取左侧。因此 $u\notin L^2$，$B_\lambda$ 不满射。

**单点的值不影响积分，单点附近的增长速度却会决定函数是否可积。**

### 3. 怎样想到原答案中的集合 $E_n$

任取 $g\in L^2(0,1)$。如果能直接取 $u=g/(t-\lambda)$，方程就解完了。这个商唯一可能失去平方可积性的地方就在 $\lambda$ 附近。

现在只要求 $B_\lambda u_n$ 逼近 $g$。于是我们可以先在远离 $\lambda$ 的地方精确求解，把误差全部留在一个越来越小的邻域里。

为了保证除法之后仍属于 $L^2$，希望有

$$
\frac1{|t-\lambda|}\leqslant n.
$$

把这个条件反过来写，就得到原答案中的集合

$$
E_n=\{t\in(0,1):|t-\lambda|\geqslant1/n\}.
$$

定义

$$
u_n(t)=
\begin{cases}
\dfrac{g(t)}{t-\lambda},&t\in E_n,\\
0,&t\notin E_n.
\end{cases}
$$

先检查构造是否合法。由于 $|u_n|\leqslant n|g|$，对每个固定的 $n$ 都有 $u_n\in L^2$。再看它解方程的效果，

$$
B_\lambda u_n=g\mathbf1_{E_n}.
$$

于是

$$
\|B_\lambda u_n-g\|_2^2
=\int_0^1|g(t)|^2\mathbf1_{\{|t-\lambda|<1/n\}}\,dt.
$$

被积函数几乎处处趋于零，且由可积函数 $|g|^2$ 控制。由控制收敛定理，

$$
\|B_\lambda u_n-g\|_2\longrightarrow0.
$$

由 $g$ 的任意性，$\overline{R(B_\lambda)}=L^2(0,1)$。结合单射与不满射，

$$
\boxed{\sigma_p(A)=\varnothing,\qquad
\sigma_c(A)=[0,1],\qquad\sigma_r(A)=\varnothing.}
$$

### 4. 为什么近似解越来越好，却得不到一个精确解

回到开头 $\lambda=0$、$g=1$ 的例子。我们已算出 $u_n(t)=1/(t+1/n)$ 满足

$$
\|Au_n-1\|_2^2=\frac1{n+1}.
$$

再算一下近似解本身的长度，

$$
\|u_n\|_2^2=\int_0^1\frac{dt}{(t+1/n)^2}
=n-\frac{n}{n+1}=\frac{n^2}{n+1}\longrightarrow\infty.
$$

输出 $Au_n$ 在收敛，输入 $u_n$ 甚至无界。由于 $A$ 单射，逆映射可以定义在 $R(A)$ 上，但它将有界列 $Au_n$ 送到无界列 $u_n$，所以这个逆不可能有界。

这也解释了为什么证明值域稠密时，只需要每一个 $u_n$ 属于空间，无需证明 $\sup_n\|u_n\|<\infty$。我们要逼近的是输出 $g$。

### 5. 两道题放在一起

| 对 $\lambda\in[0,1]$ 考察 $B_\lambda$ | $C[0,1]$ | $L^2(0,1)$ |
|---|---|---|
| 齐次方程有无非零解 | 无，由连续性 | 无，单点是零测集 |
| $B_\lambda u=1$ 能否精确求解 | 不能 | 不能 |
| $1$ 到值域的距离 | $1$ | $0$ |
| 值域的闭包 | 在 $\lambda$ 处取零的连续函数全体 | 整个空间 |
| 谱的分类 | 剩余谱 | 连续谱 |

两题中的谱集相同，均为 $[0,1]$。决定分类的是值域在相应范数下的闭包。

---

## 五、第二章第 40 题　为什么有界自伴算子的谱是实的，而且没有剩余谱

设 $X$ 是复 Hilbert 空间，$A\in\mathcal L(X)$，满足

$$
(Ax,y)=(x,Ay),\qquad\forall x,y\in X.
$$

证明 $\sigma(A)\subseteq\mathbb R$ 且 $\sigma_r(A)=\varnothing$。

本题中 $A$ 有界，定义域是整个 $X$，所以题设的对称性就是 $A=A^*$。以下 $A^*$ 表示 Hilbert 空间中的伴随，约定内积对第一变量线性。

先看一个很容易想到的证明。若 $Ax=\lambda x$ 且 $x\ne0$，则

$$
\lambda\|x\|^2=(Ax,x)=(x,Ax)=\overline\lambda\|x\|^2.
$$

所以 $\lambda$ 是实数。这个证明只得到了 $\sigma_p(A)\subseteq\mathbb R$。第 39 题恰好说明了缺口有多大，那里没有一个特征值，谱却是整个 $[0,1]$。

要证明所有非实数都在预解集中，必须对 $\operatorname{Im}\lambda\ne0$ 证明 $B_\lambda=A-\lambda I$ 有有界逆。为此先准备两个结论。

### 1. 怎样把值域是否稠密转化成齐次方程

设 $B\in\mathcal L(X)$，任取 $y\in X$。由正交补和伴随的定义，

$$
\begin{aligned}
y\in R(B)^\perp
&\iff (Bx,y)=0,\quad\forall x\in X\\
&\iff (x,B^*y)=0,\quad\forall x\in X\\
&\iff B^*y=0.
\end{aligned}
$$

最后一步只要取 $x=B^*y$，就得到 $\|B^*y\|^2=0$。因此

$$
R(B)^\perp=\ker B^*,\qquad
\boxed{\overline{R(B)}=(\ker B^*)^\perp.}
$$

第二个等式用到了线性子空间的双重正交补等于它的闭包。**闭包不能漏掉。** 第 39 题中 $B_0=A$ 的值域稠密，却不等于整个空间。

应用到本题时，还有一个复共轭需要注意。因为内积对第二变量共轭线性，

$$
(x,\overline\lambda y)=\lambda(x,y).
$$

于是

$$
\begin{aligned}
(B_\lambda x,y)
&=(Ax,y)-\lambda(x,y)\\
&=(x,Ay)-(x,\overline\lambda y)\\
&=(x,B_{\overline\lambda}y).
\end{aligned}
$$

故 $B_\lambda^*=B_{\overline\lambda}$，得到原答案的式（4）

$$
\boxed{R(B_\lambda)^\perp=\ker B_{\overline\lambda},\qquad
\overline{R(B_\lambda)}=(\ker B_{\overline\lambda})^\perp.}
\tag{4}
$$

要证明 $B_\lambda$ 的值域稠密，只需证明 $B_{\overline\lambda}$ 的核是零。原来要对每个右端构造近似解的问题，现在化成了一个齐次方程。

### 2. 为什么原答案会想到取虚部

设 $\lambda=a+ib$，$b\ne0$。先从目标倒推。如果 $B_\lambda$ 有有界逆，就应该存在常数 $C$ 使得

$$
\|x\|=\|B_\lambda^{-1}B_\lambda x\|\leqslant C\|B_\lambda x\|.
$$

所以我们希望证明一个下界 $\|B_\lambda x\|\geqslant c\|x\|$，其中 $c>0$。

直接用反三角不等式，只能得到 $\|Ax-\lambda x\|\geqslant(|\lambda|-\|A\|)\|x\|$，当 $|\lambda|\leqslant\|A\|$ 时无法保证正下界。题目真正给出的特殊条件是 $A$ 对称，而 $\lambda$ 有非零虚部。要把这两个条件用在一起，就看

$$
(B_\lambda x,x)=(Ax,x)-a\|x\|^2-ib\|x\|^2.
$$

由 $(Ax,x)=(x,Ax)=\overline{(Ax,x)}$ 可知 $(Ax,x)$ 是实数。取虚部后，含有未知算子 $A$ 的那一项恰好消失，

$$
\operatorname{Im}(B_\lambda x,x)=-b\|x\|^2.
$$

再由 Cauchy–Schwarz 不等式，

$$
|b|\|x\|^2=|\operatorname{Im}(B_\lambda x,x)|
\leqslant |(B_\lambda x,x)|\leqslant\|B_\lambda x\|\|x\|.
$$

当 $x\ne0$ 时两边除以 $\|x\|$，再计入 $x=0$，即得原答案的式（5）

$$
\boxed{\|B_\lambda x\|\geqslant|\operatorname{Im}\lambda|\,\|x\|.}
\tag{5}
$$

### 3. 由下界得到单射、值域闭和逆的有界性

**单射。** 若 $B_\lambda x=0$，由式（5）立即得到 $x=0$。

**值域闭。** 设 $B_\lambda x_n\to y$。我们想要找到 $x$ 使 $B_\lambda x=y$。如果能证明 $x_n$ 收敛，利用连续性即可。对差 $x_n-x_m$ 使用式（5），

$$
\|x_n-x_m\|\leqslant\frac1{|b|}
\|B_\lambda x_n-B_\lambda x_m\|\longrightarrow0.
$$

所以 $\{x_n\}$ 是 Cauchy 列。由 $X$ 完备，存在 $x\in X$ 使 $x_n\to x$。再由 $B_\lambda$ 连续，

$$
B_\lambda x=\lim_{n\to\infty}B_\lambda x_n=y.
$$

故 $R(B_\lambda)$ 闭。现在回看第 39 题的近似解，就能看出这条下界的意义。它保证了输出是 Cauchy 列时，输入也一定是 Cauchy 列。

**逆在值域上有界。** 对 $y=B_\lambda x$，式（5）给出 $\|B_\lambda^{-1}y\|\leqslant |b|^{-1}\|y\|$。目前这个估计只对值域中的 $y$ 成立。

下界能否直接推出满射？开头的右推移 $S$ 满足 $\|Sx\|=\|x\|$，仍然取不到 $e_1$。所以还缺少值域稠密这一步。

### 4. 由对称性得到值域稠密

因为 $\overline\lambda=a-ib$ 也不是实数，对 $B_{\overline\lambda}$ 同样使用式（5），得到

$$
\|B_{\overline\lambda}x\|\geqslant|b|\|x\|,\qquad
\ker B_{\overline\lambda}=\{0\}.
$$

代入式（4），

$$
\overline{R(B_\lambda)}=(\ker B_{\overline\lambda})^\perp=\{0\}^\perp=X.
$$

值域既闭又稠密，故 $R(B_\lambda)=X$。至此 $B_\lambda$ 是双射，且

$$
\|B_\lambda^{-1}\|\leqslant\frac1{|\operatorname{Im}\lambda|}.
$$

所以每一个非实数都属于预解集，得到 $\boxed{\sigma(A)\subseteq\mathbb R}$。

### 5. 为什么剩余谱为空

只需考虑 $\lambda\in\mathbb R$。这时 $\overline\lambda=\lambda$，式（4）变为

$$
\overline{R(B_\lambda)}=(\ker B_\lambda)^\perp.
$$

若 $B_\lambda$ 不单射，$\lambda$ 已属于点谱。若 $B_\lambda$ 单射，$\ker B_\lambda=\{0\}$，立即得到 $\overline{R(B_\lambda)}=X$。

剩余谱要求单射而值域不稠密。对于实数 $\lambda$，这两个条件已经不能同时成立。因此

$$
\boxed{\sigma_r(A)=\varnothing.}
$$

注意这一步没有证明实数 $\lambda$ 下值域一定闭。第 39 题中的乘法算子正好给出了值域稠密而不闭的例子。

---

## 六、用第 40 题重新做第 39 题

在复 $L^2(0,1)$ 中，乘数 $t$ 为实数，所以

$$
(Au,v)=\int_0^1tu(t)\overline{v(t)}\,dt
=\int_0^1u(t)\overline{tv(t)}\,dt=(u,Av).
$$

这说明 $A$ 是有界自伴算子。由第 40 题，它没有剩余谱。现在对每个 $\lambda\in[0,1]$，只需验证两件事。

1. $(t-\lambda)u(t)=0$ 几乎处处成立只有零解，所以排除点谱。
2. $(t-\lambda)u(t)=1$ 没有平方可积解，所以排除预解集。

剩下的可能性只有连续谱。这条证明省去了截断构造。原来的截断证明则具体告诉了我们怎样为任意右端找到近似解。

最后再看第 38 题。在 $C[0,1]$ 中，点值泛函 $\delta_\lambda$ 使整个值域上的取值为零。在 $L^2$ 中，要想找到这样的连续线性泛函，由 Riesz 表示定理就得找到一个 $v\ne0$，使得

$$
(B_\lambda u,v)=0,\qquad\forall u\in L^2.
$$

对实数 $\lambda$，这等价于 $B_\lambda v=0$，而我们早已证明这样的非零向量不存在。

这三道题最终都回到了 Hahn–Banach 专题中的稠密性判别。一个线性子空间不稠密，当且仅当存在非零连续线性泛函在这个子空间上恒为零。在 Hilbert 空间中，这个泛函就是由一个非零正交向量表示的。对于算子的值域，寻找这个向量又恰好等价于求伴随算子的核。
