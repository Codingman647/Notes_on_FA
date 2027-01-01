# 专题三　Hilbert 空间、Riesz 表示定理与变分问题

这五道题之间有一条非常清晰的数学主线。

| 题号 | 主要内容 | 实际上解决的问题 |
|---|---|---|
| 第 7 题 | Riesz 表示向量 | 如何用向量表示泛函 |
| 第 8 题 | 有界半双线性型 | 如何用算子表示半双线性型 |
| 第 9 题 | 齐次 Dirichlet 问题 | 如何用表示定理证明偏微分方程有解 |
| 第 10 题 | 非齐次 Dirichlet 问题 | 如何处理非零边界条件 |
| 第 16 题 | 一般变分问题 | 如何构造合适的 Hilbert 空间 |

我们先从一个非常简单的线性代数问题开始。

## 一、为什么 Riesz 表示定理能够用来解方程？

考虑线性方程组

$$
Au=b,
$$

其中 $A\in\mathbb R^{n\times n}$ 是实对称正定矩阵。

我们当然知道 $u=A^{-1}b$。

但是现在换一种思路。

对于任意 $v\in\mathbb R^n$，方程可以等价地写成

$$
v^TAu=v^Tb.
$$

由于 $A$ 对称正定，可以定义一个新的内积

$$
(u,v)_A=v^TAu.
$$

另一方面，定义线性泛函

$$
F(v)=v^Tb.
$$

于是原来的线性方程组就转化成了

$$
\boxed{\text{寻找 }u\in\mathbb R^n,\quad
(u,v)_A=F(v),\quad\forall v\in\mathbb R^n.}
$$

现在利用 Riesz 表示定理，立即知道存在唯一的 $u$ 满足上述等式。

这里有一件非常有意思的事情。

对于同一个泛函 $F(v)=v^Tb$，在标准欧氏内积下，它的表示向量是 $b$。

而在新内积 $(\cdot,\cdot)_A$ 下，它的表示向量却是 $A^{-1}b$。

**通过改变内积，我们将求解方程的问题转化成了寻找泛函的表示向量的问题。**

这就是后面第 9、10、16 题的基本思想。

## 二、Riesz 表示定理及其几何意义

### 1. 定理的准确表述

设 $H$ 为 Hilbert 空间，约定内积对第一变元线性。

对于任意有界线性泛函 $f\in H^*$，存在唯一的 $y\in H$，使得

$$
\boxed{f(x)=(x,y),\qquad \forall x\in H.}
$$

并且

$$
\boxed{\|f\|=\|y\|.}
$$

这个定理里面有三个结论：

- 表示向量存在；
- 表示向量唯一；
- 表示向量的范数等于泛函的范数。

注意定理的两个重要前提：

- $H$ 必须是 Hilbert 空间；
- $f$ 必须是有界线性泛函。

后面三道变分问题中的大量工作，实际上都是为了验证这两个条件。

### 2. 为什么这个定理能够成立？

先考虑三维空间中的线性泛函

$$
f(x)=2x_1+3x_2-x_3.
$$

显然

$$
f(x)=(x,(2,3,-1)).
$$

而它的核

$$
\ker f=\{x:2x_1+3x_2-x_3=0\}
$$

是一个过原点的平面。表示向量 $y=(2,3,-1)$ 恰好就是这个平面的法向量。

这一点可以推广到一般 Hilbert 空间。

设 $f\neq0$，令 $M=\ker f$。

由于 $f$ 连续，所以 $M$ 是闭子空间。

由正交分解定理，

$$
H=M\oplus M^\perp.
$$

而 $f$ 的核是余维为 $1$ 的子空间，所以 $\dim M^\perp=1$。

这意味着，整个空间中只有一个独立的正交方向能够被泛函 $f$ 检测到。

设这个方向上的单位向量为 $e$，则任意 $x\in H$ 可以唯一写成

$$
x=x_0+(x,e)e,\qquad x_0\in M.
$$

于是

$$
\begin{aligned}
f(x)
&=f(x_0)+(x,e)f(e)\\
&=(x,e)f(e)\\
&=(x,\overline{f(e)}e).
\end{aligned}
$$

所以表示向量就是 $y=\overline{f(e)}e$。

在实 Hilbert 空间中则直接为 $f(e)e$。

这就是 Riesz 表示定理的几何来源。

## 三、第二章第 7 题

### 第（1）问

设 $X$ 为 Hilbert 空间，对固定的 $y\in X$，定义 $f_y(x)=(x,y)$。

证明 $f_y$ 是有界线性泛函，且 $\|f_y\|=\|y\|$。

#### 证明

由内积对第一变元的线性性，

$$
\begin{aligned}
f_y(\alpha x_1+\beta x_2)
&=(\alpha x_1+\beta x_2,y)\\
&=\alpha(x_1,y)+\beta(x_2,y)\\
&=\alpha f_y(x_1)+\beta f_y(x_2).
\end{aligned}
$$

