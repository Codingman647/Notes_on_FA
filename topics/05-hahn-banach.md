# 专题四　Hahn–Banach 定理及其应用

对应第二章第 18～24 题。

我们刚刚复习完 Hilbert 空间、正交投影和变分问题。实际上，从 Hilbert 空间过渡到 Hahn–Banach 定理，有一个非常自然的切入点。

在 Hilbert 空间中，给定一个非零向量 $x_0$，我们很容易构造一个连续线性泛函

$$
f(x)=\left\langle x,\frac{x_0}{\|x_0\|}\right\rangle,
$$

这里约定内积对第一变量线性。

由 Cauchy–Schwarz 不等式，

$$
|f(x)|\leqslant \|x\|,
$$

并且

$$
f(x_0)=\|x_0\|,\qquad \|f\|=1.
$$

这意味着，我们可以找到一个连续线性泛函，将一个指定向量的长度完整地反映出来。

但是，如果现在只有一个赋范线性空间 $X$，既没有内积，也没有正交投影，我们还能做到这件事吗？

答案是肯定的。这正是 Hahn–Banach 定理带给我们的一个重要结论。

从这里开始，泛函分析中出现了一种新的研究方法：

**通过研究作用在空间上的连续线性泛函，反过来研究空间本身的几何结构。**

后面的对偶空间、弱收敛、自反空间，都建立在这一思想之上。

---

## 一、Hahn–Banach 定理是如何建立起来的

### 1. 为什么需要次线性泛函

设 $X$ 是实线性空间，$M$ 是它的一个线性子空间，已经在 $M$ 上定义了线性泛函

$$
f_0:M\longrightarrow \mathbb R.
$$

如果仅仅要求将 $f_0$ 线性延拓到整个 $X$，那么利用 Hamel 基的扩充即可完成。

真正困难的地方在于，我们希望延拓之后仍然保留原来的某种估计。

例如，已知

$$
|f_0(x)|\leqslant C\|x\|,
\qquad x\in M,
$$

希望找到延拓 $f$，满足

$$
|f(x)|\leqslant C\|x\|,
\qquad x\in X.
$$

为了研究这个问题，可以将右边的 $C\|x\|$ 进一步一般化。

**定义（次线性泛函）**

设 $X$ 是实线性空间，若 $p:X\to\mathbb R$ 满足

1. 正齐次性

$$
p(\lambda x)=\lambda p(x),
\qquad \lambda\geqslant 0;
$$

2. 次可加性

$$
p(x+y)\leqslant p(x)+p(y),
$$

则称 $p$ 为次线性泛函。

范数、半范数都是次线性泛函，但次线性泛函的范围更广。

例如

$$
p(x)=\max\{x_1,x_2\},
\qquad x\in\mathbb R^2.
$$

它满足上述两个条件，但

$$
p(-1,-2)=-1<0.
$$

因此需要注意，次线性泛函：

- 可以取负值。
- 不一定满足 $p(-x)=p(x)$。
- 只要求非负实数倍的齐次性。

这些区别在第 18、23 题中都会用到。

### 2. 实 Hahn–Banach 定理

**定理**

设 $X$ 是实线性空间，$p$ 是定义在 $X$ 上的次线性泛函，$M$ 是 $X$ 的线性子空间。

若线性泛函 $f_0:M\to\mathbb R$ 满足

$$
f_0(x)\leqslant p(x),
\qquad \forall x\in M,
$$

则存在定义在整个 $X$ 上的线性泛函 $f$，满足

$$
\boxed{
\begin{aligned}
f|_M&=f_0,\\
f(x)&\leqslant p(x),\qquad \forall x\in X.
\end{aligned}}
$$

注意这里甚至没有要求 $X$ 是赋范空间，更没有要求完备性。

这是它与昨天复习的 Baire 纲定理及三大基本定理在使用条件上的重要区别。

下面来看定理证明中最关键的部分。

---

### 第二章第 18 题　一维延拓

原题要求确定延拓参数 $c$ 的取值范围，证明延拓一定存在，并讨论唯一性。

设 $y_0\notin M$，考虑稍微大一点的空间

$$
M_1=M+\mathbb R y_0.
$$

也就是说，我们暂时只增加一个方向。

#### 第一步　延拓的形式为什么是这样的

任意 $z\in M_1$ 均可以唯一表示为

$$
z=x+ty_0,\qquad x\in M,\quad t\in\mathbb R.
$$

唯一性来自 $y_0\notin M$。

事实上，若

$$
x_1+t_1y_0=x_2+t_2y_0,
$$

则

$$
(t_1-t_2)y_0=x_2-x_1\in M.
$$

如果 $t_1\ne t_2$，就会得到 $y_0\in M$，矛盾。

现在假设延拓 $f_1$ 已经存在，由线性必然有

$$
\begin{aligned}
f_1(x+ty_0)
&=f_1(x)+tf_1(y_0)\\
&=f_0(x)+tf_1(y_0).
\end{aligned}
$$

令 $c=f_1(y_0)$，便得到

$$
\boxed{f_1(x+ty_0)=f_0(x)+tc.}
$$

到这里，整个延拓问题已经转化成了一个实数的选择问题。

#### 第二步　确定这个实数受到的约束

我们希望

$$
f_0(x)+tc\leqslant p(x+ty_0)
\tag{1}
$$

对任意 $x\in M,t\in\mathbb R$ 成立。

**当 $t>0$ 时**，利用正齐次性，

$$
tf_0\left(\frac xt\right)+tc
\leqslant
tp\left(\frac xt+y_0\right).
$$

令 $u=x/t$，得到

$$
c\leqslant p(u+y_0)-f_0(u).
$$

由于 $u$ 可以取遍整个 $M$，所以

$$
c\leqslant
\inf_{u\in M}\{p(u+y_0)-f_0(u)\}.
$$

**当 $t<0$ 时**，这是本题容易出错的地方。

不能直接对负数使用次线性泛函的正齐次性。

写成

$$
t=-s,\qquad s>0.
$$

于是（1）化为

$$
f_0(x)-sc\leqslant p(x-sy_0).
$$

两边除以正数 $s$，令 $v=x/s$，得到

$$
f_0(v)-c\leqslant p(v-y_0).
$$

即

$$
c\geqslant f_0(v)-p(v-y_0).
$$

因此

$$
c\geqslant
\sup_{v\in M}\{f_0(v)-p(v-y_0)\}.
$$

当 $t=0$ 时，结论由原假设保证。

综上，令

