# 专题五　对偶空间与共轭算子

对应第二章第 25～27 题。

上一专题讲 Hahn–Banach 定理时，第 20 题给出了一个很漂亮的公式

$$
\|x\|=\max_{\|f\|\leqslant1}|f(x)|.
$$

我们当时固定一个非零向量 $x$，先在它张成的一维子空间上定义 $f_0(\lambda x)=\lambda\|x\|$，再保范延拓，就找到了一个满足 $f(x)=\|x\|$ 的单位泛函。

现在把这个问题反过来。

假设有人给了我们一个 $L^p[0,1]$ 上的连续线性泛函 $F$，只告诉我们它是线性的，而且

$$
|F(f)|\leqslant C\|f\|_p.
$$

凭这两个条件，能不能知道它对**每一个函数**究竟是怎样作用的？

在 $p=2$ 时，我们已经知道答案。由 Hilbert 空间的 Riesz 表示定理，存在唯一的 $g\in L^2[0,1]$，使得在实数情形下

$$
F(f)=(f,g)=\int_0^1 f(x)g(x)\,dx.
$$

现在把 $p=2$ 换成 $p=3$。积分 $\int fg$ 仍然可以写，可是与 $L^3$ 配对的函数究竟应当属于哪个空间？

由 Hölder 不等式，

$$
\left|\int_0^1 fg\right|\leqslant \|f\|_3\|g\|_{3/2}.
$$

这就提示我们，原来 Riesz 表示定理中两个位置都出现 $L^2$，还有一个很特殊的原因。**$2$ 恰好是自己的共轭指数。**

---

## 一、第二章第 25 题　如何找出 $L^p$ 上的全部连续线性泛函

设 $1\leqslant p<\infty$，$1/p+1/q=1$。在实函数空间 $L^p[0,1]$ 上，令

$$
F_g(f)=\int_0^1 fg\,dm,\qquad g\in L^q[0,1],
$$

其中 $m$ 是 Lebesgue 测度。证明 $g\mapsto F_g$ 是 $L^q[0,1]$ 到 $(L^p[0,1])^*$ 上的等距同构。允许使用 Radon–Nikodym 定理。

这道题有两个方向，难度相差很大。

- 给定 $g$，证明它确实定义了一个连续线性泛函，并且 $\|F_g\|=\|g\|_q$。
- 给定任意连续线性泛函 $F$，从它的取值中把 $g$ 找出来。

即便第一个方向全部证完，也只说明我们在对偶空间里找到了一个与 $L^q$ 等距同构的子空间。上一专题第 23 题的广义极限已经告诉我们，一个看起来很自然的配对，完全可能遗漏一些连续线性泛函。

### 1. 为什么要取 $f=\operatorname{sgn}(g)|g|^{q-1}$

由 Hölder 不等式，

$$
|F_g(f)|\leqslant\|f\|_p\|g\|_q.
$$

所以 $F_g$ 是连续线性泛函，且 $\|F_g\|\leqslant\|g\|_q$。积分关于 $g$ 也是线性的。以下只考虑 $g\ne0$。

先设 $1<p<\infty$。要得到反向不等式，我们可以自由选择一个非零的 $f$，使

$$
\frac{|\int fg\,dm|}{\|f\|_p}
$$

尽可能大。

假如 $g$ 有正有负，直接积分会发生抵消。于是先让 $f$ 与 $g$ 同号。接下来，既然最后要出现 $\int |g|^q\,dm$，最直接的办法就是要求

$$
fg=|g|^q.
$$

在 $g\ne0$ 的地方把两边除以 $g$，就得到

$$
f=\operatorname{sgn}(g)|g|^{q-1}.
$$

约定 $\operatorname{sgn}(0)=0$。这个选择使分子恰好合适，分母会不会出问题？

由于 $1/p+1/q=1$，有 $(q-1)p=q$，所以

$$
\|f\|_p^p=\int |g|^{(q-1)p}\,dm=\int |g|^q\,dm.
$$

同一个积分同时出现在了分子和分母里。记它为 $A$，则

$$
\|F_g\|\geqslant\frac{A}{A^{1/p}}
=A^{1/q}=\|g\|_q.
$$

