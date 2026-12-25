### 思路转化

首先定义数组 $b$，长度为 $n+1$：
$$
b_1 = a_1,\quad b_{n+1} = a_n,\quad b_i = a_{i-1} \oplus a_i\;(2 \le i \le n).
$$
则原序列价值可写为
$$
V_a = \sum_{i=1}^{n+1} b_i.
$$
一次操作（修改某个 $a_i$）相当于选择一对相邻的 $b_i,b_{i+1}$，将它们同时异或上同一个非负整数 $k$，花费为 $C$。

以样例二为例：  
原序列 $a$：`6 6 6 1 1 6 6 6`  
初始 $b$ 序列：`6 0 0 7 0 7 0 0 6`  
若将 $a_3$ 改为 $0$，则：  
```
6 6 6 1 1 6 6 6 -> 6 6 0 1 1 6 6 6
6 0 0 7 0 7 0 0 6 -> 6 0 6 1 0 7 0 0 6
```
相当于 $b_3,b_4$ 同时异或了 $6$。

于是问题就转化为了：对 $b$ 执行若干次“相邻两数同时异或某值”的操作，使 $\sum b_i + pC$ 最小。

### 一种好的结构

因为每个 $a_i$ 至多被修改一次（你总不能一个位置修来修去），所以 $b$ 上的异或操作会形成若干不相交的区间。  
例如 $b_4 \oplus k_1$、$b_5 \oplus k_1$、$b_5 \oplus k_2$、$b_6 \oplus k_2$ 覆盖了区间 $[4,6]$。

对于一个区间 $[l,r]$，有一种较优的操作方式就是：依次对 $i = l, l+1, \dots, r-1$ 执行
1. $b_{i+1} \leftarrow b_{i+1} \oplus b_i$，
2. $b_i \leftarrow b_i \oplus b_i$。

这个过程共执行 $r-l$ 次相邻异或操作，区间内除 $b_r$ 外全部变为 $0$，且
$$
b_r = \bigoplus_{i=l}^{r} b_i.
$$
如果不考虑 $C$，该区间最终产生的代价即为 $\bigoplus_{i=l}^{r} b_i$（其余位置贡献 $0$）。

### 正确性分析

因为每次对于 $b_i \text{,} b_{i+1}$ 的异或操作在某个二进制位下，要么同时反转这一位，要么什么也不做。因此整个区间内该二进制位 $1$ 的个数的奇偶性保持不变，奇数个 $1$ 的二进制位必然会产生代价。  
又因为 $\bigoplus_{i=l}^{r} b_i$ 中每一个为 $1$ 的二进制位，在原区间各 $b_i$ 上该位为 $1$ 的数量为奇数，所以前面的异或方案产生的代价 $\bigoplus_{i=l}^{r} b_i+C(r-l)$ 就是最小的。

### 最终解决方案

考虑动态规划，设 $f_i$ 表示考虑了前 $i$ 个位置时的最小总代价，转移方程为：
$$
f_i = \min_{j=0}^{i-1}\Bigl(f_j + (i-j-1)C + \bigoplus_{k=j+1}^{i} b_k\Bigr)
$$
还原到数组 $a$ 上就是：
$$
f_i = \min_{j=0}^{i-1}\bigl(f_j + (i-j-1)C + a_i \oplus a_j\bigr)
$$  
但这个东西是 $O(n^2)$ 的，可以使用按值域对半分块的方法进行优化。  
先移位一下：
$$
f_i - iC = \min_{j=0}^{i-1}\bigl(f_j - (j+1)C + a_i \oplus a_j\bigr)
$$
定义 $v_j = f_j - (j+1)C$，则：
$$
f_i - iC = \min_{j=0}^{i-1}\bigl(v_j + a_i \oplus a_j\bigr)
$$
将 $a_j$ 拆成高位 $u_j$ 和低位 $d_j$（即 $a_j = (u_j \ll B) + d_j$），同样 $a_i$ 拆为 $u_i,d_i$。那么：
$$
a_i \oplus a_j = \bigl((u_i \oplus u_j) \ll B\bigr) + (d_i \oplus d_j)
$$
可以维护二维数组 $mp[x][y]$：
$$
mp[x][y] = \min_{u_j = x,d_i=y}\bigl(v_j + (d_j \oplus d_i)\bigr)
$$
查询时枚举 $x$，用 $(d_i \oplus y) + f_i - (i+1)C$ 更新最小值即可。

### Code:

```cpp
int n, k;
int a[200003];
int mp[2048][2048];
signed main() {
	int t = read();
	while (t--) {
		n = read(), k = read();
		for (int i = 1; i <= n; i++) {
			a[i] = read();
		}n++;
		a[n] = 0;
		int m = (1 << 9) - 1;
		memset(mp, 0x3f, sizeof mp);
		for (int i = 0; i <= m; i++) {
			mp[0][i] = i - k;
		}
		for (int i = 1; i <= n - 1; i++) {
			int u = a[i] >> 9, d = a[i] ^ (u << 9);
			int mi = INT_MAX;
			for (int j = 0; j <= m; j++) {
				mi = min(mi, ((j ^ u) << 9) + mp[j][d]);
			}
			mi += i * k;
			for (int j = 0; j <= m; j++) {
				mp[u][j] = min(mp[u][j], (j ^ d) + mi - (i + 1) * k);
			}
		} 
		int u = a[n] >> 9, d = a[n] ^ u;
		int mi = INT_MAX;
		for (int j = 0; j <= m; j++) {
			mi = min(mi, ((j ^ u) << 9) + mp[j][d]);
		}
		mi += n * k;
		writeln(mi);
	}
	return 0;
}
```
~~使用了 deepseek 进行辅助，写一半还发现与金钩大佬已有题解的 dp 是同一个结构，但毕竟是不同的分析思路说是。~~
