考虑题目提示 $n$ 个取值在 $[0, 1]$ 等概率随机的变量 $x_1, \cdots, x_n$，那么有第 $k$ 小的变量期望为 $\frac{k}{n + 1}$。

考虑 kruskal 加边过程，答案表示如下：

设事件 $X_k$ 为选取边权第 $k$ 小边后图变为连通，则该边为 mst 上边权最大边，其边权期望为 $\frac{k}{m + 1}$。那么 $E = \sum_{k = 1}^{m} P(X_k) \frac{k}{m + 1}$。

需要求 $P(X_k)$。设事件 $B_k$ 代表连接边权前 $k$ 小的边，图连通，那么 $P(X_k) = P(B_k) - P(B_{k - 1})$。

后面的 dp 类似 P8189。钦定一个子集连通或不连通做 dp，设 $f_{S, i}$ 表示 $S$ 导出子图内选择 $i$ 条边不连通的方案数，$g_{S, i}$ 表示连通的方案数。

$g$ 和 $f$ 的关系是总和等于导出子图边数 $d_S$ 选 $i$。

$f$ 的转移考虑钦定代表点 $\text{lowbit}(S)$，找其所在的连通块进行转移以保证不重不漏，让连通块 $T$ 内保证连通，其他部分任意，即 $f_{S, i} = \sum_{T \subseteq S} \sum_{j = 0}^{d_T} g_{T, j} \binom{d_{S \setminus T}}{i - j}$。

直接转移即可。答案 $E = \sum_{k = 1}^m \frac{k}{m + 1} (\frac{f_{U, k - 1}}{\binom{m}{k - 1}} - \frac{f_{U, k}}{\binom{m}{k}})$。

```cpp
using namespace std;
int n, m;
struct E { int u, v; } es[50];
int C[50][50], d[1050], f[1050][50], g[1050][50];
signed main() {
	cin >> n >> m;
	C[0][0] = 1;
	for(int i = 1; i <= 45; i++) {
		C[i][0] = 1;
		for(int j = 1; j <= i; j++) C[i][j] = C[i - 1][j] + C[i - 1][j - 1];
	}
	for(int i = 1; i <= m; i++) cin >> es[i].u >> es[i].v;
	for(int st = 0; st < (1 << n); st++)
		for(int i = 1; i <= m; i++)
			if(((st >> (es[i].u - 1)) & 1) && ((st >> (es[i].v - 1)) & 1))
				d[st]++;
	for(int i = 1; i < (1 << n); i <<= 1) g[i][0] = 1, f[i][0] = 0;
	for(int st = 1; st < (1 << n); st++) {
		if(__builtin_popcount(st) == 1) continue;
		int pos = st & (-st);
		for(int tst = (st - 1) & st; tst; tst = (tst - 1) & st)
			if(tst & pos)
				for(int i = 0; i <= d[tst]; i++)
					for(int j = 0; j <= d[st ^ tst]; j++)
						f[st][i + j] += g[tst][i] * C[d[st ^ tst]][j];
		for(int i = 0; i <= d[st]; i++) g[st][i] = C[d[st]][i] - f[st][i];
	}
	int U = (1 << n) - 1; double ans = 0;
	for(int i = 1; i <= m; i++) {
		double P = f[U][i - 1] * 1.0 / C[m][i - 1], PP = f[U][i] * 1.0 / C[m][i];
		ans += i * 1.0 / (m + 1) * (P - PP);
	}
	cout << fixed << setprecision(6) << ans;
	return 0;
}
```