例如 $p=3$ 时，$q=3/2$，我们取的是 $f=\operatorname{sgn}(g)\sqrt{|g|}$。这时 $fg$ 和 $|f|^3$ 都等于 $|g|^{3/2}$。到了 $p=2$，这个构造恰好退化为熟悉的 $f=g$。

### 2. 当 $p=1$ 时，为什么突然开始取集合

此时 $q=\infty$。先看一个具体的泛函

$$
F(f)=\int_0^1 xf(x)\,dx,\qquad f\in L^1[0,1].
$$

显然 $\|F\|\leqslant1$。要让积分尽可能接近 $1$，就得把 $f$ 的质量尽可能集中到 $x=1$ 附近。取

$$
f_n=n\mathbf1_{(1-1/n,1]},
$$

则 $\|f_n\|_1=1$，并且

$$
F(f_n)=n\int_{1-1/n}^1 x\,dx=1-\frac1{2n}\longrightarrow1.
$$

所以 $\|F\|=1$。然而对任意 $\|f\|_1=1$，都有

$$
|F(f)|\leqslant\int_0^1 x|f(x)|\,dx
<\int_0^1|f(x)|\,dx=1.
$$

严格不等式来自 $(1-x)|f(x)|$ 在一个正测度集上严格为正。

这与上一专题第 20 题矛盾吗？把两个命题的量词写出来就清楚了。

- 第 20 题固定非零向量 $x$，允许我们挑选单位泛函 $F$，使 $F(x)=\|x\|$。
- 这里固定泛函 $F$，要求找到单位向量 $f$，使 $|F(f)|=\|F\|$。这个要求可能做不到。

回到一般的 $g$。记 $M=\|g\|_\infty>0$。上例中靠近右端点的区间，现在应当换成 $|g|$ 接近本性上确界的地方。对 $0<\varepsilon<M$，令

$$
E_\varepsilon=\{|g|>M-\varepsilon\}.
$$

必有 $m(E_\varepsilon)>0$，否则 $M-\varepsilon$ 就已经是 $|g|$ 的一个几乎处处上界。取

$$
f_\varepsilon=\frac{\operatorname{sgn}(g)\mathbf1_{E_\varepsilon}}{m(E_\varepsilon)}.
$$

分母使 $\|f_\varepsilon\|_1=1$，符号使被积函数非负，因而

$$
\|F_g\|\geqslant F_g(f_\varepsilon)
=\frac1{m(E_\varepsilon)}\int_{E_\varepsilon}|g|\,dm
\geqslant M-\varepsilon.
$$

令 $\varepsilon\downarrow0$。至此两种情形都得到

$$
\boxed{\|F_g\|=\|g\|_q.}
$$

这也证明了单射性。若 $F_g=F_h$，则 $\|g-h\|_q=\|F_g-F_h\|=0$，也就是 $g=h$ 几乎处处成立。

---

## 二、第 25 题的核心　从一个抽象泛函反推出一个函数

现在任取 $F\in(L^p[0,1])^*$，记 $C=\|F\|$。先把前面已经有的 $g$ 忘掉。

### 1. 怎样想到定义 $\nu(E)=F(\mathbf1_E)$

在有限维空间中，如果想知道一个线性泛函的表达式，我们就去看它在基向量上的取值。因为

$$
F\left(\sum_{j=1}^n a_je_j\right)=\sum_{j=1}^n a_jF(e_j).
$$

在 $L^p$ 中，简单函数恰好也有类似的表达式

$$
F\left(\sum_{j=1}^n a_j\mathbf1_{E_j}\right)
=\sum_{j=1}^n a_jF(\mathbf1_{E_j}).
$$

示性函数之间有许多线性关系，但它们张成的简单函数空间在 $L^p$ 中稠密。因此，知道 $F$ 在所有示性函数上的取值，就已经唯一决定了 $F$。

再从目标倒推。假如真的有 $F(f)=\int fg\,dm$，那么必然有

$$
F(\mathbf1_E)=\int_E g\,dm.
$$

右边恰好是测度论中由密度函数产生符号测度的公式。于是定义

$$
\boxed{\nu(E)=F(\mathbf1_E).}
$$

现在只要证明 $\nu$ 是对 $m$ 绝对连续的有限变差符号测度，就能用 Radon–Nikodym 定理把密度找回来。

### 2. 线性只能直接给出有限可加性，可数可加性从哪里来

设 $E_j$ 两两不交，$E=\bigcup_{j\geqslant1}E_j$。由线性，

