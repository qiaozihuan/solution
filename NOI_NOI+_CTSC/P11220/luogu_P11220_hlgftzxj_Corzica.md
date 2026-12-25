“完美”序列实际上描述了由 4 种变换组成的变换序列。我们把每一种可能的变换都连上边，这样的边总共有 $O(n)$ 条。

如果您像我一样想考虑把数字滚动的这种变换的性质就错了，本题实际上可以任意给若干条边。

正确的做法是把这个图直接建圆方树，我们在圆方树上考虑对于一个点的答案。

我们发现：一个三元组 $(a,b,c)$ 合法，当且仅当以 $c$ 为根时，$\operatorname{lca}(a,b)$ 是一个圆点。也就是 $c$ 到 $a,b$ 组成的路径上的第一个点是圆点。

考虑证明该结论，充分性显然。考虑必要性，如果我们进入了一个方点，我们取出 $a,b$ 在这个点双内的两条不交的路径。如果我们想让这两条路径都有恰好一个点被经过，那么就会使得这两个被经过的点中间存在一条路径，只需要改走中间那一个路径就能存在 $2$ 个交点，不满足题意。

知道这个结论之后，我们可以对每一个圆点维护以当前点为 lca 的点对个数。当询问一个点的时候，其子树内的答案不变，仅有以其祖先为 lca 的答案改变。

注意到以 $0$ 为根的时候所有点深度小于等于 $\log_3n$，直接在每个点向上跳即可。

时间复杂度 $O(n\log_3n)$。

代码:

```cpp
#include <bits/stdc++.h>
using namespace std;
int  cnt, ccnt, dfn[600005], low[600005],  fa[600005];
vector<int> to[600005], son[600005];
long long sum[600005], ssum[600005], sums[600005];
int n, m;
stack<int> s;
inline int zhuan(int p) {
	int cnt = 1;
	while (cnt <= p) cnt *= 3;
	cnt /= 3;
	return cnt * (p % 3) + p / 3;
}
inline void tarjan(int p) {
	dfn[p] = low[p] = ++cnt;
	s.push(p);
	for (int i : to[p]) {
		if (!dfn[i]) {
			tarjan(i);
			low[p] = min(low[p], low[i]);
			++ccnt;
			if (low[i] == dfn[p]) {
				int op;
				s.push(-1);
				while (s.top() != p) {
					s.pop();
					op = s.top();
					son[ccnt].push_back(op), son[op].push_back(ccnt);
				}
			}
		} else {
			low[p] = min(low[p], dfn[i]);
		}
	}
}
struct node {
	long long sum, cnt;
	inline node() {
		sum = cnt = 0;
	}
	inline void add(int siz) {
		cnt = cnt + sum * siz;
		sum += siz;
	}
	inline void del(int siz) {
		sum -= siz;
		cnt = cnt - sum * siz;
	}
} f[600005];
inline void dfs(int p, int q) {
	fa[p] = q;
	f[p].add((p <= n));
	for (int i : son[p]) {
		if (i != q) {
			dfs(i, p);
			f[p].add(f[i].sum);
			ssum[p] += ssum[i];
			sums[p] += ssum[i];
		}
	}
	if (p <= n) ssum[p] += f[p].cnt;
}
inline long long getans(int p, int flg, long long w) {
	if (p == -1) return 0;
	if (!flg) {
		return ssum[p] + getans(fa[p], 1, p) + f[p].sum * (n + 1 - f[p].sum);
	} else {
		node ops = f[p];
		ops.add(n + 1 - f[p].sum);
		ops.del(f[w].sum);
		long long cnt = 0;
		if (p <= n) cnt = ops.cnt;
		return getans(fa[p], 1, p) + cnt + sums[p] - ssum[w];
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 0; i <= n; i++) {
		if (i != 0 && i * 3 <= n) {
			to[i].push_back(i * 3), to[i * 3].push_back(i);
		}
		if (i * 3 + 1 <= n) {
			to[i].push_back(i * 3 + 1), to[i * 3 + 1].push_back(i);
		}
		if (i * 3 + 2 <= n) {
			to[i].push_back(i * 3 + 2), to[i * 3 + 2].push_back(i);
		}
		if (i % 3 != 0) {
			int op = zhuan(i);
			if (op <= n && op != i) {
				if (zhuan(op) == i) {
					if (i < op) {
						to[i].push_back(op), to[op].push_back(i);
					}
				} else {
					to[i].push_back(op), to[op].push_back(i);
				}
			}
		}
	}
	cnt = 0;
	ccnt = n;
	for (int i = 0; i <= n; i++) {
		if (!dfn[i]) {
			tarjan(i);
			s.pop();
		}
	}
	dfs(0, -1);
	for (int i = 0; i <= cnt; i++) {
		cout << getans(i, 0, 0) * 2 << '\n';
	}
}
```