$$
\begin{aligned}
a&=\sup_{v\in M}\{f_0(v)-p(v-y_0)\},\\
b&=\inf_{u\in M}\{p(u+y_0)-f_0(u)\}.
\end{aligned}
$$

所求的全部取值范围为

$$
\boxed{a\leqslant c\leqslant b.}
$$

#### 第三步　为什么这个区间一定非空

这是整个 Hahn–Banach 定理证明中最值得理解的一步。

我们需要证明

$$
\sup_{v\in M}\{f_0(v)-p(v-y_0)\}
\leqslant
\inf_{u\in M}\{p(u+y_0)-f_0(u)\}.
$$

回忆数学分析中上、下确界的性质。

要证明

$$
\sup A\leqslant\inf B,
$$

只需要证明

$$
\forall a\in A,\ \forall b\in B,\qquad a\leqslant b.
$$

因此，只需要对任意 $u,v\in M$ 证明

$$
f_0(v)-p(v-y_0)
\leqslant p(u+y_0)-f_0(u).
$$

移项得到

$$
f_0(u)+f_0(v)
\leqslant p(u+y_0)+p(v-y_0).
$$

此时左边可以利用线性，右边可以利用次可加性。

注意到

$$
(u+y_0)+(v-y_0)=u+v\in M.
$$

于是

$$
\begin{aligned}
f_0(u)+f_0(v)
&=f_0(u+v)\\
&\leqslant p(u+v)\\
&=p\big((u+y_0)+(v-y_0)\big)\\
&\leqslant p(u+y_0)+p(v-y_0).
\end{aligned}
$$

证毕。

再分别取 $u=0$、$v=0$，即可看出两端的确界都是有限实数。

**这里一定要让 $u,v$ 独立地在 $M$ 中取值。** 如果只证明同一个 $x$ 所对应的下界小于上界，还不足以说明所有区间存在公共交点。

#### 第四步　延拓是否唯一

原题给出

$$
X=\mathbb R^2,\qquad
p(x)=|x_1|+|x_2|,
$$

以及

$$
M=\mathbb R e_1,\qquad f_0(te_1)=t.
$$

令 $y_0=e_2$，则所有可能的线性延拓均形如

$$
f(x_1,x_2)=x_1+cx_2.
$$

要求

$$
x_1+cx_2\leqslant |x_1|+|x_2|.
$$

分别取 $x=e_2,-e_2$，得到

$$
c\leqslant1,\qquad -c\leqslant1.
$$

所以

$$
-1\leqslant c\leqslant1.
$$

反过来，若 $|c|\leqslant1$，则

$$
x_1+cx_2
\leqslant |x_1|+|c||x_2|
\leqslant |x_1|+|x_2|.
$$

因此所有满足要求的延拓为

$$
\boxed{f(x_1,x_2)=x_1+cx_2,\quad c\in[-1,1].}
$$

延拓不唯一。

#### 变式　如果换成欧氏范数呢

保持其他条件不变，令

$$
p(x)=\sqrt{x_1^2+x_2^2}.
$$

仍然有

$$
f(x_1,x_2)=x_1+cx_2.
$$

由 Cauchy–Schwarz 不等式，并取与 $(1,c)$ 同方向的单位向量可知，

$$
\|f\|=\sqrt{1+c^2}.
$$

而原泛函的范数为 $1$，所以保范延拓要求

$$
\sqrt{1+c^2}=1.
$$

从而

$$
c=0.
$$

此时延拓唯一。

这说明，**保范延拓的唯一性与空间单位球的几何形状有关。**

在 Hilbert 空间中，利用 Riesz 表示定理与正交分解，可以进一步证明连续线性泛函的保范延拓具有唯一性。

---

### 3. 从一维延拓到整个空间

第 18 题解决了如何多延拓一个方向的问题。

如果 $X$ 有限维，那么不断重复这一过程，有限次之后即可得到整个空间上的延拓。

如果 $X$ 无限维，甚至没有可数 Hamel 基，就需要借助 Zorn 引理。

考虑所有受 $p$ 支配的线性延拓组成的集合

$$
\mathcal F=
\left\{
(N,g):
M\subseteq N\subseteq X,\quad
g|_M=f_0,\quad
g\leqslant p
\right\},
$$

其中 $N$ 是线性子空间，$g$ 是定义在 $N$ 上的线性泛函。

规定偏序

$$
(N_1,g_1)\preceq(N_2,g_2)
$$

当且仅当

$$
N_1\subseteq N_2,\qquad g_2|_{N_1}=g_1.
$$

任取一条链，将所有定义域取并集

$$
N=\bigcup_{\alpha}N_\alpha.
$$

由于这些定义域在包含关系下全序排列，所以 $N$ 仍然是线性子空间。

并且可以定义

$$
g(x)=g_\alpha(x),\qquad x\in N_\alpha.
$$

链中各泛函相互延拓，因此定义良好，且仍满足 $g\leqslant p$。

故每一条链都有上界。由 Zorn 引理，存在极大元

$$
(N_0,g_0).
$$

若 $N_0\ne X$，则可以取

$$
y_0\in X\setminus N_0.
$$

根据第 18 题，还可以继续延拓到

$$
N_0+\mathbb R y_0,
$$

与极大性矛盾。

因此 $N_0=X$，定理得证。

---

## 二、复线性泛函为什么可以通过实部恢复

### 第二章第 19 题

原题给出实线性泛函 $g$，要求证明

$$
f(x)=g(x)-ig(ix)
$$

是唯一以 $g$ 为实部的复线性泛函，并证明相应的估计。

#### 1. 这个公式是如何想到的

假设已经存在一个复线性泛函 $f$，写成

$$
f(x)=u(x)+iv(x),
$$

其中

$$
u(x)=\operatorname{Re}f(x),\qquad
v(x)=\operatorname{Im}f(x).
$$

由于复线性，

$$
\begin{aligned}
f(ix)
&=if(x)\\
&=iu(x)-v(x).
\end{aligned}
$$

比较实部得到

$$
u(ix)=-v(x).
$$

所以

$$
v(x)=-u(ix).
$$

代回原式，

$$
\boxed{f(x)=u(x)-iu(ix).}
$$

因此，一个复线性泛函的实部已经包含了它的全部信息。

#### 2. 验证复线性

定义

$$
f(x)=g(x)-ig(ix).
$$

由于 $g$ 实线性，$f$ 显然实线性。

只需要进一步验证

$$
f(ix)=if(x).
$$

事实上，