$$
F\left(\sum_{j=1}^N\mathbf1_{E_j}\right)
=\sum_{j=1}^N\nu(E_j).
$$

要让 $N\to\infty$，必须知道左边的自变量按什么方式收敛。$F$ 在 $L^p$ 范数下连续，因而应该计算

$$
\left\|\mathbf1_E-\sum_{j=1}^N\mathbf1_{E_j}\right\|_p^p
=m\left(\bigcup_{j>N}E_j\right)
=\sum_{j>N}m(E_j)\longrightarrow0.
$$

最后一步用到了 $\sum_jm(E_j)=m(E)\leqslant1$。于是

$$
\nu(E)=\lim_{N\to\infty}\sum_{j=1}^N\nu(E_j).
$$

这就是可数可加性。另一方面，

$$
|\nu(E)|\leqslant C\|\mathbf1_E\|_p=Cm(E)^{1/p},
$$

所以 $\nu\ll m$。

这里还可以看清原题为什么排除了 $p=\infty$。取 $E_j=(2^{-j},2^{-j+1}]$，尾集的测度趋于零，但每一个尾集的示性函数的 $L^\infty$ 范数始终是 $1$。因此上面的连续性论证在这里失效。

### 3. 为什么还要特意构造一个带符号的简单函数

对 $[0,1]$ 的任意有限可测分割 $E_1,\ldots,E_N$，想要控制的是

$$
\sum_{j=1}^N|\nu(E_j)|.
$$

逐项使用刚才的估计，只能得到 $C\sum_jm(E_j)^{1/p}$。当分割成 $N$ 个等长区间时，这个上界是 $CN^{1-1/p}$，对 $p>1$ 会随 $N$ 增长。

我们的优势在于所有 $\nu(E_j)$ 都来自**同一个泛函**。用 $|a|=\operatorname{sgn}(a)a$，先把绝对值处理掉，再把各项合起来，

$$
\begin{aligned}
\sum_{j=1}^N|\nu(E_j)|
&=\sum_{j=1}^N\operatorname{sgn}(\nu(E_j))F(\mathbf1_{E_j})\\
&=F\left(\sum_{j=1}^N\operatorname{sgn}(\nu(E_j))\mathbf1_{E_j}\right).
\end{aligned}
$$

记括号内的简单函数为 $s$。各块互不相交，所以每一点至多有一项非零，$|s|\leqslant1$。于是

$$
\sum_{j=1}^N|\nu(E_j)|=F(s)\leqslant C\|s\|_p\leqslant C.
$$

对所有分割取上确界，得到 $|\nu|([0,1])\leqslant C$。

### 4. Radon–Nikodym 定理究竟替我们做到了哪一步

由 Radon–Nikodym 定理，存在 $g\in L^1[0,1]$，使得

$$
\nu(E)=\int_E g\,dm.
$$

由线性，$F(s)=\int sg\,dm$ 对所有简单函数成立。

到这里很容易接着写“由简单函数在 $L^p$ 中稠密，等式对所有 $f\in L^p$ 成立”。

**这一步写早了。** 左边的 $F$ 已知连续，右边目前只知道 $g\in L^1$。当 $p>1$ 时，连 $fg$ 是否可积都还不知道。例如在 $(0,1]$ 上取

$$
p=2,\qquad f(x)=x^{-1/3},\qquad g(x)=x^{-2/3}.
$$

则 $f\in L^2$，$g\in L^1$，而 $fg=x^{-1}\notin L^1$。

原答案在这里插入了一个非常重要的中间步骤，先把等式推广到**所有有界可测函数**。

任取有界可测函数 $h$，取简单函数 $s_j$ 一致逼近 $h$。由于 $m([0,1])=1$，

$$
\|s_j-h\|_p\leqslant\|s_j-h\|_\infty\longrightarrow0,
$$

所以 $F(s_j)\to F(h)$。而在积分这一边，已有的 $g\in L^1$ 恰好够用，

$$
\left|\int(s_j-h)g\,dm\right|
\leqslant\|s_j-h\|_\infty\|g\|_1\longrightarrow0.
$$

于是得到原答案第 19 页的式（3）

$$
\boxed{F(h)=\int hg\,dm,\qquad
\left|\int hg\,dm\right|\leqslant C\|h\|_p.}\tag{3}
$$