所以 $f_y$ 线性。

由 Cauchy–Schwarz 不等式，

$$
|f_y(x)|=|(x,y)|\leq\|x\|\|y\|.
$$

故 $f_y$ 有界，且 $\|f_y\|\leq\|y\|$。

下面证明反向不等式。

当 $y=0$ 时，结论显然成立。

当 $y\neq0$ 时，取 $x=\frac{y}{\|y\|}$。则 $\|x\|=1$，并且

$$
\begin{aligned}
\|f_y\|
&\geq|f_y(x)|\\
&=\left|\left(\frac y{\|y\|},y\right)\right|\\
&=\frac{\|y\|^2}{\|y\|}\\
&=\|y\|.
\end{aligned}
$$

综上，

$$
\boxed{\|f_y\|=\|y\|.}
$$

### 第（2）问

设 $f(x)=ax_1+bx_2+cx_3$，其中 $a,b,c$ 不全为零。

则 $f(x)=(x,(a,b,c))$。故表示向量为

$$
\boxed{y=(a,b,c).}
$$

又因为

$$
\ker f=\{x:(x,y)=0\}=y^\perp,
$$

所以 $y$ 是平面 $f(x)=0$ 的法向量。

### 一个值得联系起来的结论

后面还会遇到一道关于 Hahn–Banach 定理的题目，讨论连续线性泛函是否一定能够在单位球面上取到范数。

在一般 Banach 空间中，答案是否定的。

但是在 Hilbert 空间中，由 Riesz 表示定理，任意非零连续线性泛函都具有表示 $f(x)=(x,y)$。

于是只需取 $x=\frac y{\|y\|}$，便有 $f(x)=\|f\|$。

因此

$$
\boxed{\text{非零 Hilbert 空间中的连续线性泛函一定能够在单位球面上取到范数。}}
$$

这可以与第二章第 6、20 题一起对比。

## 四、第二章第 8 题：如何由泛函构造算子？

**题目**　设 $X$ 为非零复 Hilbert 空间，内积对第一变元线性。设 $a(x,y)$ 对 $x$ 线性，对 $y$ 共轭线性，且

$$
|a(x,y)|\leq M\|x\|\|y\|.
$$

证明存在唯一的有界线性算子 $A:X\longrightarrow X$，使得

$$
a(x,y)=(x,Ay),
$$

并且

$$
\|A\|=\sup_{x\neq0,y\neq0}\frac{|a(x,y)|}{\|x\|\|y\|}.
$$

### 1. 最关键的一步：为什么固定 $y$？

我们已经知道 Riesz 表示定理可以解决的问题是 $f(x)=(x,z)$。

现在题目要求的是 $a(x,y)=(x,Ay)$。

将两者放在一起观察：

$$
\begin{aligned}
f(x)&=(x,z),\\
a(x,y)&=(x,Ay).
\end{aligned}
$$

只要固定 $y$，那么 $a(x,y)$ 就成为一个仅关于 $x$ 的泛函。

对这个泛函使用 Riesz 表示定理，就能得到一个向量 $z_y$。

随着 $y$ 的变化，表示向量也随之变化，于是自然产生一个映射

$$
y\longmapsto z_y.
$$

这就是我们要构造的算子 $A$。

### 2. 完整证明

#### 第一步：固定变量，构造泛函

固定任意 $y\in X$，定义 $f_y(x)=a(x,y)$。

由于 $a$ 对第一变元线性，所以 $f_y$ 线性。

又由题设，

$$
|f_y(x)|\leq M\|y\|\|x\|.
$$

因此

$$
f_y\in X^*,\qquad\|f_y\|\leq M\|y\|.
$$

由 Riesz 表示定理，存在唯一的 $z_y\in X$，使得

$$
f_y(x)=(x,z_y),\qquad\forall x\in X,
$$

并且 $\|z_y\|=\|f_y\|$。

定义

$$
\boxed{Ay=z_y.}
$$

于是 $a(x,y)=(x,Ay)$。

至此算子已经构造出来了，但还没有证明它线性。

#### 第二步：证明线性

任取 $y_1,y_2\in X$ 以及 $\alpha,\beta\in\mathbb C$。

对于任意 $x\in X$，

$$
\begin{aligned}
&(x,A(\alpha y_1+\beta y_2))\\
={}&a(x,\alpha y_1+\beta y_2)\\
={}&\overline\alpha a(x,y_1)+\overline\beta a(x,y_2)\\
={}&\overline\alpha(x,Ay_1)+\overline\beta(x,Ay_2)\\
={}&(x,\alpha Ay_1+\beta Ay_2).
\end{aligned}
$$

因此

$$
(x,A(\alpha y_1+\beta y_2)-\alpha Ay_1-\beta Ay_2)=0
$$