$$
\begin{aligned}
f(ix)
&=g(ix)-ig(-x)\\
&=g(ix)+ig(x)\\
&=i[g(x)-ig(ix)]\\
&=if(x).
\end{aligned}
$$

于是对任意 $a,b\in\mathbb R$，

$$
\begin{aligned}
f((a+ib)x)
&=af(x)+bf(ix)\\
&=(a+ib)f(x).
\end{aligned}
$$

故 $f$ 复线性。

唯一性已经由前面的推导得到。

#### 3. 如何证明 $|f(x)|\leqslant p(x)$

已知的条件是

$$
g(x)\leqslant p(x),
$$

也就是

$$
\operatorname{Re}f(x)\leqslant p(x).
$$

然而目标是控制模长。

这里需要使用复数中一个非常常见的技巧，**通过旋转将模长转化为实部。**

对任意非零复数 $z$，取

$$
\lambda=\frac{\overline z}{|z|},
$$

则

$$
|\lambda|=1,\qquad \lambda z=|z|.
$$

因此，当 $f(x)\ne0$ 时，取

$$
\lambda=\frac{\overline{f(x)}}{|f(x)|}.
$$

于是

$$
\begin{aligned}
|f(x)|
&=\operatorname{Re}(\lambda f(x))\\
&=\operatorname{Re}f(\lambda x)\\
&=g(\lambda x)\\
&\leqslant p(\lambda x)\\
&=|\lambda|p(x)\\
&=p(x).
\end{aligned}
$$

当 $f(x)=0$ 时显然成立。

这里也能看出，为什么复空间中要求 $p$ 是半范数。最后一步需要使用复数倍的绝对齐次性。

若在复线性子空间 $M$ 上有 $g=\operatorname{Re}f_0$，则对 $x\in M$，也有 $ix\in M$，故

$$
\begin{aligned}
f(x)
&=g(x)-ig(ix)\\
&=\operatorname{Re}f_0(x)
-i\operatorname{Re}f_0(ix)\\
&=f_0(x).
\end{aligned}
$$

于是 $f|_M=f_0$。

---

## 三、保范延拓定理与连续线性泛函的构造

下面进入考试中应用最广泛的部分。

### 1. Hahn–Banach 保范延拓定理

设 $X$ 是实或复赋范线性空间，$M$ 是其线性子空间，$f_0\in M^*$。

则存在 $f\in X^*$，满足

$$
\boxed{
f|_M=f_0,\qquad \|f\|=\|f_0\|.
}
$$

**证明**

令

$$
p(x)=\|f_0\|\|x\|.
$$

由泛函范数的定义，

$$
|f_0(x)|\leqslant p(x),\qquad x\in M.
$$

应用前面建立的 Hahn–Banach 定理，得到延拓 $f$，满足

$$
|f(x)|\leqslant\|f_0\|\|x\|.
$$

所以

$$
\|f\|\leqslant\|f_0\|.
$$

另一方面，由于 $f$ 是 $f_0$ 的延拓，

$$
\begin{aligned}
\|f_0\|
&=\sup_{\substack{x\in M\\\|x\|\leqslant1}}
|f(x)|\\
&\leqslant
\sup_{\substack{x\in X\\\|x\|\leqslant1}}
|f(x)|\\
&=\|f\|.
\end{aligned}
$$

故

$$
\|f\|=\|f_0\|.
$$

证毕。

这里记住三个使用条件。

- $X$ 无须完备。
- $M$ 无须是闭子空间。
- 原泛函 $f_0$ 必须是有界线性泛函。

---

### 第二章第 20 题　构造在指定点达到范数的泛函

设 $X$ 为赋范线性空间，$x_0\ne0$。证明存在 $f\in X^*$，使得

$$
\|f\|=1,\qquad f(x_0)=\|x_0\|.
$$

并由此证明连续线性泛函能够区分不同的点。

#### 构造动机

我们希望找到一个作用在整个 $X$ 上的泛函，但目前只规定了它在 $x_0$ 处的值。

那么先考虑包含 $x_0$ 的最小线性子空间

$$
M=\operatorname{span}\{x_0\}.
$$

如果这样的泛函存在，那么由线性，

$$
f(\lambda x_0)
=\lambda f(x_0)
=\lambda\|x_0\|.
$$

因此我们已经知道应该如何定义它了。

#### 证明

在 $M$ 上定义

$$
\boxed{
f_0(\lambda x_0)=\lambda\|x_0\|.
}
$$

由于 $x_0\ne0$，每个向量的表示唯一，故 $f_0$ 良定义且线性。

又有

$$
\begin{aligned}
|f_0(\lambda x_0)|
&=|\lambda|\|x_0\|\\
&=\|\lambda x_0\|.
\end{aligned}
$$

所以

$$
\|f_0\|=1.
$$

由 Hahn–Banach 保范延拓定理，存在 $f\in X^*$，满足

$$
f|_M=f_0,\qquad \|f\|=1.
$$

特别地，

$$
f(x_0)=f_0(x_0)=\|x_0\|.
$$

证毕。

注意不能将原泛函定义成

$$
f_0(\lambda x_0)=\|\lambda x_0\|.
$$

因为这样定义得到的是

$$
|\lambda|\|x_0\|,
$$

已经失去了线性。

---

#### 推论一　连续线性泛函能够分离点

设 $x_1\ne x_2$。

令

$$
x_0=x_1-x_2\ne0.
$$

根据刚才的结论，存在 $f\in X^*$，满足

$$
f(x_1-x_2)=\|x_1-x_2\|>0.
$$

由线性，

$$
f(x_1)-f(x_2)>0.
$$

因此

$$
f(x_1)\ne f(x_2).
$$

这一结论经常以其逆否形式出现：

$$
\boxed{
\big[\forall f\in X^*,\ f(x)=f(y)\big]
\Longrightarrow x=y.
}
$$

特别地，

$$
\boxed{
\big[\forall f\in X^*,\ f(x)=0\big]
\Longrightarrow x=0.
}
$$

以后证明两个向量相等时，就多了一种办法。只需要证明任意连续线性泛函作用在它们上面的结果相同。

---

#### 推论二　利用对偶空间表示原空间的范数

对于任意 $f\in X^*$，若 $\|f\|\leqslant1$，则

$$
|f(x)|\leqslant\|x\|.
$$

所以

$$
\sup_{\|f\|\leqslant1}|f(x)|
\leqslant\|x\|.
$$

