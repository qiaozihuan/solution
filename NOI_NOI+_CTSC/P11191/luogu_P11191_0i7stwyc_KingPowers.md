个人感觉这题比 T2 简单，可能是 DS 学傻了。

下文中认为 $n,m,k,q$ 都同级，不做过细的区分。

看到这题第一感觉肯定是考虑离线扫描线，也就是枚举右端点 $r$，然后增量地维护出每个 $l$ 对应的答案。对于每个 $i$，如果我们能够求出一个最大的 $j<i$，满足按顺序执行 $[j,i]$ 这个区间之后 $a_i$ 的剧团能够演出，那么扫到 $r=i$ 时令 $l\in[1,p_i]$ 的答案加 $1$，并撤销上一个 $a_r$ 出现位置的贡献即可。

所以我们就要想如何求出每个 $p_i$。我们考虑按顺序遍历 $i$，对于当前的 $a_i$，遍历它在原图的后继点，并找到这些后继当前出现的最靠后的位置 $j$，令 $p_i$ 和 $p_j$ 取 $\max$ 即可。特别地，如果 $a_i$ 的后继中存在 $1$ 号点，则 $p_i=i$。

但是这么做有问题，不难发现这样复杂度是 $O(\sum deg_{a_i})$ 的，其中 $deg_i$ 表示图上 $i$ 号点的出度，最坏情况下可以卡到平方。但是注意到每个点的出度之和为定值 $m$，且本题存在保证度数的部分分，容易想到对度数根号分治。

对于当前的 $a_i$，如果 $a_i$ 的出度不超过 $\sqrt n$，则使用上面的暴力。对于 $a_i$ 出度大于 $\sqrt n$ 的情况，由于图上这种点不会超过根号个，我们每求出一个 $p_i$ 都尝试对这根号个出度大的点更新即可。这两部分的总复杂度都是 $O(n\sqrt n)$。

求出所有的 $p_i$ 后，就可以直接扫描线了，需要支持区间加单点查询，树状数组或线段树维护即可。

我为啥写了线段树来着。

最后的总复杂度为 $O(n\sqrt n+q\log n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define deb(x) cerr << #x"=" << x << '\n';
using namespace std;
using pii = array<int, 2>;
const int N = 2e6 + 5, B = 500;
int cid, n, m, k, q, a[N];
int deg[N], lst[N], pos[N], cur[N], ans[N];
bool tag[N];
vector<int> e[N], pre[N];
vector<pii> vec[N];
struct sgt{
	int sum[N], tag[N];
	#define ls now << 1
	#define rs now << 1 | 1
	void add(int now, int l, int r, int w){
		sum[now] += (r - l + 1) * w;
		tag[now] += w;
	}
	void pushdown(int now, int l, int r){
		if(!tag[now]) return;
		int mid = (l + r) >> 1;
		add(ls, l, mid, tag[now]);
		add(rs, mid + 1, r, tag[now]);
		tag[now] = 0;
	}
	void modify(int x, int y, int w, int l, int r, int now){
		if(x <= l && r <= y) return add(now, l, r, w);
		pushdown(now, l, r); int mid = (l + r) >> 1;
		if(x <= mid) modify(x, y, w, l, mid, ls);
		if(y > mid) modify(x, y, w, mid + 1, r, rs);
		sum[now] = sum[ls] + sum[rs];
	}
	int query(int p, int l, int r, int now){
		if(l == r) return sum[now];
		pushdown(now, l, r); int mid = (l + r) >> 1;
		if(p <= mid) return query(p, l, mid, ls);
		return query(p, mid + 1, r, rs);
	}
	#undef ls
	#undef rs
}sgt;
void get_pre(){
	For(i, 1, k){
		int u = a[i];
		if(tag[u]) pos[i] = i;
		else if(deg[u] <= B){
			for(int v : e[u]){
				if(!lst[v]) continue;
				pos[i] = max(pos[i], pos[lst[v]]);
			}
		}
		else pos[i] = cur[u];
		lst[u] = i;
		if(pos[i]) for(int v : pre[u]) cur[v] = max(cur[v], pos[i]);
	}
}
signed main(){
	cin >> cid;
	cin >> n >> m >> k >> q;
	For(i, 1, m){
		int u, v; cin >> u >> v;
		e[u].emplace_back(v); deg[u]++;
		if(v == 1) tag[u] = 1;
	}
	For(i, 1, n) if(deg[i] > B)
		for(int j : e[i]) pre[j].push_back(i);
	For(i, 1, k) cin >> a[i];
	For(i, 1, q){
		int l, r; cin >> l >> r;
		vec[r].push_back({l, i});
	} get_pre();
	memset(lst, 0, sizeof lst);
	For(i, 1, k){
		int u = a[i];
		if(pos[i]){
			sgt.modify(1, pos[i], 1, 1, k, 1);
			if(lst[u] && pos[lst[u]]) sgt.modify(1, pos[lst[u]], -1, 1, k, 1);
		}
		lst[u] = i;
		for(auto [j, id] : vec[i]) ans[id] = n - 1 - sgt.query(j, 1, k, 1);
	}
	For(i, 1, q) cout << ans[i] << '\n';
	return 0;
}
```