对任意 $x\in X$ 成立。

由内积的非退化性，

$$
A(\alpha y_1+\beta y_2)=\alpha Ay_1+\beta Ay_2.
$$

故 $A$ 线性。

**这里的两个共轭一定要注意。**

一个来自 $a$ 对第二变元的共轭线性，另一个来自内积对第二变元的共轭线性。

两者恰好相匹配，最终得到 $A$ 是线性的。

#### 第三步：证明有界性

由 Riesz 表示定理，

$$
\|Ay\|=\|f_y\|\leq M\|y\|.
$$

故 $A\in\mathcal L(X)$，$\|A\|\leq M$。

#### 第四步：计算算子范数

由第 7 题的结论，

$$
\|Ay\|=\sup_{x\neq0}\frac{|(x,Ay)|}{\|x\|}.
$$

因此

$$
\begin{aligned}
\|A\|
&=\sup_{y\neq0}\frac{\|Ay\|}{\|y\|}\\
&=\sup_{y\neq0}\frac1{\|y\|}\sup_{x\neq0}\frac{|(x,Ay)|}{\|x\|}\\
&=\sup_{x\neq0,y\neq0}\frac{|a(x,y)|}{\|x\|\|y\|}.
\end{aligned}
$$

这里实际上是连续使用了两次范数的定义。

#### 第五步：唯一性

设另有算子 $B$ 满足 $a(x,y)=(x,By)$。

则

$$
(x,Ay-By)=0,\qquad \forall x\in X.
$$

取 $x=Ay-By$，得到 $\|Ay-By\|^2=0$。

因此 $Ay=By$，又由于 $y$ 任意，所以 $A=B$。证毕。

### 3. 第 8 题的一个重要推广：伴随算子

假设给定一个有界线性算子 $T:H\to H$，要求证明存在唯一的有界线性算子 $T^*$，使得

$$
(Tx,y)=(x,T^*y).
$$

这就是伴随算子的存在性。

只需要令 $a(x,y)=(Tx,y)$。显然

$$
|a(x,y)|\leq\|T\|\|x\|\|y\|.
$$

由第 8 题，立即得到 $T^*$ 存在唯一，并且

$$
\begin{aligned}
\|T^*\|
&=\sup_{x\neq0,y\neq0}\frac{|(Tx,y)|}{\|x\|\|y\|}\\
&=\sup_{x\neq0}\frac{\|Tx\|}{\|x\|}\\
&=\|T\|.
\end{aligned}
$$

因此第 8 题的证明方法具有很强的通用性。

## 五、进入变分问题之前：必须掌握的几个概念

接下来的三道题都是实函数空间中的问题。

### 1. Sobolev 空间 $H^1(\Omega)$

定义

$$
H^1(\Omega)=\left\{u\in L^2(\Omega):
\frac{\partial u}{\partial x_i}\in L^2(\Omega),\ i=1,\ldots,n\right\}.
$$

这里的偏导数是弱导数。

所谓 $g_i$ 是 $u$ 关于第 $i$ 个变量的弱导数，是指

$$
\int_\Omega u\frac{\partial\varphi}{\partial x_i}\,dx
=-\int_\Omega g_i\varphi\,dx,\qquad
\forall\varphi\in C_c^\infty(\Omega).
$$

$H^1$ 上的标准内积为

$$
(u,v)_{H^1}=\int_\Omega(uv+\nabla u\cdot\nabla v)\,dx.
$$

对应的范数为

$$
\boxed{\|u\|_{H^1}=\left(\|u\|_2^2+\|\nabla u\|_2^2\right)^{1/2}.}
$$

最重要的已知结论是

$$
\boxed{H^1(\Omega)\text{ 是 Hilbert 空间。}}
$$

后面我们会反复利用它已经具有的完备性。

### 2. $H_0^1(\Omega)$

定义

$$
\boxed{H_0^1(\Omega)=\overline{C_c^\infty(\Omega)}^{\|\cdot\|_{H^1}}.}
$$

它是 $H^1(\Omega)$ 的闭子空间，因此同样是 Hilbert 空间。

在边界足够规则时，可以将其理解为具有零边界迹的 $H^1$ 函数构成的空间。

这个定义还有一个非常重要的用途。

任取 $v\in H_0^1(\Omega)$，均存在 $\varphi_n\in C_c^\infty(\Omega)$，使得

$$
\varphi_n\longrightarrow v\quad\text{于 }H^1(\Omega).
$$

也就是说，同时有

$$
\|\varphi_n-v\|_2\to0,
\qquad\|\nabla\varphi_n-\nabla v\|_2\to0.
$$

这就是第 9 题第一问中稠密性论证的依据。

### 3. Poincaré 不等式

设 $\Omega$ 是有界区域，则存在常数 $C_P>0$，使得对任意 $u\in H_0^1(\Omega)$，都有

