[原题链接](https://www.luogu.com.cn/problem/P7967)

竟然是连续段 DP ！？赶紧记录一下套路。

## 分析

先对题目做一个小转化。将 $n$ 个磁铁尽可能紧密的排列在一起，同时这个排列的长度是 $k$（最左端磁铁与最右端磁铁的距离），那么还剩下 $l-k$ 个空位，所以这个磁铁排列的贡献就是 $\binom{l-k+n}{n}$。现在我们只需要求长度为 $k$ 的磁铁排列有多少个。

按照连续段 DP 的思想设计状态，$f_{i,j,k}$ 表示考虑前 $i$ 个磁铁，形成了 $j$ 个连续段，长度为 $k$ 的方案数，答案就是 $\sum f_{n,1,i} \times \binom{l-i+n}{n}$。

对于两个磁铁 $i,j$，若 $r_i<r_j$ 则只需要考虑 $r_j$ 的限制，因此要将 $r$ 排序。转移考虑三种操作：（注意箭头方向）
 
 1. 新建段：$f_{i,j,k} \times (j+1) \rightarrow f_{i+1,j+1,k+1}$
 2. 合并段：$f_{i,j,k} \times (j-1) \rightarrow f_{i+1,j-1,k+2r_{i+1}-1}$
 3. 扩展段：$f_{i,j,k} \times 2j \rightarrow f_{i+1,j,k+r_{i+1}}$

代码里将数组开大一点就不用讨论越界的问题了（偷懒）

## Code
```cpp
int main() {
	init(20000);
	scanf("%d%d", &n, &l);
	for (int i = 1; i <= n; i++) scanf("%d", &r[i]);
	sort(r + 1, r + n + 1);
	f[0][0][0] = 1;
	for (int i = 0; i < n; i++)
		for (int j = 0; j <= i; j++)
			for (int k = 0; k < l; k++) {
				//New
				add(f[i + 1][j + 1][k + 1], (ll)f[i][j][k] * (j + 1) % mod);
				//Merge
				add(f[i + 1][j - 1][k + 2 * r[i + 1] - 1], (ll)f[i][j][k] * (j - 1) % mod);
				//Extend
				add(f[i + 1][j][k + r[i + 1]], (ll)f[i][j][k] * j * 2 % mod);
			}
	int ans = 0;
	for (int i = 1; i <= l; i++) add(ans, (ll)f[n][1][i] * C(l - i + n, n) % mod);
	printf("%d", ans);
	return 0;
}
```