而第 20 题告诉我们，对每个非零 $x$，存在一个范数为 $1$ 的泛函 $f_x$，使得

$$
f_x(x)=\|x\|.
$$

于是

$$
\boxed{
\|x\|=\max_{\substack{f\in X^*\\\|f\|\leqslant1}}
|f(x)|.
}
$$

这个公式非常重要。

我们原先定义泛函的范数时，有

$$
\|f\|=\sup_{\|x\|\leqslant1}|f(x)|.
$$

现在反过来得到

$$
\|x\|=\sup_{\|f\|\leqslant1}|f(x)|.
$$

将两个公式放在一起看：

$$
\begin{aligned}
\|f\|&=\sup_{\|x\|\leqslant1}|f(x)|,\\
\|x\|&=\sup_{\|f\|\leqslant1}|f(x)|.
\end{aligned}
$$

原空间元素与对偶空间元素的地位，在这里呈现出一种对称性。

固定 $f$，则

$$
x\longmapsto f(x)
$$

是 $X$ 上的连续线性泛函。

那么固定 $x$，考虑

$$
f\longmapsto f(x),
$$

它便是 $X^*$ 上的连续线性泛函，即 $X^{**}$ 的元素。

这就是后面要学习的自然嵌入

$$
J:X\longrightarrow X^{**},
\qquad (Jx)(f)=f(x).
$$

而刚才的范数公式恰好说明

$$
\|Jx\|=\|x\|.
$$

这也解释了为什么 Hahn–Banach 定理是研究自反空间的基础。

---

### 2. 第 20 题的反问　给定泛函是否一定能够达到范数

第 20 题已经证明了

$$
\forall x\ne0,\quad
\exists f\in X^*,\quad
\|f\|=1,\quad f(x)=\|x\|.
$$

现在交换两个量词的位置。

给定一个 $\|f\|=1$ 的泛函，是否一定存在单位向量 $x$，使得

$$
f(x)=1?
$$

答案是否定的。

#### 原题反例

在 $c_0$ 上定义

$$
F(x)=\sum_{n=1}^{\infty}\frac{x_n}{2^n},
$$

其中

$$
c_0=\{x=(x_n):x_n\to0\},
\qquad
\|x\|_\infty=\sup_n|x_n|.
$$

#### 第一步　证明 $\|F\|=1$

首先，

$$
\begin{aligned}
|F(x)|
&\leqslant\sum_{n=1}^{\infty}2^{-n}|x_n|\\
&\leqslant\|x\|_\infty
\sum_{n=1}^{\infty}2^{-n}\\
&=\|x\|_\infty.
\end{aligned}
$$

故

$$
\|F\|\leqslant1.
$$

接下来需要给出反向估计。

如果允许我们取

$$
x=(1,1,1,\ldots),
$$

那么立即就有

$$
F(x)=1.
$$

但这个向量不属于 $c_0$。

因此自然地考虑它的截断

$$
x^{(N)}
=(\underbrace{1,\ldots,1}_{N\text{ 项}},0,0,\ldots).
$$

显然

$$
x^{(N)}\in c_0,\qquad
\|x^{(N)}\|_\infty=1.
$$

并且

$$
F(x^{(N)})
=\sum_{n=1}^N2^{-n}
=1-2^{-N}\longrightarrow1.
$$

因此

$$
\boxed{\|F\|=1.}
$$

#### 第二步　证明范数不能达到

任取 $x\in c_0$，满足 $\|x\|_\infty=1$。

由于 $x_n\to0$，存在 $N=N(x)$，使得

$$
n>N\Longrightarrow|x_n|\leqslant\frac12.
$$

于是

$$
\begin{aligned}
|F(x)|
&\leqslant
\sum_{n=1}^N2^{-n}
+\frac12\sum_{n>N}2^{-n}\\
&=1-2^{-N}+\frac12 2^{-N}\\
&=1-2^{-N-1}\\
&<1.
\end{aligned}
$$

故不存在单位向量 $x$，使得

$$
|F(x)|=1.
$$

证毕。

这里有一个细节值得注意。

对每个 $x$，我们都有严格不等式

$$
|F(x)|<1,
$$

但不能由此推出 $\|F\|<1$。

原因在于 $N=N(x)$ 依赖于所选择的向量，无法得到一个对所有单位向量统一成立的正常数 $\delta$，使得

$$
|F(x)|\leqslant1-\delta.
$$

这与我们之前复习的逐点有界和一致有界之间的区别非常相似。

#### 与自反空间的联系

如果 $X$ 是有限维空间，单位闭球紧，连续函数自然能够达到最大值。

如果 $X$ 是 Hilbert 空间，则可以利用 Riesz 表示定理证明每个连续线性泛函都能达到范数。

进一步，在自反 Banach 空间中，这一结论仍然成立，后面可以利用单位闭球的弱紧性证明。

所以这道反例也为后面的自反空间埋下了伏笔。

---

## 四、子空间与点的分离

### 第二章第 21 题　距离的对偶表示

这一题是整个专题中我最希望你真正理解的一道题。

设 $M$ 为赋范空间 $X$ 的线性子空间，$x_0\in X$，记

$$
d=\operatorname{dist}(x_0,M)
=\inf_{y\in M}\|x_0-y\|.
$$

原题要求证明两个结论。

1. 若 $f\in X^*$ 且 $f|_M=0$，则

$$
|f(x_0)|\leqslant d\|f\|.
$$

2. 若 $d>0$，则存在 $f\in X^*$，使得

$$
f|_M=0,\qquad f(x_0)=d,\qquad\|f\|=1.
$$

### 1. 第一问　距离为什么会出现

由于 $f$ 在 $M$ 上恒为零，对于任意 $y\in M$，都有

$$
f(x_0)=f(x_0)-f(y)=f(x_0-y).
$$

所以

$$
|f(x_0)|
\leqslant \|f\|\|x_0-y\|.
$$

对 $y\in M$ 取下确界，得到

$$
\boxed{|f(x_0)|\leqslant d\|f\|.}
$$

这一问非常简单，却直接决定了第二问应该如何构造。

假设要求 $\|f\|\leqslant1$，又要求 $f|_M=0$，那么必然有

$$
|f(x_0)|\leqslant d.
$$

因此，$d$ 是我们在 $x_0$ 处能够取得的最大可能模长的上界。

第二问要证明这个上界确实能够达到。

### 2. 第二问　如何想到 $g(y+\lambda x_0)=\lambda d$

我们需要满足

$$
f(y)=0,\quad y\in M,
$$

以及