$$
\boxed{\|u\|_2\leq C_P\|\nabla u\|_2.}
$$

它告诉我们，在零边界条件下，可以利用函数的梯度控制函数本身。

#### 为什么零边界条件这么重要？

假如在整个 $H^1(\Omega)$ 上考虑该不等式，取 $u(x)\equiv1$。

则 $\|\nabla u\|_2=0$，但是

$$
\|u\|_2=\sqrt{|\Omega|}>0.
$$

显然不等式不成立。

因此零边界条件排除了非零常数函数造成的问题。

这里先记住这一点，后面第 16 题会再次遇到。

## 六、第二章第 9 题：齐次 Dirichlet 问题

设 $\Omega\subset\mathbb R^n$ 为有界区域，$f\in L^2(\Omega)$，考虑

$$
\begin{cases}
-\Delta u=f,&x\in\Omega,\\
u=0,&x\in\partial\Omega.
\end{cases}
$$

要求写出弱形式，证明满足相应条件的经典解是弱解，再利用 Poincaré 不等式和 Riesz 表示定理证明弱解存在唯一。

### 第（1）问　弱形式从哪里来？

#### 先看一维情况

考虑

$$
\begin{cases}
-u''=f,&0<x<1,\\
u(0)=u(1)=0.
\end{cases}
$$

两边乘以一个函数 $v$，然后积分：

$$
-\int_0^1u''v\,dx=\int_0^1fv\,dx.
$$

分部积分得

