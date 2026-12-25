### 关于暴力...

数据范围看似很小，但是暴力也是不好过的。

计算一次 $f(x)$，使用矩阵快速幂，就是 $h(x)=m^3\log_2 x$，不计其常数，暴力计算每一个区间，也就是：

$$\text{final overhead}=\sum_{i=1}^n(n-i+1)\cdot h(10^i)$$

$h(10^i)=m^3\log_210^i=i\cdot m^3\log_210$，将 $\log_210$ 作为常数剥离出来，最终的算法复杂度在 $O(n^3m^3),n=|s_0|$ 并带有 $\displaystyle\frac16$ 的常数。

此处估作 $\log_210\approx3$，则最终是 $\displaystyle\frac12$ 的常数，带入题目数据范围：

$$\frac12\times5^3\times500^3=5^5\times10^5\approx3\times10^8$$

即使是锣鼓机子，一秒钟也不好说，加上矩阵快速幂、大量取模的常数应该就更不好说了吧...

---

### 转变思路...

$f$ 直接用矩阵快速幂是毋庸置疑：

$$
\textbf{P}=\overbrace{\begin{bmatrix}
0&\cdots&1
\end{bmatrix}}^{m}
$$

其中 $\textbf P_{1,m}$ 表示 $f_0$，即初始状态。

$$
\textbf{T}=\begin{bmatrix}
0&0&0&\cdots&1\\
1&0&0&\cdots&1\\
0&1&0&\cdots&1\\
\vdots&\vdots&\vdots&\ddots&\vdots\\
0&0&0&\cdots&1
\end{bmatrix}
$$

主对角线下面的斜线都是 $1$，最后一列也是 $1$，这就是递推矩阵。

那么，我们用一个 $f'(x)=\textbf{P}\cdot\textbf{T}^x$ 来表示矩阵快速幂最后所得结果，那么 $f(x)$ 即为 $[f'(x)]_{1,m}$。

再考虑函数 $g'(x)$ 表示『$s_0$ 的前缀 $[1,x]$ 的所有 $f'(x)$ 的总和矩阵』，也就是原来的 $g$：*（不引起歧义时，可能将『数字串切片』与『数字串切片代表的数字』混用）*

$$
g(s)=\sum_{p\text{ 为 }s\text{ 的一个拆分}}f\bigg(\sum_{b\in p}b\bigg)
$$

和新的 $g'$：

$$
g'(x)=\sum_{p\text{ 为 }s_0[1,x]\text{ 的一个拆分}}f'\bigg(\sum_{b\in p}b\bigg)
$$

$g(s_0)$ 即为 $[g'(n)]_{1,m}$。

---

### 化解式子...

到现在为止只是换皮操作，接下来要深入剖析内核，推导式子，以方便计算。

我们不难发现一个东西：

$$
f'(a)\cdot\textbf{T}^b=f'(a+b)
$$

哈？这不是显而易见吗？

少等片刻，你便会知道，我们把一切转化成矩阵的优越性。

再来看看 $g'$，我们来枚举最后一段的长度 $z$ 进行转移：

$$
g'(x)=\sum_{z=1}^xg'(x-z)\cdot\textbf T^{s_0[x-z+1,x]}
$$

欸？为什么可以这么写？

你会发现：

$$
\sum_{p\text{ 为 }s_0[1,x-z]\text{ 的一个拆分}}\bigg[f'\bigg(\sum_{b\in p}b\bigg)\cdot\textbf T^{s_0[x-z+1,x]}\bigg]=\sum_{p\text{ 为 }s_0[1,x-z]\text{ 的一个拆分}}f'\bigg(s_0[x-z+1,x]+\sum_{b\in p}b\bigg)
$$

现在，你应该就反应过来矩阵乘法的优越性了——它帮助我们拆分了最后一段，这依靠了『指数的加法』与『幂的乘法』的对应。

而如果不转化成矩阵，拆解的这一步是无法进行的（我们没有很好的办法把 $f(a+b)$ 括号内部的某个元拎出来呢）。

---

### 最终算法！

现在，我们只要递推就好了，可是不用矩阵快速幂的人要想的可就多了。

提前计算出来所有的 $\textbf T^{s_0[l,r]}$：

$$
\textbf T^{s_0[l,r]}=\bigg(\textbf T^{s_0[l,r-1]}\bigg)^{10}\cdot\textbf T^{s_0[r]}
$$

一次递推是 $O(m^3)$ 的（当然，用快速幂也仍有 $\displaystyle\frac 12\cdot\log_210$ 的常数，但是在现在的时间复杂度已经无所谓了），所以这里的预处理时间复杂度也是 $O(n^2m^3)$ 的。

再直接套上 $g'$ 的递推公式，就能在优秀的 $O(n^2m^3)$ 时间复杂度内解决该问题。

> tips：别忘记 $g'(0)=\textbf P$ 哦。