目前它对每个有界可测函数 $h$ 成立。这已经足以证明 $g\in L^q$。

### 5. 怎样从泛函的有界性中推出 $g\in L^q$

先设 $1<p<\infty$。我们希望式（3）的左边出现 $\int|g|^q$。前面计算范数时已经做过一次，取 $\operatorname{sgn}(g)|g|^{q-1}$ 即可。

可是这一次，我们恰恰还不知道

$$
\int\left|\operatorname{sgn}(g)|g|^{q-1}\right|^p\,dm
=\int|g|^q\,dm
$$

是否有限。直接代入就把待证结论当成了已知条件。

既然式（3）允许我们代入任意有界可测函数，那就先把 $|g|$ 太大的部分去掉。令

$$
h_N=\operatorname{sgn}(g)|g|^{q-1}\mathbf1_{\{|g|\leqslant N\}},
\qquad A_N=\int_{\{|g|\leqslant N\}}|g|^q\,dm.
$$

此时 $|h_N|\leqslant N^{q-1}$。和前面的计算完全一样，

$$
\int h_Ng\,dm=A_N,\qquad \|h_N\|_p^p=A_N.
$$

代入式（3）便得到

$$
A_N\leqslant C A_N^{1/p}.
$$

若 $A_N>0$，两边除以 $A_N^{1/p}$，得 $A_N^{1/q}\leqslant C$。若 $A_N=0$，该结论也成立。关键在于右边的 $C$ 与 $N$ 无关。由单调收敛定理，

$$
\int |g|^q\,dm=\lim_{N\to\infty}A_N\leqslant C^q.
$$

所以 $g\in L^q$。

再设 $p=1$。现在要证明 $|g|\leqslant C$ 几乎处处成立。如果有一块地方 $|g|$ 比 $C$ 大，就让测试函数只在这块地方取值。令

$$
E_\varepsilon=\{|g|>C+\varepsilon\},\qquad
h=\operatorname{sgn}(g)\mathbf1_{E_\varepsilon}.
$$

由式（3），

$$
(C+\varepsilon)m(E_\varepsilon)
\leqslant\int_{E_\varepsilon}|g|\,dm
\leqslant Cm(E_\varepsilon).
$$

故 $m(E_\varepsilon)=0$。再利用

$$
\{|g|>C\}=\bigcup_{j=1}^\infty\{|g|>C+1/j\},
$$

得到 $\|g\|_\infty\leqslant C$。

### 6. 现在才可以使用稠密性

此时 $g\in L^q$，由 Hölder 不等式，$F_g$ 在整个 $L^p$ 上连续。对任意 $f\in L^p$，令 $f_N=f\mathbf1_{\{|f|\leqslant N\}}$，则

$$
\|f-f_N\|_p^p=\int_{\{|f|>N\}}|f|^p\,dm\longrightarrow0.
$$

由于 $f_N$ 有界，式（3）给出 $F(f_N)=F_g(f_N)$。左右两边分别取极限，

$$
F(f)=\lim_N F(f_N)=\lim_N F_g(f_N)=F_g(f).
$$

满射性得证。结合前面的等距性，

$$
\boxed{(L^p[0,1])^*\cong L^q[0,1],\qquad 1\leqslant p<\infty.}
$$

回头看，$\operatorname{sgn}(g)|g|^{q-1}$ 在这道题里出现了两次。第一次已知 $g\in L^q$，用它证明范数恰好相等。第二次要证明 $g\in L^q$，必须先截断，再由与截断高度无关的估计去掉截断。两个地方的计算相同，逻辑顺序却很不一样。

---

## 三、第二章第 26 题　为什么算子取一次共轭，方向就反了

设 $T:X\to Y$ 是有界线性算子。给定 $x\in X$，我们可以得到 $Tx\in Y$。现在再给定一个 $f\in Y^*$，就可以得到一个数

$$
f(Tx).
$$

这个式子有两种读法。

固定 $x$，它就是泛函 $f$ 在向量 $Tx$ 上的取值。

固定 $f$，让 $x$ 变化，$x\mapsto f(Tx)$ 就是定义在 $X$ 上的线性泛函。

于是每给一个 $Y$ 上的泛函，就得到一个 $X$ 上的泛函。把这个对应记为