$$
-[u'v]_0^1+\int_0^1u'v'\,dx=\int_0^1fv\,dx.
$$

若要求 $v(0)=v(1)=0$，就得到

$$
\boxed{\int_0^1u'v'\,dx=\int_0^1fv\,dx.}
$$

这一步完成了两个重要的变化。

原方程需要 $u$ 的二阶导数，现在只涉及 $u$ 的一阶导数。

与此同时，测试函数 $v$ 承担了一次微分。

**注意，边界项消失的原因是 $v$ 的边界值为零。**

因为边界项中出现的是

$$
u'(1)v(1)-u'(0)v(0),
$$

仅知道 $u(0)=u(1)=0$ 无法使它自动消失。

#### 推广到多维

由于

$$
\Delta u=\sum_{i=1}^n\frac{\partial^2u}{\partial x_i^2},
$$

对每个方向分别进行分部积分，便得到

$$
-\int_\Omega\Delta u\,v\,dx=\int_\Omega\nabla u\cdot\nabla v\,dx.
$$

这里先取紧支集光滑测试函数即可保证无边界项。

因此原方程的弱形式为：求 $u\in H_0^1(\Omega)$，使得

$$
\boxed{\int_\Omega\nabla u\cdot\nabla v\,dx
=\int_\Omega fv\,dx,\qquad\forall v\in H_0^1(\Omega).}
$$

#### 严格证明经典解是弱解

设 $u\in C^2(\Omega)\cap H_0^1(\Omega)$ 满足原方程。

任取 $\varphi\in C_c^\infty(\Omega)$。由分部积分，

$$
\begin{aligned}
\int_\Omega f\varphi\,dx
&=-\int_\Omega\Delta u\,\varphi\,dx\\
&=\int_\Omega\nabla u\cdot\nabla\varphi\,dx.
\end{aligned}
$$

到这里还没有完全证明。

因为我们目前只证明了等式对 $\varphi\in C_c^\infty(\Omega)$ 成立，而弱解的定义要求对所有 $v\in H_0^1(\Omega)$ 成立。

任取 $v\in H_0^1(\Omega)$，存在

$$
\varphi_j\in C_c^\infty(\Omega),\qquad
\varphi_j\to v\quad\text{于 }H^1.
$$

由 Cauchy–Schwarz 不等式，

$$
\begin{aligned}
\left|\int_\Omega f(\varphi_j-v)\,dx\right|
&\leq\|f\|_2\|\varphi_j-v\|_2\\
&\longrightarrow0.
\end{aligned}
$$

另一方面，

$$
\begin{aligned}
&\left|\int_\Omega\nabla u\cdot(\nabla\varphi_j-\nabla v)\,dx\right|\\
&\leq\|\nabla u\|_2\|\nabla\varphi_j-\nabla v\|_2\\
&\longrightarrow0.
\end{aligned}
$$

令 $j\to\infty$，得到

$$
\int_\Omega\nabla u\cdot\nabla v\,dx=\int_\Omega fv\,dx.
$$

所以 $u$ 是弱解。

**不要遗漏从光滑测试函数推广到 $H_0^1$ 的这一步。**

### 第（2）问　为什么利用 Riesz 表示定理就能证明有解？

现在观察弱形式

$$
\underbrace{\int_\Omega\nabla u\cdot\nabla v\,dx}_{\displaystyle a(u,v)}
=\underbrace{\int_\Omega fv\,dx}_{\displaystyle F(v)}.
$$

再回忆 Riesz 表示定理需要的形式

$$
(u,v)_V=F(v).
$$

两个式子已经十分接近。

我们自然希望定义 $V=H_0^1(\Omega)$，以及

$$
\boxed{(u,v)_V=\int_\Omega\nabla u\cdot\nabla v\,dx.}
$$

但是现在有三个必须解决的问题。

1. 这真的是一个内积吗？
2. $V$ 在这个新内积下完备吗？
3. $F$ 在这个新范数下连续吗？

下面逐一解决。

#### 第一步：验证内积

双线性和对称性显然成立。并且

$$
(v,v)_V=\int_\Omega|\nabla v|^2\,dx\geq0.
$$

若 $(v,v)_V=0$，则 $\|\nabla v\|_2=0$。

由 Poincaré 不等式，

$$
\|v\|_2\leq C_P\|\nabla v\|_2=0.
$$

故 $v=0$。因此它确实构成内积。

#### 第二步：证明新内积下的完备性

新内积诱导的范数为

$$
\|v\|_V=\|\nabla v\|_2.
$$

而标准 $H^1$ 范数是

$$
\|v\|_{H^1}=\sqrt{\|v\|_2^2+\|\nabla v\|_2^2}.
$$

显然有 $\|v\|_V\leq\|v\|_{H^1}$。

另一方面，由 Poincaré 不等式，

$$
\begin{aligned}
\|v\|_{H^1}^2
&=\|v\|_2^2+\|\nabla v\|_2^2\\
&\leq C_P^2\|\nabla v\|_2^2+\|\nabla v\|_2^2\\
&=(1+C_P^2)\|v\|_V^2.
\end{aligned}
$$

因此

$$
\boxed{\|v\|_V\leq\|v\|_{H^1}\leq\sqrt{1+C_P^2}\|v\|_V.}
$$

故两个范数等价。

又由于 $H_0^1(\Omega)$ 是 $H^1(\Omega)$ 的闭子空间，在标准 $H^1$ 范数下完备。

由等价范数保持完备性，知 $V$ 在新范数下完备。

从而 $(V,(\cdot,\cdot)_V)$ 是 Hilbert 空间。

#### 第三步：证明右端泛函有界

定义 $F(v)=\int_\Omega fv\,dx$。显然 $F$ 线性。

由 Cauchy–Schwarz 不等式以及 Poincaré 不等式，

$$
\begin{aligned}
|F(v)|
&\leq\|f\|_2\|v\|_2\\
&\leq C_P\|f\|_2\|\nabla v\|_2\\
&=C_P\|f\|_2\|v\|_V.
\end{aligned}
$$

所以 $F\in V^*$。

注意这里最后必须估计到新范数 $\|v\|_V$，因为我们即将在这个新 Hilbert 空间上使用表示定理。

#### 第四步：使用 Riesz 表示定理

由 Riesz 表示定理，存在唯一的 $u\in V$，使得

$$
(u,v)_V=F(v),\qquad\forall v\in V.
$$

即

$$
\int_\Omega\nabla u\cdot\nabla v\,dx
=\int_\Omega fv\,dx,\qquad\forall v\in H_0^1(\Omega).
$$

因此原问题存在唯一弱解。证毕。

### 第 9 题还有一个经常出现的变式

假设题目进一步要求证明解的估计

$$
\|\nabla u\|_2\leq C_P\|f\|_2.
$$

怎么办？

只需要回到弱形式，**取测试函数 $v=u$**。

得到

$$
\begin{aligned}
\|\nabla u\|_2^2
&=\int_\Omega fu\,dx\\
&\leq\|f\|_2\|u\|_2\\
&\leq C_P\|f\|_2\|\nabla u\|_2.
\end{aligned}
$$

若 $\|\nabla u\|_2\neq0$，两边约去即可。零的情况显然成立。

于是

$$
\boxed{\|\nabla u\|_2\leq C_P\|f\|_2.}
$$

这种取法也可以证明唯一性。

若 $u_1,u_2$ 是两个弱解，令 $w=u_1-u_2$，则

$$
\int_\Omega\nabla w\cdot\nabla v\,dx=0,\qquad\forall v\in H_0^1(\Omega).
$$

取 $v=w$，得到 $\|\nabla w\|_2^2=0$。

再由 Poincaré 不等式得 $w=0$。

以后遇到变分问题，证明唯一性、稳定性以及先验估计时，都应当优先考虑取解本身或两个解之差作为测试函数。

## 七、第二章第 10 题：非齐次边界条件

设 $\Omega$ 为有界光滑区域，$f\in L^2(\Omega)$，考虑

$$
\begin{cases}
-\Delta u=f,&x\in\Omega,\\
u=g,&x\in\partial\Omega.
\end{cases}
$$

已知边界函数 $g$ 有延拓 $u_0\in C^2(\overline\Omega)$，且 $f_0=-\Delta u_0$。

证明在 $u_0+H_0^1(\Omega)$ 中存在唯一弱解。

### 1. 为什么不能直接照搬上一道题？

上一题的解空间为 $H_0^1(\Omega)$，这是一个线性空间。

但是现在所有满足边界条件 $u=g$ 的函数构成的集合，一般不具有线性结构。

例如

$$
u_1|_{\partial\Omega}=u_2|_{\partial\Omega}=g,
$$

那么

$$
(u_1+u_2)|_{\partial\Omega}=2g.
$$

当 $g\neq0$ 时，和已经不属于原来的集合。

实际上解所在的集合是一个仿射空间

$$
u_0+H_0^1(\Omega).
$$

自然的处理方法就是将这个仿射空间平移回线性空间。

令

$$
\boxed{w=u-u_0.}
$$

则 $w|_{\partial\Omega}=g-g=0$。同时

$$
\begin{aligned}
-\Delta w
&=-\Delta(u-u_0)\\
&=-\Delta u+\Delta u_0\\
&=f-f_0.
\end{aligned}
$$

于是原来的问题转化成

$$
\begin{cases}
-\Delta w=f-f_0,&x\in\Omega,\\
w=0,&x\in\partial\Omega.
\end{cases}
$$

这已经是第 9 题。

### 2. 完整证明

因为 $u_0\in C^2(\overline\Omega)$ 且 $\Omega$ 有界，所以

$$
u_0\in H^1(\Omega),\qquad f_0=-\Delta u_0\in L^2(\Omega).
$$

由分部积分和稠密性，对任意 $v\in H_0^1(\Omega)$，有

$$
\int_\Omega\nabla u_0\cdot\nabla v\,dx=\int_\Omega f_0v\,dx.
$$

令 $w=u-u_0$。

则原问题等价于求 $w\in H_0^1(\Omega)$，使得

$$
\int_\Omega\nabla w\cdot\nabla v\,dx
=\int_\Omega(f-f_0)v\,dx,\qquad\forall v\in H_0^1(\Omega).
$$

由于 $f-f_0\in L^2(\Omega)$，由第 9 题，存在唯一的 $w\in H_0^1(\Omega)$ 满足上述等式。

令 $u=u_0+w$，则 $u\in u_0+H_0^1(\Omega)$，且满足

$$
\int_\Omega\nabla u\cdot\nabla v\,dx=\int_\Omega fv\,dx.
$$

故 $u$ 是所求弱解。唯一性由 $w$ 的唯一性立即得到。证毕。

### 3. 用一个具体例子理解

考虑

$$
\begin{cases}
-u''=2,&0<x<1,\\
u(0)=1,\quad u(1)=3.
\end{cases}
$$

可以选取 $u_0(x)=1+2x$。

它满足两个边界条件，且 $-u_0''=0$。

令 $w=u-u_0$，则

$$
\begin{cases}
-w''=2,\\
w(0)=w(1)=0.
\end{cases}
$$

解得 $w=x(1-x)$。于是

$$
u=1+2x+x(1-x)=1+3x-x^2.
$$

第 10 题所做的构造，与这个一维例子完全一致。

## 八、第二章第 16 题：为什么要与 $H^1$ 范数比较？

**题目**　设 $\Omega\subset\mathbb R^2$ 是具有光滑边界的有界区域，$\alpha$ 为有界可测实函数，且

$$
\alpha\geq\alpha_0>0.
$$

给定 $f\in L^2(\Omega)$，证明存在唯一的 $u\in H^1(\Omega)$，使得

$$
\boxed{\int_\Omega(\nabla u\cdot\nabla v+\alpha uv)\,dx\,dy
=\int_\Omega fv\,dx\,dy,\quad\forall v\in H^1(\Omega).}
$$

### 1. 先与第 9 题比较

| | 第 9 题 | 第 16 题 |
|---|---|---|
| 解空间 | $H_0^1(\Omega)$ | $H^1(\Omega)$ |
| 左端 | $\int\nabla u\cdot\nabla v$ | $\int(\nabla u\cdot\nabla v+\alpha uv)$ |
| 零边界条件 | 有 | 未要求 |
| 控制函数本身的方法 | Poincaré 不等式 | $\alpha\geq\alpha_0>0$ |
| 最终使用的定理 | Riesz 表示定理 | Riesz 表示定理 |

第 16 题恰好在取消零边界条件的同时，增加了一项 $\alpha uv$。

这非常有意义。

假设我们在整个 $H^1(\Omega)$ 上直接定义

$$
a(u,v)=\int_\Omega\nabla u\cdot\nabla v\,dx.
$$

取非零常数函数 $u\equiv1$，则 $a(u,u)=0$。

因此正定性不成立，它甚至不能成为内积。

但是加上 $\int_\Omega\alpha uv\,dx$ 之后，取 $u\equiv1$，有

$$
a(u,u)=\int_\Omega\alpha\,dx\geq\alpha_0|\Omega|>0.
$$

更加一般地，这一项能够控制整个 $L^2$ 范数。

### 2. 完整证明

令 $V=H^1(\Omega)$，定义

$$
a(u,v)=\int_\Omega(\nabla u\cdot\nabla v+\alpha uv)\,dx\,dy.
$$

#### 第一步：证明 $a$ 是内积

由于 $\alpha$ 有界，且 $u,v\in H^1(\Omega)$，由 Cauchy–Schwarz 不等式，

$$
\left|\int_\Omega\alpha uv\right|\leq\|\alpha\|_\infty\|u\|_2\|v\|_2,
$$

所以各项均有意义。

双线性、对称性显然成立。又

$$
\begin{aligned}
a(v,v)
&=\int_\Omega\left(|\nabla v|^2+\alpha|v|^2\right)\\
&\geq\|\nabla v\|_2^2+\alpha_0\|v\|_2^2.
\end{aligned}
$$

若 $a(v,v)=0$，则 $\|v\|_2=0$，所以 $v=0$。

因此 $a$ 是内积。

#### 第二步：证明范数等价

记 $\|v\|_a=\sqrt{a(v,v)}$。

现在希望证明存在 $c,C>0$，使得

$$
c\|v\|_{H^1}\leq\|v\|_a\leq C\|v\|_{H^1}.
$$

先看下界：

$$
\|v\|_a^2\geq\|\nabla v\|_2^2+\alpha_0\|v\|_2^2.
$$

为了将它估计为 $m(\|\nabla v\|_2^2+\|v\|_2^2)$ 的下界形式，要求 $m$ 同时满足

$$
m\leq1,\qquad m\leq\alpha_0.
$$

因此自然选择

$$
\boxed{m=\min\{1,\alpha_0\}.}
$$

于是 $\|v\|_a^2\geq m\|v\|_{H^1}^2$。

再看上界：

$$
\|v\|_a^2\leq\|\nabla v\|_2^2+\|\alpha\|_\infty\|v\|_2^2.
$$

同理取

$$
\boxed{M=\max\{1,\|\alpha\|_\infty\}.}
$$

得到 $\|v\|_a^2\leq M\|v\|_{H^1}^2$。

综上，

$$
\boxed{\sqrt m\|v\|_{H^1}\leq\|v\|_a\leq\sqrt M\|v\|_{H^1}.}
$$

由 $H^1(\Omega)$ 在标准范数下完备以及两个范数等价，知 $(V,a)$ 是 Hilbert 空间。

#### 第三步：证明右端泛函有界

令 $F(v)=\int_\Omega fv\,dx\,dy$。则

$$
\begin{aligned}
|F(v)|
&\leq\|f\|_2\|v\|_2\\
&\leq\|f\|_2\|v\|_{H^1}\\
&\leq\frac1{\sqrt m}\|f\|_2\|v\|_a.
\end{aligned}
$$

因此 $F\in(V,\|\cdot\|_a)^*$。

#### 第四步：Riesz 表示定理

由 Riesz 表示定理，存在唯一的 $u\in V$，使得

$$
a(u,v)=F(v),\qquad\forall v\in V.
$$

即

$$
\int_\Omega(\nabla u\cdot\nabla v+\alpha uv)
=\int_\Omega fv,\qquad\forall v\in H^1(\Omega).
$$

结论成立。

### 3. 为什么要证明范数等价？

这里非常容易产生一个误解。

我们已经知道 $H^1(\Omega)$ 是 Hilbert 空间，那么定义一个新内积之后，为什么还要重新证明它是 Hilbert 空间？

因为我们已知的完备性是关于 $\|v\|_{H^1}$ 而言的。

而现在使用的内积诱导的是 $\|v\|_a$。

**完备性与所选范数有关。**

即使底层线性空间完全相同，换一个范数之后，完备性仍然可能丢失。

例如，在 $C[0,1]$ 上，$\|f\|_\infty$ 使其成为 Banach 空间。

但是换成

$$
\|f\|_2=\left(\int_0^1|f(t)|^2\,dt\right)^{1/2},
$$

它就不再完备。

而 Riesz 表示定理要求使用的内积空间是完备的。

所以我们必须证明新内积诱导的范数下空间仍然完备。

最方便的办法，就是利用已经知道完备的标准范数，证明两个范数等价。

实际上可以把这一步完整展开。

设 $\{v_n\}$ 是 $\|\cdot\|_a$ 下的 Cauchy 列。

由

$$
\|v_n-v_k\|_{H^1}\leq\frac1{\sqrt m}\|v_n-v_k\|_a
$$

知它在标准 $H^1$ 范数下也是 Cauchy 列。

由 $H^1$ 完备，存在 $v\in H^1$，使得

$$
\|v_n-v\|_{H^1}\longrightarrow0.
$$

再利用另一个方向，

$$
\|v_n-v\|_a\leq\sqrt M\|v_n-v\|_{H^1}\longrightarrow0.
$$

因此新范数下也完备。

注意两个方向分别发挥了不同的作用：

- 下界负责将新范数下的 Cauchy 列转移到已知完备的空间；
- 上界负责将得到的收敛性转移回来。

这恰好与[范数等价专题](02-equivalent-norms.md)衔接起来了。那里我们利用两个空间都完备和单向估计来证明范数等价，这里我们利用范数等价来证明另一个范数下的完备性。

## 九、进一步理解：为什么称为变分问题？

前面我们通过 Riesz 表示定理得到了弱解。

实际上这些问题还有一个非常漂亮的解释，与优化理论也有联系。

考虑一般的实 Hilbert 空间上的问题

$$
a(u,v)=F(v),\qquad\forall v\in V,
$$

其中 $a$ 是一个使 $V$ 完备的内积，$F$ 是有界线性泛函。

定义泛函

$$
\boxed{J(v)=\frac12a(v,v)-F(v).}
$$

假设 $u$ 是上述方程的解。

对于任意 $w\in V$，

$$
\begin{aligned}
J(u+w)
&=\frac12a(u+w,u+w)-F(u+w)\\
&=\frac12a(u,u)+a(u,w)+\frac12a(w,w)-F(u)-F(w)\\
&=J(u)+\underbrace{a(u,w)-F(w)}_{=0}+\frac12a(w,w)\\
&=J(u)+\frac12a(w,w).
\end{aligned}
$$

因此

$$
\boxed{J(u+w)-J(u)=\frac12\|w\|_a^2\geq0.}
$$

并且等号成立当且仅当 $w=0$。

所以 $u$ 是该泛函的唯一极小点。

反过来，若 $u$ 是极小点，则对任意 $v\in V$，函数

$$
\varphi(t)=J(u+tv)
$$

在 $t=0$ 处取得极小值。故

$$
\varphi'(0)=a(u,v)-F(v)=0.
$$

于是重新得到 $a(u,v)=F(v)$。

因此第 9 题等价于求解

$$
\boxed{\min_{u\in H_0^1(\Omega)}
\left\{\frac12\int_\Omega|\nabla u|^2\,dx-\int_\Omega fu\,dx\right\}.}
$$

第 16 题等价于求解

$$
\boxed{\min_{u\in H^1(\Omega)}
\left\{\frac12\int_\Omega(|\nabla u|^2+\alpha u^2)\,dx-\int_\Omega fu\,dx\right\}.}
$$

偏微分方程、泛函分析与最优化理论在这里自然地联系了起来。

```mermaid
flowchart TD
    A["偏微分方程与边界条件"] -->|分部积分| B["弱形式"]
    B --> C["寻找满足 a(u,v)=F(v) 的 u"]
    C --> D["构造 Hilbert 空间"]
    D --> E["Riesz 表示定理"]
    E --> F["存在唯一弱解"]
    C <-->|一阶变分| G["能量泛函极小化"]
    G --> F
```

## 十、三道变分问题的证明结构

### 第 9 题

$$
V=H_0^1(\Omega),\qquad a(u,v)=\int_\Omega\nabla u\cdot\nabla v.
$$

利用 Poincaré 不等式证明

$$
\|\nabla v\|_2\leq\|v\|_{H^1}\leq\sqrt{1+C_P^2}\|\nabla v\|_2.
$$

得到完备性，再证明

$$
|F(v)|\leq C_P\|f\|_2\|v\|_V.
$$

最后使用 Riesz 表示定理。

### 第 10 题

令 $w=u-u_0$，将原问题转化为

$$
-\Delta w=f-f_0,\qquad w|_{\partial\Omega}=0.
$$

直接使用第 9 题。

### 第 16 题

$$
V=H^1(\Omega),\qquad a(u,v)=\int_\Omega(\nabla u\cdot\nabla v+\alpha uv).
$$

利用

$$
m=\min\{1,\alpha_0\},\qquad M=\max\{1,\|\alpha\|_\infty\},
$$

证明

$$
m\|v\|_{H^1}^2\leq a(v,v)\leq M\|v\|_{H^1}^2.
$$

得到完备性，再证明

$$
|F(v)|\leq m^{-1/2}\|f\|_2\|v\|_a.
$$

最后使用 Riesz 表示定理。

这五道题中，最值得记住的是下面三个判断。

- **看到两个变量的形式需要构造算子，就固定其中一个变量，利用 Riesz 表示定理构造表示向量。**
- **看到积分等式要求证明解存在唯一，就考虑将左端构造成内积，右端构造成有界线性泛函。**
- **看到新内积，就主动检查正定性与完备性。优先寻找一个已知完备的等价范数。**