$$
f(x_0)=d.
$$

考虑包含这些向量的最小线性子空间

$$
E=M+\operatorname{span}\{x_0\}.
$$

假设所求泛函已经存在，那么

$$
\begin{aligned}
f(y+\lambda x_0)
&=f(y)+\lambda f(x_0)\\
&=\lambda d.
\end{aligned}
$$

所以自然定义

$$
\boxed{g(y+\lambda x_0)=\lambda d.}
$$

这与第 20 题构造泛函的过程完全相同。

#### 验证良定义性

由于

$$
d>0,
$$

因此

$$
x_0\notin\overline M,
$$

特别地 $x_0\notin M$。

故 $y+\lambda x_0$ 的分解唯一，$g$ 良定义且线性。

#### 验证有界性

需要证明

$$
|g(y+\lambda x_0)|
\leqslant\|y+\lambda x_0\|.
$$

将定义代入，也就是证明

$$
|\lambda|d\leqslant\|y+\lambda x_0\|.
$$

现在回忆 $d$ 的定义：

$$
d\leqslant\|x_0-z\|,
\qquad \forall z\in M.
$$

为了使用它，我们需要从

$$
\|y+\lambda x_0\|
$$

中提取一个 $x_0$。

当 $\lambda\ne0$ 时，

$$
\begin{aligned}
\|y+\lambda x_0\|
&=|\lambda|
\left\|x_0+\frac y\lambda\right\|\\
&=|\lambda|
\left\|x_0-\left(-\frac y\lambda\right)\right\|\\
&\geqslant|\lambda|d\\
&=|g(y+\lambda x_0)|.
\end{aligned}
$$

其中使用了

$$
-\frac y\lambda\in M.
$$

当 $\lambda=0$ 时不等式显然成立。

因此

$$
\|g\|\leqslant1.
$$

#### 延拓并证明范数恰好等于 1

由 Hahn–Banach 定理，存在 $f\in X^*$，满足

$$
f|_E=g,\qquad \|f\|=\|g\|\leqslant1.
$$

所以

$$
f|_M=0,\qquad f(x_0)=d.
$$

再利用第一问，

$$
d=|f(x_0)|\leqslant d\|f\|.
$$

由于 $d>0$，两边除以 $d$，得到

$$
\|f\|\geqslant1.
$$

综上，

$$
\boxed{\|f\|=1.}
$$

证毕。

这里很容易遗漏最后一步。我们在构造时只证明了 $\|g\|\leqslant1$，保范延拓之后也只能直接得到 $\|f\|\leqslant1$。还需要通过第一问得到反向估计。

---

### 3. 第 21 题实际上证明了什么

将两问合并起来，对于任意线性子空间 $M$，都有

$$
\boxed{
\operatorname{dist}(x,M)
=
\max_{\substack{f\in X^*\\
\|f\|\leqslant1\\
f|_M=0}}
|f(x)|.
}
$$

当 $d=0$ 时，由第一问即可得到该公式。

当 $M=\{0\}$ 时，这个公式便退化为第 20 题的范数公式

$$
\|x\|=\max_{\|f\|\leqslant1}|f(x)|.
$$

所以第 20 题实际上是第 21 题的特殊情形。

#### 与刚刚复习过的 Hilbert 空间相联系

假设 $X=H$ 是 Hilbert 空间，$M$ 是闭线性子空间。

根据正交投影定理，

$$
x_0=P_Mx_0+z,\qquad z\in M^\perp.
$$

并且

$$
d=\|z\|.
$$

当 $d>0$ 时，直接定义

$$
f(x)=\left\langle x,\frac z{\|z\|}\right\rangle.
$$

则

$$
\|f\|=1,
$$

对任意 $y\in M$，

$$
f(y)=0,
$$

而

$$
\begin{aligned}
f(x_0)
&=\left\langle P_Mx_0+z,\frac z{\|z\|}\right\rangle\\
&=\|z\|\\
&=d.
\end{aligned}
$$

在 Hilbert 空间中，我们通过寻找垂直于 $M$ 的向量完成这一构造。

在一般赋范空间中，Hahn–Banach 定理保证存在一个在 $M$ 上为零的连续线性泛函，承担类似的作用。

更重要的是，一般赋范空间中即便不存在最佳逼近元，第 21 题的结论依然成立。

---

## 五、由 Hahn–Banach 定理得到的几个重要变式

这一部分很可能以不同于原复习题的形式出现。

### 变式一　利用连续线性泛函判定稠密性

设 $M$ 是赋范空间 $X$ 的线性子空间，证明

$$
\boxed{
\overline M=X
\iff
\big(f\in X^*,\ f|_M=0\Longrightarrow f=0\big).
}
$$

#### 必要性

设 $\overline M=X$。

若 $f\in X^*$ 且 $f|_M=0$，则任取 $x\in X$，存在 $x_n\in M$，使得

$$
x_n\longrightarrow x.
$$

由 $f$ 的连续性，

$$
f(x)=\lim_{n\to\infty}f(x_n)=0.
$$

故 $f=0$。

#### 充分性

使用反证法。

假设

$$
\overline M\ne X,
$$

则存在

$$
x_0\notin\overline M.
$$

于是

$$
d=\operatorname{dist}(x_0,M)>0.
$$

由第 21 题，存在 $f\in X^*$，满足

$$
f|_M=0,\qquad f(x_0)=d>0.
$$

这说明 $f\ne0$，与假设矛盾。

故

$$
\overline M=X.
$$

证毕。

以后证明一个子空间稠密，可以尝试以下两种方法。

- 直接构造逼近序列。
- 证明所有在该子空间上消失的连续线性泛函都只能是零泛函。

第二种方法往往能避开直接构造逼近序列的困难。

---

### 变式二　为什么 $x_0\notin M$ 还不够

设

$$
X=\ell^2,\qquad M=c_{00},
$$

其中 $c_{00}$ 是所有只有有限个非零项的数列组成的空间。

取

$$
x_0=\left(1,\frac12,\frac13,\ldots\right).
$$

显然

$$
x_0\in\ell^2,\qquad x_0\notin c_{00}.
$$

但是令

$$
x^{(N)}
=\left(1,\frac12,\ldots,\frac1N,0,\ldots\right),
$$

则

$$
\|x^{(N)}-x_0\|_2^2
=\sum_{n>N}\frac1{n^2}\longrightarrow0.
$$

所以

$$
\operatorname{dist}(x_0,M)=0.
$$