$$
\boxed{T^*:Y^*\longrightarrow X^*,\qquad T^*f=f\circ T.}
$$

这就解释了为什么方向会反过来。$T$ 把输入送到输出空间，而一个用来测量输出的泛函，可以通过 $T$ 变成一个直接测量输入的泛函。

### 1. 第 26 题（1）　复数域上一定要作共轭转置吗

设 $A=(a_{ij})$ 是 $n\times m$ 矩阵。题目指定的配对是

$$
\langle y,z\rangle=\sum_{i=1}^n y_i z_i,\qquad \mathbb K=\mathbb R\ \text{或}\ \mathbb C.
$$

要找 $A^*y$，就把 $\langle y,Ax\rangle$ 写成关于 $x_1,\ldots,x_m$ 的线性组合，看看各个系数是什么。

$$
\begin{aligned}
\langle y,Ax\rangle
&=\sum_{i=1}^n y_i\sum_{j=1}^m a_{ij}x_j\\
&=\sum_{j=1}^m\left(\sum_{i=1}^n a_{ij}y_i\right)x_j.
\end{aligned}
$$

与 $\langle A^*y,x\rangle=\sum_j(A^*y)_jx_j$ 比较，由 $x$ 的任意性，

$$
(A^*y)_j=\sum_{i=1}^n a_{ij}y_i,\qquad
\boxed{A^*=A^{\mathsf T}.}
$$

取最简单的复矩阵 $A=(i)$ 就能检验。题设配对下 $y(ix)=(iy)x$，所以 $A^*y=iy$。若误写成 $-iy$，连一维的等式都不成立。

而若在复 Hilbert 空间中采用 $(x,y)=\sum_jx_j\overline{y_j}$，要求 $(Ax,y)=(x,A^\dagger y)$，就得到 $A^\dagger=\overline A^{\mathsf T}$。**先看配对公式，再决定是否取共轭。**

### 2. 第 26 题（2）　为什么 $\|T^*\|=\|T\|$

先证明 $T^*$ 确实是有界线性算子。对任意 $f\in Y^*$，$T^*f$ 是两个线性映射的复合，并且

$$
|(T^*f)(x)|=|f(Tx)|
\leqslant\|f\|\|Tx\|\leqslant\|f\|\|T\|\|x\|.
$$

因此 $T^*f\in X^*$，且 $\|T^*f\|\leqslant\|T\|\|f\|$。再由

$$
T^*(\alpha f+\beta g)=(\alpha f+\beta g)\circ T
=\alpha T^*f+\beta T^*g
$$

得到 $T^*$ 线性且 $\|T^*\|\leqslant\|T\|$。

反过来，我们想证明

$$
\|Tx\|\leqslant\|T^*\|\|x\|.
$$

右边出现了 $T^*$，所以希望左边出现一个 $f(Tx)$。怎样才能让这个数恰好等于 $\|Tx\|$？

这正是上一专题第 20 题。固定 $x$，若 $Tx\ne0$，在 **$Y$ 空间中对向量 $Tx$** 应用 Hahn–Banach 定理的推论，得到 $f_x\in Y^*$，使

$$
\|f_x\|=1,\qquad f_x(Tx)=\|Tx\|.
$$

于是

$$
\begin{aligned}
\|Tx\|&=|(T^*f_x)(x)|\\
&\leqslant\|T^*f_x\|\|x\|\\
&\leqslant\|T^*\|\|x\|.
\end{aligned}
$$

若 $Tx=0$，上式显然成立。对 $\|x\|\leqslant1$ 取上确界，得到反向不等式。故

$$
\boxed{\|T^*\|=\|T\|.}
$$

注意 $f_x$ 可以依赖于 $x$。我们既没有假设存在一个单位向量使 $\|Tx\|=\|T\|$，也没有要求找到一个同时适合所有 $x$ 的泛函。整个证明不需要 $X,Y$ 完备。

如果用上一专题的范数公式重新看一遍，等式还有一个更直观的解释，

$$
\begin{aligned}
\|T\|
&=\sup_{\|x\|\leqslant1}\sup_{\|f\|\leqslant1}|f(Tx)|\\
&=\sup_{\|f\|\leqslant1}\sup_{\|x\|\leqslant1}|(T^*f)(x)|\\
&=\|T^*\|.
\end{aligned}
$$

