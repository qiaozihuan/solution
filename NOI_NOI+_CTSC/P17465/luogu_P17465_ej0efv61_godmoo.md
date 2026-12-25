本题解旨在解释 @[ForgotMe](luogu://user/154560) 的题解中，构造 $c = \frac{b}{a}$（Bell 级数意义下）的动机。~~因为我做题时就没会。~~

upd. 经 @[Sya_Resory](luogu://user/114082) 的指导，好像有点假。设 $f_p$ 为 $f$ 仅保留质数 $p$ 的幂处点值得到的函数，那么 $f$ 可视作所有 $f_p$ 的 Dirichlet 卷积。于是一次修改即为修改单个 $f_p$，若改成 $g_p$，那么等价于 $f$ 卷上 $\frac{g_p}{f_p}$（Dirichlet 卷积意义下的除法），立即得到本文末尾的式子。

以下是原来的推导。

---

记号说明：记前缀和算子为 $\Sigma$，差分算子为 $\Delta$。记数论函数 $f$ 的 DGF 为 $D_f$。

对于关于质数 $p$ 的修改，$f(x)$ 怎么变化与 $v_p(x)$ 相关，故考虑以 $v_p(x)$ 分组。每组分别贡献到前缀和：

$$\Sigma f(n) = \sum_{e = 0} ^ {\lfloor\log_p n\rfloor} f(p ^ e) H_p(\lfloor\frac{n}{p ^ e}\rfloor).$$

其中 $H_p(n) = \sum\limits_{\substack{1 \le i \le n \\ p \nmid i}} f(i)$，读者自证不难。记修改后的函数为 $g$，同理有：

$$\Sigma g(n) = \sum_{e = 0} ^ {\lfloor\log_p n\rfloor} g(p ^ e) H_p(\lfloor\frac{n}{p ^ e}\rfloor).$$

此时做差可以得到 $\mathcal O(n + q\sqrt n\log n)$ 的递推做法，但求 $H_p$ 的过程难以优化。我们考虑去掉 $H_p$！

---

::::info[前置知识：整除 Dirichlet 卷积]

学习自[此处](https://www.cnblogs.com/CDOI-24374/p/17437278.html)。

记前缀和算子为 $\Sigma$。在杜教筛的推导中，我们曾见过这样一条式子：

$$f = g * h \iff \Sigma f(n) = \sum_{i = 1} ^ {n} g(i)\Sigma h\left(\left\lfloor\frac{n}{i}\right\rfloor\right).$$

我们称 $f = g~\square~h$ 当且仅当 $f(n) = \sum\limits_{d = 1} ^ {n} g(d)h(\lfloor\frac{n}{d}\rfloor)$。这种卷积方式可视作补充了 $d \nmid n$ 时的贡献的另类 Dirichlet 卷积，遂将其称作「整除 Dirichlet 卷积」。于是上式可写为：

$$f = g * h \iff \Sigma f = g~\square~\Sigma h.$$

得到 Dirichlet 卷积与整除 Dirichlet 卷积的关系式。

::::

令 $f_p(x) = \begin{cases} f(x) & \exist e \in \mathbb N, p ^ e = x \\ 0 & \mathrm{otherwise.} \end{cases}$，$g_p(x) = \begin{cases} g(x) & \exist e \in \mathbb N, p ^ e = x \\ 0 & \mathrm{otherwise.} \end{cases}$，那么 $F, G$ 可写作整除 Dirichlet 卷积的形式：

$$\begin{align*}
\Sigma f &= f_p~\square~H_p, \\
\Sigma g &= g_p~\square~H_p.
\end{align*}$$

由整除 Dirichlet 卷积的性质，有 $f = f_p * \Delta H_p$ 且 $g = g_p * \Delta H_p$。写为 DGF 的形式：

$$\begin{align*}
D_f &= D_{f_p}D_{\Delta H_p}, \\
D_g &= D_{g_p}D_{\Delta H_p}.
\end{align*}$$

两式相除即可消掉 $H_p$，得 $D_g = \frac{D_{g_p}}{D_{f_p}} D_f$。

求 $\frac{D_{g_p}}{D_{f_p}}$ 可以视作 Bell 级数的除法，可以在项数平方级别的复杂度内求出。随后的递推可以阈值分治做到 $\mathcal O(\sqrt n)$，具体可以看 @[ForgotMe](luogu://user/154560) 的题解。
