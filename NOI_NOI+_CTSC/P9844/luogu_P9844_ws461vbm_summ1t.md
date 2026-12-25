和[比赛](https://www.luogu.com.cn/problem/P8868)有些相似之处，都是维护历史版本和，只不过这题可以用不卡常的矩阵做。

版本和是可以差分的，所以将 $[x,y]$ 的答案转化为 $[1,y]$ 减去 $[1,x-1]$ 区间的答案，接下来我们要做的就是查询区间历史平方版本和。

这是比较套路的，可以直接矩阵转移：维护区间长度 $len$，区间和 $s_1$，区间平方和 $s_2$，区间历史版本平方和 $S$，对于区间整体加 $x$，转移矩阵不难推出：

* $\begin{bmatrix}
 len & s_1 & s_2 &S
\end{bmatrix}\times \begin{bmatrix}
 1 & x & x^2 &x^2\\
0 & 1 & 2x & 2x\\
0 & 0& 1 & 1\\
0&0&0&1
\end{bmatrix}=\begin{bmatrix}len,s_1',s_2',S'\end{bmatrix}$

同时还要注意没有修改操作的区间，历史平方版本和也要改变：

* $\begin{bmatrix}
 len & s_1 & s_2 &S
\end{bmatrix}\times\begin{bmatrix}
 1 & 0 & 0 &0\\
0 & 1 & 0 & 0\\
0 & 0& 1 & 1\\
0&0&0&1
\end{bmatrix}=\begin{bmatrix}
 len & s_1 & s_2 &S'
\end{bmatrix}$

矩阵乘法具有结合律，线段树维护就好了，区间乘一个矩阵，询问区间矩阵和，这是好做的。

最后再提一点卡常的技巧：

* 快读快写啥的。
* 循环展开。
*  pushdown 时，如果懒标记是单位矩阵，一定要 return，可以大大减少运算量。
* 取模运算转化为减法,特别注意本题 $a_i,x_i$ 可能为**负数**，注意取模的正确姿势。
* 能不用 ```long long``` 就不用，只在计算时乘个 ```1ll```。
* 线段树维护的矩阵是 $1\times 4$ 的。

最后这个题就轻松过掉了，代码有点太长，就放剪贴板了。

[**code**](https://www.luogu.com.cn/paste/3n1vc6yv)