此时如果有连续线性泛函 $f$ 满足 $f|_M=0$，则必然有

$$
f(x_0)
=\lim_{N\to\infty}f(x^{(N)})
=0.
$$

因此无法通过连续线性泛函将 $x_0$ 与 $M$ 分离。

这里需要区分两个条件：

| 条件 | 可以得到的结论 |
|---|---|
| $x_0\notin M$ | 可以在 $M+\operatorname{span}\{x_0\}$ 上定义相应的线性泛函 |
| $x_0\notin\overline M$ | 可以构造相应的连续线性泛函，并保范延拓 |
| $M$ 闭且 $x_0\notin M$ | 自动满足 $d(x_0,M)>0$ |

这也是为什么许多 Hahn–Banach 分离问题要求子空间是闭的。

---

### 变式三　闭子空间可以表示成若干超平面的交

设 $M$ 是赋范空间 $X$ 的闭线性子空间，证明

$$
\boxed{
M=\bigcap_{\substack{f\in X^*\\f|_M=0}}\ker f.
}
$$

首先，任意满足 $f|_M=0$ 的泛函，都有

$$
M\subseteq\ker f.
$$

故

$$
M\subseteq
\bigcap_{f|_M=0}\ker f.
$$

反过来，任取 $x_0\notin M$。

由于 $M$ 闭，

$$
d(x_0,M)>0.
$$

由第 21 题，存在 $f\in X^*$，满足

$$
f|_M=0,\qquad f(x_0)\ne0.
$$

所以 $x_0\notin\ker f$，从而

$$
x_0\notin\bigcap_{f|_M=0}\ker f.
$$

反向包含关系成立。

事实上，即使 $M$ 不闭，也可以得到

$$
\boxed{
\overline M=
\bigcap_{\substack{f\in X^*\\f|_M=0}}\ker f.
}
$$

这个结论将来还可以用来证明线性子空间的弱闭包与范数闭包相同。

---

## 六、在指定的若干点上构造泛函

### 第二章第 24 题

这道题与第 20、21 题使用的是同一种数学方法，因此我们先处理它。

设 $x_1,\ldots,x_n$ 线性无关，$C_1,\ldots,C_n$ 为给定标量，$M>0$。

证明存在 $f\in X^*$，使得

$$
f(x_j)=C_j,\qquad \|f\|\leqslant M
$$

的充要条件是对任意标量 $\alpha_1,\ldots,\alpha_n$，有

$$
\left|\sum_{j=1}^n\alpha_jC_j\right|
\leqslant
M\left\|\sum_{j=1}^n\alpha_jx_j\right\|.
$$

进一步证明存在 $f_1,\ldots,f_n\in X^*$，满足

$$
f_i(x_j)=\delta_{ij}.
$$

#### 必要性

由线性及有界性，

$$
\begin{aligned}
\left|\sum_{j=1}^n\alpha_jC_j\right|
&=\left|\sum_{j=1}^n\alpha_jf(x_j)\right|\\
&=\left|f\left(\sum_{j=1}^n\alpha_jx_j\right)\right|\\
&\leqslant\|f\|
\left\|\sum_{j=1}^n\alpha_jx_j\right\|\\
&\leqslant M
\left\|\sum_{j=1}^n\alpha_jx_j\right\|.
\end{aligned}
$$

#### 充分性

考虑

$$
E=\operatorname{span}\{x_1,\ldots,x_n\}.
$$

根据希望得到的取值，直接定义

$$
\boxed{
g\left(\sum_{j=1}^n\alpha_jx_j\right)
=\sum_{j=1}^n\alpha_jC_j.
}
$$

由于 $x_1,\ldots,x_n$ 线性无关，表示唯一，故 $g$ 良定义且线性。

而题设的不等式恰好说明

$$
|g(x)|\leqslant M\|x\|,
\qquad x\in E.
$$

因此

$$
\|g\|\leqslant M.
$$

由 Hahn–Banach 定理，将 $g$ 保范延拓到整个空间 $X$，即得

$$
f(x_j)=C_j,\qquad\|f\|\leqslant M.
$$

证毕。

#### 第二问　构造坐标泛函

固定 $i$，在 $E$ 上定义

$$
g_i\left(\sum_{j=1}^n\alpha_jx_j\right)
=\alpha_i.
$$

自然有

$$
g_i(x_j)=
\begin{cases}
1,&i=j,\\
0,&i\ne j.
\end{cases}
$$

由于 $E$ 是有限维赋范空间，有限维空间上的线性泛函一定连续。

故 $g_i\in E^*$。

分别利用 Hahn–Banach 定理进行保范延拓，就得到

$$
\boxed{f_i(x_j)=\delta_{ij}.}
$$

这里使用了之前复习的有限维空间上的线性算子自动连续这一结论。

#### 进一步的变式　这些泛函的范数最小是多少

固定 $i$，记

$$
M_i=\operatorname{span}\{x_j:j\ne i\}.
$$

我们希望

$$
f_i(x_i)=1,\qquad f_i|_{M_i}=0.
$$

由于线性无关，

$$
x_i\notin M_i.
$$

又由于 $M_i$ 有限维，所以它是闭的。

令

$$
d_i=\operatorname{dist}(x_i,M_i)>0.
$$

由第 21 题第一问，

$$
1=|f_i(x_i)|\leqslant d_i\|f_i\|.
$$

所以

$$
\|f_i\|\geqslant\frac1{d_i}.
$$

另一方面，第 21 题第二问保证存在 $h_i$，满足

$$
\|h_i\|=1,\qquad
h_i(x_i)=d_i,\qquad
h_i|_{M_i}=0.
$$

令

$$
f_i=\frac{h_i}{d_i}.
$$

则

$$
f_i(x_j)=\delta_{ij},
\qquad
\|f_i\|=\frac1{d_i}.
$$

因此

$$
\boxed{
\min_{f_i(x_j)=\delta_{ij}}\|f_i\|
=
\frac1{\operatorname{dist}(x_i,M_i)}.
}
$$

举一个非常直观的例子。

在欧氏平面中取

$$
x_1=(1,0),\qquad x_2=(1,\varepsilon),\qquad \varepsilon>0.
$$

要求

$$
f(x_1)=0,\qquad f(x_2)=1.
$$

直接计算得到

$$
f(s,t)=\frac{t}{\varepsilon}.
$$

于是

$$
\|f\|=\frac1{\varepsilon}.
$$

当两个向量越来越接近时，要通过一个线性泛函使它们的函数值相差 $1$，所需的泛函范数就会越来越大。

