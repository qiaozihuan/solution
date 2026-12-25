隆重介绍！[Chirp Z-Transform](https://www.luogu.com.cn/problem/P6800) 与你！

板子题相当于要求：
$$
\sum\limits_{j=0}^{n-1}a_jc^{ij}
$$
我们已知有：
$$
ij=\binom{i+j}{2}-\binom{i}{2}-\binom{j}{2}
$$
那么可以把式子拆开：
$$
\begin{align*}
&\sum\limits_{j=0}^{n-1}a_jc^{ij}\\
=&c^{-\binom{i}{2}}\sum_{j=0}^{n-1}a_jc^{-\binom{j}{2}}c^{\binom{i+j}{2}}
\end{align*}
$$
注意到这是一个差卷积形式，直接卷即可。

[Chirp Z-Transform](https://www.luogu.com.cn/problem/P6800)，快乐的变换！
