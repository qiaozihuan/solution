注意到是 ICG。直接套 SG 是 $\Theta(n^2)$ 的，考虑优化。

假设我们在计算 $u$ 子树的信息。设 $SG_u$ 表示 $u$ 子树的后继状态的 SG 集合，$sg_u$ 表示 $u$ 的 SG 值。设：

$$
f_u = {\bigoplus_{v \isin son_u}}sg_v
$$

对操作后的情况分讨：

- 如果只删 $u$，后缀有一个 $f_u$。
- 否则，你发现变成了 $u$ 的孩子 SG 集合的子问题：

所以有：

$$
SG_u = \{f_u\}\cup\bigcup_{\substack{v \isin son_u\\s\isin SG_v}}\{f_u \oplus sg_v \oplus s\}
$$

两项分别代表了两个情况，后边的含义是先把除 $v$ 以外的子树的 SG 算上，然后并上 $SG_v$ 中的元素作为一个子局面。

然后把这些操作转到 Trie 上，你需要维护操作：

- 插入值。
- 全局异或。
- 求全局 $\text{mex}$。
- Trie 合并。

Trie 的合并，可以用线段树合并的方式做到均摊 $\Theta(n\log n)$。

所以总时间复杂度也是 $\Theta(n\log n)$ 的。

::::success[代码]
``` cpp line-numbers
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define MSOD

using namespace std;
using ll = long long;

const int N = 1e6 + 5, L = 19;

bool vis[N];
int n, m;
int rt[N];
vector<int> g[N];

struct TRIE {
	int gt;
	struct ND {
		int sz, xr, sn[2];
	} t[N * 20];
	void up(int p) {
		t[p].sz = t[t[p].sn[0]].sz + t[t[p].sn[1]].sz;
		return;
	}
	void down(int p, int dep) {
		if(dep >= 0 && t[p].xr) {
			if((t[p].xr >> dep) & 1) swap(t[p].sn[0], t[p].sn[1]);
			if(t[p].sn[0]) t[t[p].sn[0]].xr ^= t[p].xr;
			if(t[p].sn[1]) t[t[p].sn[1]].xr ^= t[p].xr;
			t[p].xr = 0;
		}
		return;
	}
	void ins(int &p, int d, int dep) {
		if(!p) p = ++ gt, t[p].sn[0] = t[p].sn[1] = t[p].sz = t[p].xr = 0;
		if(dep < 0) return t[p].sz = 1, void();
		down(p, dep);
		ins(t[p].sn[(d >> dep) & 1], d, dep - 1);
		up(p);
		return;
	}
	void mrg(int &p, int q, int dep) {
		if(!p || !q) return p |= q, void();
		if(dep < 0) return t[p].sz |= t[q].sz, void();
		down(p, dep), down(q, dep);
		mrg(t[p].sn[0], t[q].sn[0], dep - 1), mrg(t[p].sn[1], t[q].sn[1], dep - 1);
		up(p);
		return;
	}
	int mex(int p, int dep) {
		if(!p) return 0;
		if(dep < 0) return t[p].sz;//0 or 1
		down(p, dep);
		if(t[t[p].sn[0]].sz == (1 << dep)) return mex(t[p].sn[1], dep - 1) + (1 << dep);
		return mex(t[p].sn[0], dep - 1);
	}
} T;
void dfs(int u) {
	vis[u] = true;
	int s = 0;
	for(auto v : g[u]) {
		if(!vis[v]) {
			dfs(v);
			int sg = T.mex(rt[v], L);
			s ^= sg;
			if(rt[v]) T.t[rt[v]].xr ^= sg;
			T.mrg(rt[u], rt[v], L);
		}
	}
	if(rt[u]) T.t[rt[u]].xr ^= s;
	T.ins(rt[u], s, L);
	return;
}
void TEST() {
	cin>>n>>m;
	T.gt = 0;
	for(int i = 1 ; i <= n ; i ++) g[i].clear(), rt[i] = 0, vis[i] = false;
	for(int i = 0 ; i <= n * 20 ; i ++) T.t[i].sn[0] = T.t[i].sn[1] = T.t[i].sz = T.t[i].xr = 0;
	for(int i = 1 ; i <= m ; i ++) {
		int u, v;
		cin>>u>>v;
		g[u].push_back(v), g[v].push_back(u);
	}
	int ans = 0;
	for(int i = 1 ; i <= n ; i ++) {
		if(!vis[i]) {
			dfs(i);
			ans ^= T.mex(rt[i], L);
		}
	}
	cout<<(ans ? "Alice" : "Bob")<<endl;
	return;
}
signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
