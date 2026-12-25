板子题。

首先把图反过来，那么对于每一个 $s$ 的点可以算出其到每一个点的最短路。这部分时间复杂度 $O(s(n+m)\log(n+m))$。

然后显然答案有单调性，考虑二分。于是现在变成了二分图最大匹配存在性问题。

根据 Hall 定理，存在最大匹配当且仅当左半边任意的 $S$ 与其在右半边能到达的集合 $N(S)$，满足 $|S|\le |N(S)|$

我们对于左半边的点的任意集合 $S$ 需要算出 $N(S)$ 并比较大小。由于左半边点大小为 $n$，而右半边点集大小为 $s$，其中 $s\le 18$，所以我们可以枚举 $N(S)$ 并计算哪些 $S$ 能到 $N(S)$。发现这个东西直接高位前缀和一下就行了。于是这部分带上二分的时间复杂度就是 $O((ns+s2^s)\log V)$ 的时间复杂度，其中 $V$ 是最短路长度最大值。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define M 19
#define int long long
#define gc (p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
using namespace std;
char buf[100000], * p1, * p2;
inline int rd()
{
	static int x; static unsigned char c; x = 0;
a:  c = gc; if (c < '0' || c > '9') goto a;
b:  x = (x << 1) + (x << 3) + (c & 0xf), c = gc; if (c >= '0' && c <= '9') goto b;
	return x;
}
int n, m;
int p[N];
int s;
int t[M], c[M];
vector<pair<int, int>> nxt[N];
int val[M][N];
int dis[N];
bool vis[N];
int sum[1 << M];
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> q;
void dijk(int p)
{
	memset(dis, 0x3f, sizeof dis);
	memset(vis, 0, sizeof vis);
	dis[t[p]] = 0;
	q.emplace(0, t[p]);
	while (!q.empty())
	{
		int u = q.top().second; q.pop();
		if (vis[u]) continue; vis[u] = 1;
		for (auto [v, w] : nxt[u])
			if (dis[v] > dis[u] + w)
				dis[v] = dis[u] + w, q.emplace(dis[v], v);
	}
	for (int i = 1; i <= n; i++) val[p][i] = dis[i];
	for (int i = (1 << p); i < (1 << s); i = (i + 1) | (1 << p)) sum[i] += c[p];
}
int a[1 << M];
inline bool chk(int k)
{
	memset(a, 0, sizeof a);
	for (int i = 1; i <= n; i++)
	{
		int st = 0;
		for (int j = 0; j < s; j++) if (val[j][i] <= k) st |= (1 << j);
		a[st] += p[i];
	}
	for (int i = 1; i < (1 << s); i <<= 1)
		for (int j = 0; j < (1 << s); j += (i << 1))
			for (int k = 0; k < i; k++)
				a[i + j + k] += a[j + k];
	for (int i = 0; i < (1 << s); i++) if (a[i] > sum[i]) return 0;
	return 1;
}
signed main()
{
	n = rd(), m = rd(), s = rd();
	for (int i = 1; i <= n; i++) p[i] = rd();
	static int u, v, w;
	for (int i = 1; i <= m; i++) u = rd(), v = rd(), w = rd(), nxt[v].emplace_back(u, w);
	for (int i = 0; i < s; i++) t[i] = rd(), c[i] = rd(), dijk(i);
	int l = 0, r = 1e14, ans = -1;
	while (l <= r)
	{
		int mid = (l + r) >> 1;
		if (chk(mid)) r = mid - 1, ans = mid;
		else l = mid + 1;
	}
	fprintf(stdout, "%lld\n", ans);
	return 0;
}
```
