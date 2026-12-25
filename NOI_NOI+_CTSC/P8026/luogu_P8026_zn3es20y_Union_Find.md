首先注意到的是，这题考查的是无向图连通性，考虑并查集。

我们知道，若 $(u,v)$ 满足在每一张图中都联通当且仅当 $\forall k \in [1,d],find(u,k)=find(v,k)$，这里的 $find(u,k)$ 表示在第 $k$ 张图中 $u$ 的并查集的根，和下面的代码一样。

但是这样子的问题就在于我们如何判断呢？考虑到判断每一位都相同，可以 hash。类似于字符串 hash，我们进行加边操作的时候，相当于修改了若干个点的根。我们可以直接修改这些点的祖先，然后 hash 配合 STL 的 map 解决问题（代码中因为 map 常数过大而换成了 unordered_map）。

但是这样子被修改的点就会很多。我们会有两种想法。第一种，使用数据结构维护，但是这题里面因为用的是并查集，我们不好进行推平等操作，所以放弃。

第二种就是启发式合并。因为我们需要涉及的点数最少，所以我们可以启发式合并。

> 并查集的启发式合并虽然与按秩合并类似，但是用的是两种东西。因为并查集需要的是最大深度最小，按秩合并的**秩**一般是最大深度。而这题我们需要点数最少，我们启发式合并用的就应该是子树大小。

这样子单次修改涉及的点数大约只有 $O(\log n)$ 级别。

然后，你写完代码交上去，全 T 了。

为什么呢？我们考虑如何卡掉上述做法。我们可以先用 $O(n)$ 次把一张图中所有点连起来，然后疯狂连一些已经在同一个连通块的点。这样子我们单次修改虽然没有实际意义，但是每次都是 $O(n)$ 的，轻松 T 飞。

我们加上特判，如果连接的两个点在同一个连通块内就直接输出，不修改。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned ll
#define il inline
#define N 5005
#define D 205
#define calc(x) ((x) * (x))
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
ll d = rd(), n = rd(), m = rd(), u, v, k, fa[N][D], sz[N][D], w[D], ans;
ull hsh[N];
unordered_map <ull, ll> tp;
char s[N][D];
vector <ll> e[N][D];
il ll find(ll x, ll k){return fa[x][k] == x ? x : find(fa[x][k], k);}
void ch(ll u, ll k, ll p, ll s){
	ans -= calc(tp[hsh[u]]), tp[hsh[u]]--, ans += calc(tp[hsh[u]]);
	hsh[u] -= w[k] * s, hsh[u] += w[k] * p;
	ans -= calc(tp[hsh[u]]), tp[hsh[u]]++, ans += calc(tp[hsh[u]]);
	for (int v : e[u][k]) ch(v, k, p, s);
}
int main(){
	srand(time(0));
	for (int i = 1; i <= n; i++) for (int j = 1; j <= d; j++) fa[i][j] = i, sz[i][j] = 1;
	for (int i = 1; i <= d; i++) w[i] = rand();
	for (int i = 1; i <= n; i++) for (int j = 1; j <= d; j++) hsh[i] += w[j] * i;
	for (int i = 1; i <= n; i++) tp[hsh[i]]++, ans++;
	while (m--){
		u = rd(), v = rd(), k = rd();
		u = find(u, k), v = find(v, k);
		if (u == v){
			printf ("%lld\n", ans);
			continue;
		}
		if (sz[u][k] > sz[v][k]) swap(u, v);
		ch(u, k, v, u), fa[u][k] = v, sz[v][k] += sz[u][k], e[v][k].push_back(u);
		printf ("%lld\n", ans);
	}
	return 0;
}

```