两边都在同一个集合 $B_X\times B_{Y^*}$ 上对同一个数取上确界。Hahn–Banach 定理保证了第一行中对 $f$ 取上确界时，恰好能恢复 $\|Tx\|$。

---

## 四、从第 20 题的范数公式到第二共轭空间

再看一次

$$
\|x\|=\max_{\|g\|\leqslant1}|g(x)|.
$$

如果把右边与泛函范数的定义并排写出来，

$$
\|G\|=\sup_{\substack{g\in X^*\\\|g\|\leqslant1}}|G(g)|,
\qquad G\in X^{**},
$$

就会发现，只要令 $G(g)=g(x)$，这两个式子几乎一模一样。

原来，**固定一个向量 $x$，让泛函 $g$ 变化，向量 $x$ 自己就可以定义一个作用在泛函上的泛函。**

于是定义自然映射

$$
J_X:X\longrightarrow X^{**},\qquad (J_Xx)(g)=g(x).
$$

先检查两个层次的线性。固定 $x$ 时，$(\alpha g+\beta h)(x)=\alpha g(x)+\beta h(x)$，且 $|g(x)|\leqslant\|x\|\|g\|$，所以 $J_Xx\in X^{**}$。再固定 $g$，由 $g(\alpha x+\beta y)=\alpha g(x)+\beta g(y)$，得到 $J_X$ 关于 $x$ 线性。

第 20 题恰好给出

$$
\boxed{\|J_Xx\|=\sup_{\|g\|\leqslant1}|g(x)|=\|x\|.}
$$

所以 $J_X$ 是等距嵌入。至于 $X^{**}$ 中的每一个元素能否都写成 $J_Xx$，这是另一个问题。$J_X$ 满射时，称 $X$ 为自反空间。

### 1. 一个能把 $J_X$ 看得很清楚的例子

利用上一专题提到的标准对偶关系，

$$
X=c_0,\qquad X^*=\ell^1,\qquad X^{**}=\ell^\infty.
$$

取 $x\in c_0$，对 $a\in\ell^1$，有

$$
(J_Xx)(a)=\sum_{k=1}^\infty a_kx_k.
$$

在 $\ell^\infty$ 中，代表这个泛函的数列就是 $x$ 本身。因此 $J_X$ 在这里就是把一个趋于零的数列原样放进有界数列空间。

常数列 $\mathbf1$ 定义了 $\ell^1$ 上的连续线性泛函 $a\mapsto\sum_k a_k$。如果它等于某个 $J_Xx$，逐一代入 $a=e_k$ 就得到 $x_k=1$ 对所有 $k$ 成立，这与 $x\in c_0$ 矛盾。于是等距嵌入确实可能不满。

### 2. 怎样证明 $T^{**}J_X=J_YT$

先写清楚三个算子的方向，

$$
T:X\to Y,\qquad T^*:Y^*\to X^*,\qquad T^{**}:X^{**}\to Y^{**}.
$$

从 $x\in X$ 出发，可以先把它看成 $X^{**}$ 的元素，再作用 $T^{**}$。也可以先得到 $Tx\in Y$，再把它看成 $Y^{**}$ 的元素。

两条路的终点都是 $Y^{**}$，所以要比较的是两个**作用在 $Y^*$ 上的泛函**。只代入 $x$ 还不够，还要再代入任意 $f\in Y^*$。

$$
\begin{aligned}
\bigl(T^{**}(J_Xx)\bigr)(f)
&=(J_Xx)(T^*f)\\
&=(T^*f)(x)\\
&=f(Tx)\\
&=(J_Y(Tx))(f).
\end{aligned}
$$

第一行就是把 $T^{**}$ 看成 $(T^*)^*$，用了一次共轭算子的定义。由 $f$ 的任意性，两边在 $Y^{**}$ 中相等。再由 $x$ 的任意性，

$$
\boxed{T^{**}J_X=J_YT.}
$$

这个等式说明，把 $X,Y$ 分别看成第二共轭空间中的子空间以后，$T^{**}$ 在原空间那一部分的作用恰好就是 $T$。

最后对 $T^*$ 再用一次刚证明的范数等式，

$$
\boxed{\|T^{**}\|=\|T^*\|=\|T\|.}
$$

这里不需要自反性。上面的恒等式只描述了 $T^{**}$ 在 $J_X(X)$ 上的行为，单凭它不能直接控制 $T^{**}$ 在整个单位球上的上确界。

