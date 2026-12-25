# P17080 题解：矩阵快速幂优化双重求和

## 形式化题意

定义
$$
f_n = \begin{cases} a, & n=0 \\ b, & n=1 \\ qf_{n-2}+pf_{n-1}, & n\ge 2 \end{cases}
$$

给定 $n\le 10^{18}$，求
$$
\sum_{i=0}^{n}\sum_{j=0}^{n-i} f_i\times f_j
$$

## 符号约定

记
$$
T_k = \sum_{i=0}^{k} f_i f_{k-i},\qquad S_k = S_{k-1}+T_k\quad(S_0=a^2)
$$

显然 $S_n$ 即为所求答案。

## 递推关系的推导

对 $k\ge 2$，展开 $T_k$：

$$
\begin{aligned}
T_k &= \sum_{i=0}^{k} f_i f_{k-i} \\
&= \sum_{i=0}^{k-2} f_i(qf_{k-i-2}+pf_{k-i-1}) + f_1f_{k-1}+f_0f_k \\
&= q\sum_{i=0}^{k-2} f_i f_{k-i-2} + p\sum_{i=0}^{k-2} f_i f_{k-i-1} + bf_{k-1}+af_k \\
&= q\sum_{i=0}^{k-2} f_i f_{k-i-2}
   + p\Bigl(\sum_{i=0}^{k-1} f_i f_{k-i-1} - f_{k-1}f_0\Bigr)
   + bf_{k-1}+af_k \\
&= q\sum_{i=0}^{k-2} f_i f_{k-i-2}
   + p\sum_{i=0}^{k-1} f_i f_{k-i-1}
   - apf_{k-1}+bf_{k-1}+af_k \\
&= q\sum_{i=0}^{k-2} f_i f_{k-i-2}
   + p\sum_{i=0}^{k-1} f_i f_{k-i-1}
   - apf_{k-1}+bf_{k-1}
   + a(qf_{k-2}+pf_{k-1}) \\
&= q\sum_{i=0}^{k-2} f_i f_{k-i-2}
   + p\sum_{i=0}^{k-1} f_i f_{k-i-1}
   + bf_{k-1}+aqf_{k-2}
\end{aligned}
$$

注意到
$$
\sum_{i=0}^{k-1} f_i f_{k-i-1}=T_{k-1},\qquad
\sum_{i=0}^{k-2} f_i f_{k-i-2}=T_{k-2}
$$

因此得到简洁的递推式：

$$
\boxed{T_k = pT_{k-1}+qT_{k-2}+bf_{k-1}+aqf_{k-2},\quad k\ge 2}
$$

## 矩阵快速幂构造

选取状态向量
$$
V_k = \begin{bmatrix} S_k & T_{k+1} & T_k & f_{k+1} & f_k \end{bmatrix}
$$

则有右乘递推关系：

$$
\begin{bmatrix}
S_k & T_{k+1} & T_k & f_{k+1} & f_k
\end{bmatrix}=
\begin{bmatrix}
S_{k-1} & T_k & T_{k-1} & f_k & f_{k-1}
\end{bmatrix}
\begin{bmatrix}
1 & 0 & 0 & 0 & 0 \\
1 & p & 1 & 0 & 0 \\
0 & q & 0 & 0 & 0 \\
0 & b & 0 & p & 1 \\
0 & aq & 0 & q & 0
\end{bmatrix}
$$

记转移矩阵为
$$
M =
\begin{bmatrix}
1 & 0 & 0 & 0 & 0 \\
1 & p & 1 & 0 & 0 \\
0 & q & 0 & 0 & 0 \\
0 & b & 0 & p & 1 \\
0 & aq & 0 & q & 0
\end{bmatrix}
$$

## 初始状态

首先计算必要的初值：

$$
\begin{aligned}
f_0 &= a,\quad f_1 = b\\
T_0 &= a^2,\quad T_1 = 2ab,\quad S_0 = T_0=a^2
\end{aligned}
$$

初始状态向量为：

$$
V_0 =
\begin{bmatrix}
S_0 & T_1 & T_0 & f_1 & f_0
\end{bmatrix}
=
\begin{bmatrix}
a^2 & 2ab & a^2 & b & a
\end{bmatrix}
$$

## 答案计算

对于 $n\ge 1$，有
$$
V_n = V_1 \times M^{\,n-1}
$$

所求答案即为 $V_n$ 的第一个分量 $S_n$。

特别地，当 $n=0$ 时，直接输出 $S_0=a^2$。

---
呜哇……这真的是人家的第一篇题解啦！如有疏漏还请各位大佬轻喷～

写得不太好，但真的已经很努力很努力了……

都看到这里了，能不能给个赞鼓励一下下？～谢谢你～

有任何疑问或更好的做法，也欢迎在评论区交流讨论。