这正是第 21 题的几何意义。

---

## 七、利用泛函将向量问题转化为实值函数问题

### 第二章第 22 题　向量值函数的中值定理

设 $Y$ 是赋范空间，

$$
u:(a,b)\longrightarrow Y
$$

可微，且 $a<t_1<t_2<b$。

证明存在 $\xi\in(t_1,t_2)$，使得

$$
\|u(t_2)-u(t_1)\|
\leqslant(t_2-t_1)\|u'(\xi)\|.
$$

并讨论相应的向量等式是否成立。

### 1. 为什么不能直接使用中值定理

我们熟悉的拉格朗日中值定理适用于实值函数。

现在 $u(t)$ 是一个向量，不能直接套用。

一种容易想到的办法是考虑

$$
\varphi(t)=\|u(t)-u(t_1)\|.
$$

但是，即使 $u$ 可微，范数函数也未必处处可微。

例如

$$
u(t)=tv,\qquad v\ne0,
$$

则

$$
\|u(t)\|=|t|\|v\|,
$$

在 $t=0$ 处不可微。

因此，我们希望找到一个连续线性泛函，既能把向量变成标量，又能保留左端所要求的范数。

这正是第 20 题提供的工具。

### 2. 证明

令

$$
z=u(t_2)-u(t_1).
$$

若 $z=0$，结论显然成立。

若 $z\ne0$，由第 20 题，存在 $f\in Y^*$，满足

$$
\|f\|=1,\qquad f(z)=\|z\|.
$$

定义实值函数

$$
\varphi(t)=\operatorname{Re}f(u(t)).
$$

若 $Y$ 是实空间，可以直接取

$$
\varphi(t)=f(u(t)).
$$

由于 $f$ 连续线性，