---

## 五、第二章第 27 题　积分算子的共轭为什么要交换核的两个变量

设 $(\Omega,\mathcal B,\mu)$ 是 $\sigma$-有限测度空间，$K\in L^2(\Omega\times\Omega;\mathbb R)$。在实空间 $L^2(\Omega)$ 上定义

$$
(Tu)(x)=\int_\Omega K(x,y)u(y)\,d\mu(y).
$$

证明 $T$ 是有界线性算子，给出 $\|T\|$ 的上界，并求 $T^*$。

先把第 26 题中的矩阵乘法写在旁边，

$$
(Au)_i=\sum_j a_{ij}u_j,\qquad
(Tu)(x)=\int_\Omega K(x,y)u(y)\,d\mu(y).
$$

矩阵中的行指标 $i$ 对应 $x$，列指标 $j$ 对应 $y$。矩阵乘法对列指标求和，积分算子对 $y$ 积分。既然转置会交换行列，我们自然猜测共轭算子的核应当是 $K(y,x)$。

有限求和可以直接交换次序，积分却需要先检查条件。这就是这道题比矩阵计算多出来的内容。

### 1. 为什么 $Tu$ 有定义，而且仍属于 $L^2$

已知的是 $K$ 在乘积空间上平方可积，而定义 $Tu$ 时要固定 $x$，只对 $y$ 积分。先用 Tonelli 定理把这两个条件联系起来，

$$
\int_\Omega\left(\int_\Omega |K(x,y)|^2\,d\mu(y)\right)d\mu(x)
=\|K\|_{L^2(\Omega\times\Omega)}^2<\infty.
$$

所以对几乎处处的 $x$，$K(x,\cdot)\in L^2(\Omega)$。固定这样的 $x$，对变量 $y$ 使用 Cauchy–Schwarz 不等式，

$$
\int_\Omega |K(x,y)u(y)|\,d\mu(y)
\leqslant
\left(\int_\Omega|K(x,y)|^2\,d\mu(y)\right)^{1/2}\|u\|_2.
$$

这说明 $Tu$ 几乎处处有定义。对被积函数的正、负部分分别使用 Tonelli 定理，得到 $Tu$ 可测。将上式平方，再对 $x$ 积分，

$$
\begin{aligned}
\|Tu\|_2^2
&\leqslant\int_\Omega\left(\int_\Omega|K(x,y)|^2\,d\mu(y)\right)
\|u\|_2^2\,d\mu(x)\\
&=\|K\|_{L^2(\Omega\times\Omega)}^2\|u\|_2^2.
\end{aligned}
$$

由积分的线性及上述估计，$T$ 是良定义的有界线性算子，且

$$
\boxed{\|T\|\leqslant\|K\|_{L^2(\Omega\times\Omega)}.}
$$

这里一般不能写成等号。取 $\Omega=\{1,2\}$ 配备计数测度，核取二阶单位矩阵。此时 $T$ 是恒等算子，$\|T\|=1$，而核的 $L^2$ 范数是 $\sqrt2$。

### 2. 为什么求 $T^*$ 时突然多出一个函数 $v$

第 25 题中 $p=q=2$ 的情形已经提示我们用函数表示泛函。这里由 Hilbert 空间的 Riesz 表示定理，每一个实 $L^2(\Omega)$ 上的连续线性泛函都可唯一写成

$$
F_v(u)=(u,v)=\int_\Omega uv\,d\mu.
$$

第 26 题告诉我们

$$
(T^*F_v)(u)=F_v(Tu)=(Tu,v).
$$

现在要找一个函数 $w$，使得对所有 $u$ 都有 $(Tu,v)=(u,w)$。这个 $w$ 就是泛函 $T^*F_v$ 的表示向量。用 Riesz 表示把空间与其对偶认同后，习惯上仍将 $w$ 记为 $T^*v$。

所以我们要做的事非常具体，**把 $(Tu,v)$ 中的 $u$ 提到外层，看剩下的系数是什么。**

### 3. 第二次 Cauchy–Schwarz 不等式用在哪里

展开内积，

$$
(Tu,v)=\int_\Omega\left(\int_\Omega K(x,y)u(y)\,d\mu(y)\right)v(x)\,d\mu(x).
$$

