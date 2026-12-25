## 思路分析

思考方式可以参见我的[这篇题解](https://www.luogu.com.cn/article/oa1qjayn)。这里主要讲一下这道题特定的对环处理方式。

我们注意到，对于一个环，我们需要快速的求出 $md_i+md_j+dis_{i,j}$，其中 $md_p$ 表示以 $p$ 为根的子树中与 $p$ 距离最远的点的距离，$dis_{i,j}$ 表示 $i,j$ 在环上的最小距离。

我们先假定环上的点的编号依次为 $1,2,\dots,n,i<j$，那么 $md_i+md_j+dis_{i,j}=md_i+md_j-\min(j-i,n-(j-i))$。

如果我们还能保证 $\min(j-i,n-(j-i))$，也就是 $j-i\le\frac{n}{2}$，那么上式可以简化为 $(md_j+j)+(md_i-i)$。

如果我们枚举 $j$，那么 $md_j+j$ 是相对固定的，因此我们要求出在合法范围内的 $j$ 的 $\min md_j-j$。显然这个可以单调队列。

对于一个环，可以暴力合并到根节点上，对于非环点，我们先统计过这个点的最大值，再进行合并。

思路口胡完毕，代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node {
	int p, id;
	node(int pi = 0, int vi = 0) :p(pi), id(vi) {};
};
int n, m, cnt, dfn[50005], low[50005]; vector<node>son[50005];
int f[50005], md[50005], fe[50005], d[100005], cn, ans;
inline void tmin(int& l, int r) { (l > r) && (l = r); }
inline void tmax(int& l, int r) { (l < r) && (l = r); }
inline void mkmd(int fp, int p) {
	cn = 0; deque<int>dq;
	for (int i = p;i != f[fp];i = f[i]) d[++cn] = md[i];
	for (int i = 1;i <= cn;++i) d[i + cn] = d[i];
	for (int i = 1;i <= cn << 1;++i) {
		if (dq.size() && i - dq.front() > cn >> 1) dq.pop_front();
		if (dq.size()) tmax(ans, d[i] + d[dq.front()] + i - dq.front());
		while (dq.size() && d[i] - i >= d[dq.back()] - dq.back()) dq.pop_back();
		dq.emplace_back(i);
	}
	for (int i = 1;i <= cn;++i)
		tmax(md[fp], d[i] + min(i, cn - i));
}
inline void tarjan(int p, int id) {
	dfn[p] = low[p] = ++cnt;
	for (const node& sp : son[p])
		if (!dfn[sp.p]) {
			f[sp.p] = p; fe[sp.p] = sp.id;
			tarjan(sp.p, sp.id), tmin(low[p], low[sp.p]);
			if (low[sp.p] > dfn[p])
				tmax(ans, md[p] + md[sp.p] + 1),
				tmax(md[p], md[sp.p] + 1);
		}
		else if (id != sp.id) tmin(low[p], dfn[sp.p]);
	for (const node& sp : son[p])
		if (dfn[p] < dfn[sp.p] && fe[sp.p] != sp.id)
			mkmd(p, sp.p);
}
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> m; int ecc = 0;
	for (int i = 1, a, b, c;i <= m;++i)
		for (cin >> a >> b;--a;)
			cin >> c, swap(b, c), ++ecc,
			son[b].emplace_back(c, ecc),
			son[c].emplace_back(b, ecc);
	tarjan(1, 0); cout << ans << endl;
}
```