$$
\begin{aligned}
\varphi'(t)
&=\lim_{h\to0}
\operatorname{Re}f\left(
\frac{u(t+h)-u(t)}h
\right)\\
&=\operatorname{Re}f(u'(t)).
\end{aligned}
$$

由拉格朗日中值定理，存在 $\xi\in(t_1,t_2)$，使得

$$
\varphi(t_2)-\varphi(t_1)
=(t_2-t_1)\varphi'(\xi).
$$

于是

$$
\begin{aligned}
\|u(t_2)-u(t_1)\|
&=\|z\|\\
&=\operatorname{Re}f(z)\\
&=\varphi(t_2)-\varphi(t_1)\\
&=(t_2-t_1)\operatorname{Re}f(u'(\xi))\\
&\leqslant(t_2-t_1)|f(u'(\xi))|\\
&\leqslant(t_2-t_1)\|u'(\xi)\|.
\end{aligned}
$$

证毕。

整个证明的关键在于，**先针对端点之差选择一个固定的泛函，再对复合函数应用实值中值定理。**

如果泛函随着 $t$ 发生变化，求导时就无法直接得到上述公式。

### 3. 向量等式为什么不成立

取

$$
u(t)=(\cos t,\sin t),
\qquad t\in\mathbb R.
$$

令 $t_1=0,t_2=2\pi$。

显然

$$
u(2\pi)-u(0)=0.
$$

但是

$$
u'(t)=(-\sin t,\cos t),
$$

所以

$$
\|u'(t)\|=1.
$$

因此不存在 $\xi\in(0,2\pi)$，使得

$$
u(2\pi)-u(0)=2\pi u'(\xi).
$$

从几何上看，一个质点沿圆周运动一圈，回到了起点 $(1,0)$，位移为零，但整个运动过程中速度从未为零。

#### 典型变式

设 $u:(a,b)\to Y$ 可微，且

$$
\|u'(t)\|\leqslant C,\qquad t\in(a,b).
$$

则由刚刚的结论，

$$
\boxed{
\|u(t)-u(s)\|\leqslant C|t-s|.
}
$$

特别地，若

$$
u'(t)\equiv0,
$$

则 $u$ 是常值函数。

这些结论在一般赋范空间中均成立，无须假设空间完备，也没有要求 $u'$ 连续。

---

## 八、利用次线性泛函构造广义极限

### 第二章第 23 题

这道题与第 18 题直接相关，同时也为后面的对偶空间做准备。

在实数域上的 $\ell^\infty$ 中，令

$$
p(x)=\limsup_{n\to\infty}x_n.
$$

证明 $p$ 是次线性泛函，并将收敛数列空间 $c$ 上的极限泛函延拓为 $F\in(\ell^\infty)^*$，使得

$$
\liminf_{n\to\infty}x_n
\leqslant F(x)
\leqslant\limsup_{n\to\infty}x_n.
$$

求 $\|F\|$，并证明不存在 $a\in\ell^1$，使得

$$
F(x)=\sum_{n=1}^{\infty}a_nx_n
$$

对所有 $x\in\ell^\infty$ 成立。

### 1. 为什么要选取上极限作为次线性泛函

我们已经有一个熟悉的线性泛函

$$
f_0:c\longrightarrow\mathbb R,
\qquad f_0(x)=\lim_{n\to\infty}x_n.
$$

现在希望给所有有界数列赋予一个类似于极限的值。

对于一个不收敛的数列，例如

$$
x=(1,-1,1,-1,\ldots),
$$

普通极限不存在，但仍然有

$$
\liminf x_n=-1,\qquad
\limsup x_n=1.
$$

我们希望构造出来的广义极限落在这个区间内，同时保留线性。

观察所要求的不等式右端

$$
F(x)\leqslant\limsup x_n,
$$

它恰好符合实 Hahn–Banach 定理中的支配条件。

因此自然选择

$$
p(x)=\limsup x_n.
$$

### 2. 证明 $p$ 是次线性泛函

由于 $x\in\ell^\infty$，所以上极限是有限实数。

对任意 $\lambda\geqslant0$，

$$
p(\lambda x)
=\limsup_n(\lambda x_n)
=\lambda\limsup_nx_n
=\lambda p(x).
$$

再证明次可加性。

对每一个 $N$，有

$$
\sup_{n\geqslant N}(x_n+y_n)
\leqslant
\sup_{n\geqslant N}x_n
+
\sup_{n\geqslant N}y_n.
$$

令 $N\to\infty$，得到

$$
\limsup_n(x_n+y_n)
\leqslant
\limsup_nx_n+\limsup_ny_n.
$$

即

$$
p(x+y)\leqslant p(x)+p(y).
$$

故 $p$ 是次线性泛函。

### 3. 利用 Hahn–Banach 定理进行延拓

在 $c$ 上定义

$$
f_0(x)=\lim_nx_n.
$$

由于收敛数列的极限等于上极限，

$$
f_0(x)=p(x),\qquad x\in c.
$$

因此满足 Hahn–Banach 定理的条件。

存在实线性泛函

$$
F:\ell^\infty\to\mathbb R,
$$

满足

$$
F|_c=f_0,\qquad
F(x)\leqslant\limsup_nx_n.
$$

目前只得到了上界。

如何得到下界？

对 $-x$ 使用同一个不等式，

$$
\begin{aligned}
-F(x)
&=F(-x)\\
&\leqslant\limsup_n(-x_n)\\
&=-\liminf_nx_n.
\end{aligned}
$$

所以

$$
F(x)\geqslant\liminf_nx_n.
$$

综上，

$$
\boxed{
\liminf_nx_n\leqslant F(x)\leqslant\limsup_nx_n.
}
$$

这里实际上使用了实 Hahn–Banach 定理的一个一般性质。

只要

$$
F(x)\leqslant p(x),
$$

利用线性就自动有

$$
\boxed{-p(-x)\leqslant F(x)\leqslant p(x).}
$$

第 23 题正是这个公式的一次具体应用。

### 4. 求泛函范数

由双边估计，

$$
-\|x\|_\infty
\leqslant F(x)
\leqslant\|x\|_\infty.
$$

因此

$$
\|F\|\leqslant1.
$$

取常数列

$$
\mathbf1=(1,1,1,\ldots).
$$

由于 $\mathbf1\in c$，且 $F$ 延拓了普通极限泛函，

$$
F(\mathbf1)=1.
$$

又有

$$
\|\mathbf1\|_\infty=1.
$$

故

$$
\boxed{\|F\|=1.}
$$

### 5. 证明 $F$ 不能由 $\ell^1$ 中的数列表示

反设存在 $a=(a_n)\in\ell^1$，使得

$$
F(x)=\sum_{n=1}^{\infty}a_nx_n.
$$

考虑标准单位向量

$$
e_k=(0,\ldots,0,1,0,\ldots).
$$

一方面，根据假设的表示，

$$
F(e_k)=a_k.
$$

另一方面，$e_k$ 作为一个数列收敛于零，因此

$$
F(e_k)=\lim_{n\to\infty}(e_k)_n=0.
$$

于是

$$
a_k=0,\qquad\forall k.
$$

所以 $a=0$，进而

$$
F(\mathbf1)=0.
$$

但前面已经证明

$$
F(\mathbf1)=1.
$$

矛盾。

证毕。

---

### 6. 这道题与稠密性的深层联系

这里有一个很值得思考的现象。

我们已经知道

$$
F(e_k)=0,\qquad\forall k.
$$

为什么不能直接得到 $F=0$？

在有限维空间中，一个线性泛函在所有基向量上的值均为零，当然就是零泛函。

而在 $\ell^\infty$ 中，

$$
\operatorname{span}\{e_1,e_2,\ldots\}=c_{00}.
$$

并且在上确界范数下，

$$
\boxed{\overline{c_{00}}=c_0\ne\ell^\infty.}
$$

事实上，对任意 $x\in c_0$，截断数列

$$
x^{(N)}=(x_1,\ldots,x_N,0,\ldots)
$$

满足

$$
\|x-x^{(N)}\|_\infty
=\sup_{n>N}|x_n|\longrightarrow0.
$$

但对于常数列 $\mathbf1$，任意 $y\in c_{00}$ 都满足

$$
\|\mathbf1-y\|_\infty\geqslant1.
$$

因此，知道 $F(e_k)=0$ 对所有 $k$ 成立，只能推出

$$
F|_{c_0}=0.
$$

完全有可能出现

$$
F|_{c_0}=0,\qquad F(\mathbf1)=1.
$$

事实上，这又恰好是第 21 题的一个具体应用。

取

$$
X=\ell^\infty,\qquad M=c_0,\qquad x_0=\mathbf1.
$$

容易验证

$$
\operatorname{dist}(\mathbf1,c_0)=1.
$$

所以根据第 21 题，存在 $F\in(\ell^\infty)^*$，满足

$$
F|_{c_0}=0,\qquad
F(\mathbf1)=1,\qquad
\|F\|=1.
$$

由此已经可以证明 $\ell^\infty$ 上存在无法由 $\ell^1$ 数列表示的连续线性泛函。

这也是后面对偶空间中非常重要的一个区别：

$$
\boxed{
(c_0)^*\cong\ell^1,\qquad
(\ell^1)^*\cong\ell^\infty,
}
$$

但是 $\ell^1$ 通过自然配对所得到的泛函只占 $(\ell^\infty)^*$ 的一部分。

---

## 九、将这七道题放在一起看

Hahn–Banach 定理在具体题目中的应用，可以归结为下面几种构造。

| 复习题 | 已知或希望得到的条件 | 原泛函的构造 |
|---|---|---|
| 第 18 题 | 增加一个新方向 | $f_1(x+ty_0)=f_0(x)+tc$ |
| 第 19 题 | 已知复线性泛函的实部 | $f(x)=g(x)-ig(ix)$ |
| 第 20 题 | 在指定点取到范数 | $g(\lambda x_0)=\lambda\lVert x_0\rVert$ |
| 第 21 题 | 在子空间上为零 | $g(y+\lambda x_0)=\lambda d$ |
| 第 22 题 | 将向量值函数转化为实值函数 | $\varphi(t)=\operatorname{Re}f(u(t))$ |
| 第 23 题 | 构造广义极限 | $p(x)=\limsup x_n$ |
| 第 24 题 | 指定多个向量上的取值 | $g(\sum\alpha_jx_j)=\sum\alpha_jC_j$ |

其中第 20、21、24 题尤其具有统一性。

遇到构造连续线性泛函的问题，先考虑题目指定了哪些向量上的取值，再考虑这些向量生成的最小线性子空间。由线性确定泛函的表达式之后，依次验证良定义性、线性和有界性，最后进行保范延拓。

这一专题最值得保留下来的两个公式是

$$
\boxed{
\|x\|=\max_{\|f\|\leqslant1}|f(x)|
}
$$

以及

$$
\boxed{
\operatorname{dist}(x,M)
=\max_{\substack{\|f\|\leqslant1\\f|_M=0}}|f(x)|.
}
$$

前者引出对偶空间与自反性，后者引出稠密性与几何分离问题。