为了把 $u(y)$ 提到外层，需要交换积分次序。先验证

$$
\iint |K(x,y)u(y)v(x)|\,d(\mu\times\mu)<\infty.
$$

乘积中有三个因子，而 Cauchy–Schwarz 不等式要求两个平方可积函数。已知 $K$ 在乘积空间上平方可积，剩下的两个因子就应该合起来看。令 $H(x,y)=u(y)v(x)$，由 Tonelli 定理，

$$
\begin{aligned}
\|H\|_2^2
&=\iint |u(y)|^2|v(x)|^2\,d(\mu\times\mu)\\
&=\left(\int |u(y)|^2\,d\mu(y)\right)
\left(\int |v(x)|^2\,d\mu(x)\right)\\
&=\|u\|_2^2\|v\|_2^2.
\end{aligned}
$$

注意这里允许 $\mu(\Omega)=\infty$。单独把 $u(y)$ 当作二元函数，它未必平方可积。与 $v(x)$ 相乘后，两个变量的积分才都得到了控制。

现在在**乘积空间**上使用 Cauchy–Schwarz 不等式，

$$
\iint |KH|\,d(\mu\times\mu)
\leqslant\|K\|_{L^2(\Omega\times\Omega)}\|u\|_2\|v\|_2<\infty.
$$

于是可以使用 Fubini 定理，

$$
(Tu,v)=\int_\Omega u(y)
\left(\int_\Omega K(x,y)v(x)\,d\mu(x)\right)d\mu(y).
$$

交换变量后的核仍平方可积，由第一步的估计，括号中的函数属于 $L^2$。由表示向量的唯一性，

$$
(T^*v)(y)=\int_\Omega K(x,y)v(x)\,d\mu(x).
$$

此时自由变量是 $y$，积分变量是 $x$。为了与原题逐项比较，统一把自由变量改名为 $x$，把积分变量改名为 $y$，

$$
\boxed{(T^*v)(x)=\int_\Omega K(y,x)v(y)\,d\mu(y).}
$$

两个公式是同一个答案。真正完成转置的那一步发生在交换积分次序时。

### 4. 具体算一次，为什么从 $0$ 到 $x$ 的积分变成了从 $x$ 到 $1$

在实 $L^2[0,1]$ 上，取

$$
(Tu)(x)=\int_0^x u(y)\,dy.
$$

写成固定区间上的积分，核就是 $K(x,y)=\mathbf1_{\{y\leqslant x\}}$。于是

$$
K(y,x)=\mathbf1_{\{x\leqslant y\}},
$$

所以

$$
\boxed{(T^*v)(x)=\int_x^1 v(y)\,dy.}
$$

也可以直接从积分区域看出来，

$$
\begin{aligned}
(Tu,v)
&=\int_0^1 v(x)\left(\int_0^x u(y)\,dy\right)dx\\
&=\int_0^1 u(y)\left(\int_y^1 v(x)\,dx\right)dy.
\end{aligned}
$$

原来固定 $x$，看有哪些输入 $u(y)$ 对这个输出有贡献，答案是 $0\leqslant y\leqslant x$。现在固定 $y$，看这个输入会影响哪些输出，答案是 $y\leqslant x\leqslant1$。这正是矩阵里从看一行变成看一列。

---

## 六、把三道题放回同一个式子里

设 $T$ 是实 $L^2$ 上的有界线性算子，写下

$$
F_v(Tu)=(Tu,v)=(u,T^*v)=F_{T^*v}(u).
$$

第 25 题解释了为什么能用函数 $v$ 表示一个抽象泛函。第 26 题告诉我们，$u\mapsto F_v(Tu)$ 本身又是一个连续线性泛函。第 27 题通过换序，把代表这个新泛函的函数 $T^*v$ 具体算了出来。

最后再看一个自然的推论。若 $x_n\rightharpoonup x$，$T:X\to Y$ 有界线性，要证明 $Tx_n\rightharpoonup Tx$，任取 $f\in Y^*$，就有

$$
f(Tx_n)=(T^*f)(x_n)\longrightarrow(T^*f)(x)=f(Tx).
$$

中间的极限之所以成立，正因为 $T^*f$ 是 $X^*$ 中一个固定的连续线性泛函。下一专题讨论弱收敛时，我们还会反复用到这种把输出空间里的泛函拉回到输入空间的做法。
