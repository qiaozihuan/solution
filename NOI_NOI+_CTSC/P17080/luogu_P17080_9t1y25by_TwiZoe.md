定义 $d_k=\sum\limits_{i+j=k}f_if_j$，有如下推导：

$$d_{k+1}=\sum\limits_{i+j=k+1}f_if_j=f_{k+1}f_0+f_kf_1+\sum(pf_{i-1}+qf_{i-2})f_j\\=f_{k+1}f_0+f_kf_1+qd_{k-1}+p(d_k-f_kf_0)\\=pd_k+qd_{k-1}+qf_0f_{k-1}+f_kf_1\qquad\quad\,\,$$

我们定义 $S_k=\sum\limits_{i=0}^k d_k$，可以结合上式得到以下矩阵关系构建：

$$
\begin{pmatrix}
S_{k+1} \\
S_k \\
d_{k+1} \\
d_k \\
f_{k+1} \\
f_k
\end{pmatrix}
=
\begin{pmatrix}
1 & 0 & p & q & f_1 & qf_0 \\
1 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & p & q & f_1 & qf_0 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & p & q \\
0 & 0 & 0 & 0 & 1 & 0
\end{pmatrix}
\begin{pmatrix}
S_k \\
S_{k-1} \\
d_k \\
d_{k-1} \\
f_k \\
f_{k-1}
\end{pmatrix}
$$

而答案即是求 $S_n$，可利用矩阵快速幂进行计算。

然而如果直接正常处理便发现 TLE 了，但是事实上矩阵乘法优化空间是不小的（快读就不说了）。一个很重要的点便是取模次数（取模真的很花时间），要尽量能少取模就少取模，举个例子，矩阵乘法时，如果已经保证两个相乘矩阵的元素 $<mod$，那么计算过程中 $a_{ij}\leqslant 6*10^{18}$ 不会溢出，故而可以大胆把取模放在第三重循环外面。

到此发现最大耗时点达到 1.1s，最后我加上了两个小优化便卡到700ms+：
1. 把矩阵乘法定义部分的 $j$ 循环与 $k$ 对调，因为 $a[i][k]$ 用到的比 $a[i][j]$ 多一个数量级。
2. 当判断 $a[i][k]=0$ 时直接跳过，因为初始矩阵较为稀疏。

具体部分代码如下：
```cpp
struct matrix {
	long long A[6][6] = { 0 };
	matrix operator *(const matrix& o) {
		matrix tmp;
		for (int i = 0; i < 6; i++) {
			for (int k = 0; k < 6; k++) {
				if (!A[i][k])continue;
				for (int j = 0; j < 6; j++) {
					tmp.A[i][j] += A[i][k] * o.A[k][j];
				}
			}
			for (int j = 0; j < 6; j++)if (tmp.A[i][j] >= mod)tmp.A[i][j] %= mod;
		}
		return tmp;
	}
};
```
