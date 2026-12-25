### [P4569 [BJWC2011] 禁忌](https://www.luogu.com.cn/problem/P4569)
### Solution
以下中的 $k$ 就是 $\text{alphabet}$。$\\$
首先是个多串匹配问题，所以先建出 AC 自动机进行 DP。对于一个串的伤害值，可以贪心求得，注意不能重复！也就是说，当当前位有一个后缀是禁忌串时，则转移到下一位需要将在自动机上当前的点**回到根节点**。若没有，则正常转移到下一位。$\\$
于是就有 DP：令 $f_{i,j}$ 表示当前在第 $i$ 位，在 AC 自动机的节点 $j$ 上的期望伤害。考虑刷表。令 $u$ 为下一位选择字母 $t$ 时 $j$ 的位置，即自动机的 $son_{j,t}$。
$$\begin{cases} f_{i+1,u} \gets \frac{1}{k}f_{i,j} & \text{j has no vaild suffix} \\ f_{i+1,0} \gets \frac{1}{k}(f_{i,j}+1) & \text{otherwise}
\end{cases}$$
发现 $f_{i+1}$ 可以由 $f_i$ 的线性组合表示，则直接矩阵快速幂。然后就做完了。$\mathcal O((\sum\lvert S_i \rvert)^3 \log len)$。
```cpp
void ins(char *s) {
	int p = 0;
	for (int i = 0; s[i]; i ++ ) {
		int u = s[i] - 'a';
		if (!son[p][u]) son[p][u] = ++ idx;
		p = son[p][u];
	} ed[p] = 1;
}
void build() {
	int hh = 0, tt = -1;
	for (int i = 0; i < k; i ++ ) if (son[0][i]) q[ ++ tt] = son[0][i];
	while (hh <= tt) {
		int t = q[hh ++ ]; ed[t] |= ed[fa[t]];
		for (int i = 0; i < k; i ++ ) 
			if (son[t][i]) fa[son[t][i]] = son[fa[t]][i], q[ ++ tt] = son[t][i];
			else son[t][i] = son[fa[t]][i];
	}
}

struct Matrix {
	double w[M][M];
	void cl() { for (int i = 0; i <= idx + 1; i ++ ) for (int j = 0; j <= idx + 1; j ++ ) w[i][j] = 0; }
	Matrix operator * (const Matrix& t) const {
		Matrix c; c.cl();
		for (int i = 0; i <= idx; i ++ ) for (int j = 0; j <= idx; j ++ ) for (int k = 0; k <= idx; k ++ )
			c.w[i][j] += w[i][k] * t.w[k][j];
		return c;
	}
} g, f;

void mian() {
	scanf("%d%d%d", &n, &m, &k);
	for (int i = 1; i <= n; i ++ ) scanf("%s", s), ins(s);
	build(); g.cl(); f.cl();
	for (int i = 0; i <= idx; i ++ ) for (int j = 0; j < k; j ++ ) {
		if (ed[son[i][j]]) g.w[i][0] += 1.0 / k, g.w[i][idx + 1] += 1.0 / k;
		else g.w[i][son[i][j]] += 1.0 / k;
	} idx ++ ; f.w[0][0] = g.w[idx][idx] = 1;
	while (m) {
		if (m & 1) f = f * g;
		m >>= 1; g = g * g;
	}	
	printf("%.8lf\n", f.w[0][idx]); return void();
}
```
