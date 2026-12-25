写个没那么 alien 的。

方法很朴素，但是我写出来的可能有点跳跃，哪里跳了可以评论我改。

崇拜 lxy 帮我补锅。

## 推式子

考虑方差是平方平均数减平均数平方：

$$
\begin{aligned}
ans=&\sum\limits_\text{any\ subsq}\frac1l\sum\limits_{a\in\text{subsq}}a^2\\
-&\sum\limits_\text{any\ subsq}\frac1{l^2}(\sum\limits_{a\in\text{subsq}}a)^2
\end{aligned}
$$

先研究上面的，把枚举子序列的形式改成枚举子序列长度：

$$
\begin{aligned}
=&\sum\limits_{l=2}^nC_{n-1}^{l-1}\frac1l\sum a^2\\
=&\sum\limits_{l=2}^n\frac{(n-1)!}{(l-1)!(n-l)!}\frac1l\sum a^2\\
=&\sum\limits_{l=2}^n\frac{n!}{l!(n-l)!}\frac1n\sum a^2\\
=&\frac1n\sum\limits_{l=2}^nC_n^l\sum a^2\\
=&\frac{2^n-1-n}{n}\sum a^2
\end{aligned}
$$

下面的呢

$$
\begin{aligned}
=&\sum\limits_\text{any\ subsq}\frac1{l^2}(\sum\limits_{a\in\text{subsq}}a^2+2\sum\limits_{a,b\in\text{subsq}\&a<b}ab)\\
=&\sum\limits_{l=2}^n\frac1{l^2}(C_{n-1}^{l-1}\sum a^2+2C_{n-2}^{l-2}\sum\limits_{a<b}ab)\\
=&\sum\limits_{l=2}^n\frac1{l^2}(C_{n-1}^{l-1}\sum a^2+C_{n-2}^{l-2}((\sum a)^2-\sum a^2))\\
=&\sum\limits_{l=2}^n\frac1{l^2}((C_{n-1}^{l-1}-C_{n-2}^{l-2})\sum a^2+C_{n-2}^{l-2}(\sum a)^2)\\
=&\sum\limits_{l=2}^n\frac1{l^2}(C_{n-1}^{l-1}-C_{n-2}^{l-2})\sum a^2\\
&+\sum\limits_{l=2}^n\frac1{l^2}C_{n-2}^{l-2}(\sum a)^2
\end{aligned}
$$

又裂成两部分。上半部分：

$$
\begin{aligned}
&\sum\limits_{l=2}^n\frac1{l^2}(C_{n-1}^{l-1}-C_{n-2}^{l-2})\sum a^2\\
=&\sum\limits_{l=2}^{n-1}\frac1{l^2}C_{n-2}^{l-1}\sum a^2\\
=&\sum\limits_{l=2}^{n-1}\frac1{l^2}\frac{(n-2)!}{(l-1)!(n-l-1)!}\sum a^2\\
=&(n-2)!\sum\limits_{l=2}^{n-1}\frac1{(l\times l!)\times(n-l-1)!}\sum a^2\\
\end{aligned}
$$

$\sum\limits_{l=2}^n\frac1{(l\times l!)\times(n-l)!}$ 直接 NTT 预处理。[搞个快点的板子。](https://judge.yosupo.jp/submissions/?problem=convolution_mod_large&order=%2Btime&status=AC)

下半部分：

$$
\begin{aligned}
&\sum\limits_{l=2}^n\frac1{l^2}C_{n-2}^{l-2}(\sum a)^2\\
=&\sum\limits_{l=2}^n\frac1{l^2}\frac{(n-2)!}{(l-2)!(n-l)!}(\sum a)^2\\
=&(n-2)!\sum\limits_{l=2}^n\frac1{(l^2\times(l-2)!)\times(n-l)!}(\sum a)^2\\
\end{aligned}
$$

这个也 NTT 预处理。

记 $A(n)=\sum\limits_{l=2}^n\frac1{(l\times l!)\times(n-l)!}$，$B(n)=\sum\limits_{l=2}^n\frac1{(l^2\times(l-2)!)\times(n-l)!}$。

最后答案是：

$$
\begin{aligned}
&\frac{2^n-1-n}{n}\sum a^2-(n-2)!\sum\limits_{l=1}^{n-1}\frac1{(l\times l!)\times(n-l-1)!}\sum a^2-(n-2)!B(n)(\sum a)^2\\
=&(\frac{2^n-1}n-(n-2)!A(n-1))\sum a^2-(n-2)!B(n)(\sum a)^2
\end{aligned}
$$

特判 $n=1,2$。

## ds

区间加，区间查询平方和、和。

平方和直接 $(a+b)^2=a^2+2ab+b^2$ 做。

## code

板子里有 `consteval`，必须用 C++20。

代码太长了放在[这里](https://vjudge.net/solution/46511328/VdAVcML1chab0JnwIZcq)。
