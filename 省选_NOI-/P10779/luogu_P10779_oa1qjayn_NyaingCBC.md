## 思路分析

仙人掌 DP 的一个比较板子的题目。第一次做，写一篇题解。

面对仙人掌的题，我们最基本的思路就是转化成树上问题求解。而很显然仙人掌本质上就是一棵树上面挂了一些边不相交的基环。

先看第一道题：[没有上司的舞会](https://www.luogu.com.cn/problem/P1352)。没错，这就是同一道题，只不过仙人掌上没有环而已。

为什么思考这个问题呢？因为这就是在推最基础的 DP 式子。显然：

$dp_{i,0}=\sum_{s\texttt{ is son of }i}\max(dp_{s,0},dp_{s,1}),dp_{i,1}=1+\sum_{s\texttt{ is son of }i}dp_{s,0}$。

再看第二道题：[城市环路](https://www.luogu.com.cn/problem/P1453)，不过请自己弱化一下，每一个点的人流量都是 $1$。没错，这就是同一道题，只不过仙人掌上有且仅有一个环而已。

那我们想一下面对基环树时的套路呢？先随便选择两个相邻的点，指定他们的状态，然后进行 DP。

现在看回这一道题。现在“树”上有一堆子基环了，我们怎么办？

仙人掌的典型套路：把每一个环拆出来，逐个击破。剩下的非环边正常处理就完了。

所以面对基环树 DP，思考大抵是有点套路的：思考树上怎么做，思考怎么处理基环，套仙人掌找环处理环的板子。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node {
	int p, id;
	node(int pi = 0, int vi = 0) :p(pi), id(vi) {};
};
int n, m, dp[50005][2], cnt, dfn[50005], low[50005]; vector<node>son[50005];
int f[50005], v[50005], fe[50005];
inline void tmin(int& l, int r) { (l > r) && (l = r); }
inline void mkdp(int fp, int p) {
	int v0 = 0, v1 = 0, t0, t1;
	for (int i = p;i != fp;i = f[i])
		t0 = v0 + dp[i][0], t1 = v1 + dp[i][1],
		v0 = max(t0, t1), v1 = t0;
	//选自己就选不了前一个，不选自己就任意选
	dp[fp][0] += v0; v0 = 0; v1 = -1e9;
	//只要选上一个贡献够小，就一定没人会选上一个
	for (int i = p;i != fp;i = f[i])
		t0 = v0 + dp[i][0], t1 = v1 + dp[i][1],
		v0 = max(t0, t1), v1 = t0;
	dp[fp][1] += v1;
}
inline void tarjan(int p, int id) {
	dfn[p] = low[p] = ++cnt; dp[p][1] = 1;
	for (const node& sp : son[p])
		if (!dfn[sp.p]) {
			f[sp.p] = p; fe[sp.p] = sp.id;
			tarjan(sp.p, sp.id), tmin(low[p], low[sp.p]);
			if (low[sp.p] > dfn[p])
				dp[p][0] += max(dp[sp.p][0], dp[sp.p][1]),
				dp[p][1] += dp[sp.p][0]; //非环边正常处理
		}
		else if (id != sp.id) tmin(low[p], dfn[sp.p]); //严禁当场返祖
	for (const node& sp : son[p])
		if (dfn[p] < dfn[sp.p] && fe[sp.p] != sp.id)
			mkdp(p, sp.p); //找到一个底下的环
}
signed main() {
	ios::sync_with_stdio(0);
	cin >> n >> m;
	for (int i = 1, l, r;i <= m;++i)
		cin >> l >> r,
		son[l].emplace_back(r, i),
		son[r].emplace_back(l, i);
	tarjan(1, 0); cout << max(dp[1][0], dp[1][1]) << endl;
}
```
