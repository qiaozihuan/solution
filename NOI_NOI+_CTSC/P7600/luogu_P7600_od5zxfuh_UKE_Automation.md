### CF1119F Niyaz and Small Degrees / P7600 [APIO2021] 封闭道路

[$\text{CF Link}$](https://codeforces.com/problemset/problem/1119/F)，[$\text{Luogu Link}$](https://www.luogu.com.cn/problem/P7600)

首先先来看对于单独的固定的 $x$ 如何求答案，显然考虑树形 dp，设 $dp(i,0/1)$ 表示钦定点 $i$ 与父亲的连边不删除或删除时，让 $i$ 子树内合法的最小代价。转移是比较好想的，对于一个儿子 $v$，有两种决策：该边不删除，代价为 $dp(v,0)$；该边删除，代价为 $dp(v,1)+w$。为了让 $i$ 也满足条件，显然删除的边的数量至少有 $deg_i-x$，但是对于每个儿子只取最优解并不一定能满足这个要求。因此对于所有取到不删除的点，把代价之差 $dp(v,1)+w-dp(v,0)$ 扔到一个堆里，然后取最小的加到答案中即可。

这样做单次复杂度为 $O(n^2\log n)$，无法通过。考虑进一步观察性质，容易发现对于一个 $x$，$deg_i\le x$ 的点是完全不用重新 dp 的，称这样的点为无用点。将无用点从树中删去后就形成了若干连通块，每次只需要对连通块 dp 即可。此时再看复杂度，对于一个点 $i$，它会被处理 $deg_i$ 次，所以总复杂度是 $O(\sum deg_i)=O(n)$ 的，那么这个做法是有前途的。

考虑对于以有用点为根进行 dp，然后将无用点视为一个叶子节点，此时这个节点不删除的代价为 $0$，删除的代价就是边权 $w$。按道理来讲此时直接按照上述过程实现就行了，不过实际上不然。因为我们复杂度的正确性是建立在每一次只遍历有用点的基础上的，如果每次还要把无用点扔进堆复杂度是不正确的。

解决方法实际上也比较容易，无用点的贡献一定是不变的，所以对于每个点，其堆中含有的无用点贡献也是不变的。那么我们只需要在一个点变为无用点时向其周围的有用点的堆中加入贡献即可；同时对于每个点，如果把堆中无用点的贡献删掉了，我们也要重新加回来。这个用 `set` 实现会方便一点，或者用两个堆拼成可删堆实现，复杂度还是 $O(n\log n)$ 的。

但是还有最后一个问题：如果我们每一次把 `set` 中最小的 $deg_i-x$ 个暴力删除求和的话复杂度还是不对，会退化成 $O(\sum deg_i^2)$。考虑我们实际上是对 `set` 中一段前缀求和，可以转化为用总和减去一段后缀的和。而求后缀就给了我们操作空间；在最开始的时候，集合中应该只有无用点，我们先把它的大小压到 $deg_i-x$ 以内，然后加入有用点，此时要删到只剩 $deg_i-x$ 个点最多只用有用点个数步。这样的话这一部分的复杂度也变成了有用点的个数之和，总复杂度就是 $O(n\log n)$ 的了。

```cpp
#include <bits/stdc++.h>
#define il inline
#define int long long

using namespace std;

const int Maxn = 2.5e5 + 5;
const int Inf = 2e9;

int n;
#define pii pair<int, int>
#define mk make_pair
#define fi first
#define se second
vector <pii> V[Maxn];
int deg[Maxn];
void add(int u, int v, int w) {
	deg[u]++, deg[v]++;
	V[u].push_back(mk(v, w)), V[v].push_back(mk(u, w));
}
int id[Maxn];

multiset <int> s[Maxn];
int f[Maxn][2], sum[Maxn]; 
int vis[Maxn];
void del(int x) {
	for(auto p : V[x]) {
		int to = p.fi, w = p.se;
		s[to].insert(w); sum[to] += w;
	}
}

vector <int> dl, is;
void dfs(int x, int fth, int lim) {
	int tar = deg[x] - lim; int res = 0;
	for(auto p : V[x]) {
		int to = p.fi;
		if(to == fth) continue;
		if(deg[to] <= lim) break;
		dfs(to, x, lim);
	}
	while(s[x].size() > tar) sum[x] -= *(--s[x].end()), s[x].erase(--s[x].end());
	res = sum[x]; vis[x] = 1;
	dl.clear(), is.clear();
	for(auto p : V[x]) {
		int to = p.fi, w = p.se;
		if(to == fth) continue;
		if(deg[to] <= lim) break;
		int v1 = f[to][1] + w, v2 = f[to][0];
		res += v1;
		if(v1 <= v2) tar--;
		else s[x].insert(v1 - v2), is.push_back(v1 - v2);
	}
	while(s[x].size() && (signed)s[x].size() > tar) {
		auto it = --s[x].end();
		dl.push_back(*it), res -= *it, s[x].erase(it); 
	}
	f[x][0] = res;
	while(s[x].size() && (signed)s[x].size() >= tar) {
		auto it = --s[x].end();
		dl.push_back(*it), res -= *it, s[x].erase(it); 
	}
	f[x][1] = res;
	for(auto i : dl) s[x].insert(i);
	for(auto i : is) s[x].erase(s[x].find(i));
}

vector <int> ret;
std::vector<long long> minimum_closure_costs(signed n, std::vector<signed> u, std::vector<signed> v, std::vector<signed> w) {
    int sum = 0;
	for(int i = 1; i < n; i++) {
		add(u[i - 1] + 1, v[i - 1] + 1, w[i - 1]); sum += w[i - 1];
	}
	for(int i = 1; i <= n; i++) id[i] = i, sort(V[i].begin(), V[i].end(), [](pii x, pii y){return deg[x.fi] > deg[y.fi];});
	sort(id + 1, id + n + 1, [](int x, int y){return deg[x] < deg[y];}); int pos = 1;
	ret.push_back(sum);
	for(int i = 1; i < n; i++) {
		while(pos <= n && deg[id[pos]] <= i) del(id[pos]), pos++;
		int ans = 0;
		for(int j = pos; j <= n; j++) {
			int x = id[j];
			if(!vis[x]) {
				dfs(x, 0, i), ans += f[x][0];
			}
		}
		ret.push_back(ans);
		for(int j = pos; j <= n; j++) vis[id[j]] = 0;
	}	
	return ret;
}
```
