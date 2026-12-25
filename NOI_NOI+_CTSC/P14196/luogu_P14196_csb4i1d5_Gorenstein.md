先考虑那些需要在卡牌中出现的数的集合 $S$。设 $S_1$ 为仅在左边出现的数的集合，$S_2$ 为仅在右边出现的数的集合。对于一条限制 $(a_j,b_j)$，$S_1,S_2$ 皆不能同时包含 $a_j,b_j$。换言之，每对 $\{a_j,b_j\}$ 皆不能是 $S_1$ 或 $S_2$ 的子集。于是可令 $f({\{a_j,b_j\}})=1$，对 $f$ 做子集包含的 Mobius 变换得 $\widehat f$，则应有 $\widehat f(S_1)=\widehat f(S_2)=0$。由于我们要求 $S_1,S_2$ 只包含必须在卡片中出现的数，因而对于其他数 $x$，在做 Mobius 变换前也需要令 $f(\{x\})=1$。

对于一组 $S_1,S_2$，方案数相当于是将 $n_j\,(j=1,2)$ 分为 $|S_j|+(|S|-|S_j|-|S_{3-j}|)=|S|-|S_{3-j}|$ 个非空的有序集合与 $n-|S|$ 个可空的有序集合的方案数，即 $\binom{n_j+(m-|S|-1)}{|S|-|S_{3-j}|+m-|S|-1}=\binom{n_j+m-|S|-1}{m-|S_{3-j}|-1}$。因而答案为

$$
\sum_{\widehat f(S_1)=0}\binom{n_2+m-|S|-1}{m-|S_1|-1}\sum_{\substack{S_1\cap S_2=\varnothing\\\widehat f(S_2)=0}}\binom{n_1+m-|S|-1}{m-|S_2|-1}.
$$

令 $g(T):=\binom{n_1+m-|S|-1}{m-|T|-1}\chi_{\widehat f^{-1}(0)}(T)$，对 $g$ 做 Mobius 变换，则答案为

$$
\sum_{\widehat f(S_1)=0}\binom{n_2+m-|S|-1}{m-|S_1|-1}\widehat g((S_1)^c).
$$

----

注：定义在集合上的函数 $f$ 的 Mobius 变换为 $\widehat f(K):=\sum_{L\subset K}f(L)$，可以使用高维前缀和或 FWT 求出。$\chi$ 为特征函数 (示性函数)，$\chi_X(x)=\begin{cases}1,&x\in X\\0,&x\notin X\end{cases}$。$[m]=\{1,2,\cdots,m\}$，这是组合学中常用的记号。对于 $X\in\mathcal P([m])$，$X^c:=[m]\setminus x$ 为 $X$ 在 $[m]$ 中的补集。$\widehat f^{-1}(0):=\{E:\widehat f(E)=0\}\subset\mathcal P([m])$，因而

$$
\chi_{\widehat f^{-1}(0)}(T)=\begin{cases}
1,&\widehat f(T)=0,\\
0,&\widehat f(T)>0.
\end{cases}
$$

也就是说，如果选取 $T$ 是合法的，则 $T$ 这个集合贡献 $g(T)=\binom{n_1+m-|S|-1}{m-|T|-1}$ 的值，反之贡献 $0$。注意到 $S_1\cap S_2=0$ 当且仅当 $S_2\subset (S_1)^c$，故对 $g$ 做子集求和就能求出求和中的第二项 $\sum\limits_{\substack{S_1\cap S_2=\varnothing\\\widehat f(S_2)=0}}\binom{n_1+m-|S|-1}{m-|S_2|-1}$。
