小清新淀粉质。

其实看到路径长度在 $[L,R]$ 之间就可以往点分治上靠了。然后最主要的问题就是你怎么合并两条路径。

对于一条经过边最大值为 $w$，长度为 $len$ 的路径，考虑有哪些其他路径能与它合并，设我们选的与它合并的路径，最大值为 $w'$，长度为 $len'$，那么显然：

- 对于 $w' \le w$，合并后新路径最值为 $w$；反之为 $w'$
- $L - len \le len' \le R - len$

第二个限制就是一个区间查嘛，然后第一个的话为了不重复计算贡献，你干脆钦定只有 $w' \le w$ 才进行计算，这样每条路径就只会被算一次，最后答案再乘 $2$ 即可。那这个你直接对于 $w$ 从小到大排序，树状数组维护一下即可。

然后你此时计算的总贡献显然是偏大的，因为两条路径可能来自一棵子树，那容斥一下即可。

## AC Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int , int>
#define lowbit(x) (x & (-x))
using namespace std ;
const int MAXN = 1e5 + 7 ;
const int INF = 1e12 + 7 ;
int n , L , R ;
vector<pii> dir[MAXN] ;

struct BIT {
	int tr[MAXN] ;
	
	void Add(int u , int num) {
		u ++ ; 
		while (u <= n + 1) {
			tr[u] += num ;
			u += lowbit(u) ;
		}
		return ;
	}
	
	int Query(int u) {
		u ++ ;
		int ans = 0 ;
		while (u > 0) {
			ans += tr[u] ;
			u -= lowbit(u) ;
		}
		return ans ;
	}
}h;

bool vis[MAXN] ;
int sz[MAXN] , mxsz[MAXN] , all , rt ;
void GetRoot(int u , int fa) {
	sz[u] = 1 ;
	mxsz[u] = 0 ;
	for (auto e : dir[u]) {
		int v = e.first ;
		if (v == fa or vis[v])	continue ;
		GetRoot(v , u) ;
		sz[u] += sz[v] ;
		mxsz[u] = max(mxsz[u] , sz[v]) ;
	}
	
	mxsz[u] = max(mxsz[u] , all - sz[u]) ;
	if (mxsz[u] < mxsz[rt]) {
		rt = u ;
	}
	return ;
}

vector<pii> f ;

void dfs2(int u , int fa , int val , int len) {
	if (len <= R)
		f.push_back({val , len}) ;
	sz[u] = 1 ;
	
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		if (v == fa or vis[v])	continue ;
		dfs2(v , u , max(val , w) , len + 1) ;
		sz[u] += sz[v] ;
	}
	return ;
}

int ans = 0 ;
void dfs1(int u) {
	vis[u] = 1 ;
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		if (vis[v])	continue ;
		dfs2(v , u , w , 1) ;
	}
	
	sort (f.begin() , f.end() , [](pii i , pii j) -> bool {
		return i.first < j.first ;
	}) ;
	
	h.Add(0 , 1) ;
	
	for (auto p : f) {
		int val = p.first , len = p.second ;
		ans += val * (h.Query(R - len) - (L - len - 1 < 0 ? 0 : h.Query(L - len - 1))) ;
		h.Add(len , 1) ;
	} 
	
	for (auto p : f) {
		int len = p.second ;
		h.Add(len , -1) ;
	}
	
	h.Add(0 , -1) ;
	
	f.clear() ;
	
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		if (vis[v])	continue ;
		dfs2(v , u , w , 1) ;
		
		sort (f.begin() , f.end() , [](pii i , pii j) -> bool {
			return i.first < j.first ;
		}) ;
		
		for (auto p : f) {
			int val = p.first , len = p.second ;
			ans -= val * (h.Query(R - len) - (L - len - 1 < 0 ? 0 : h.Query(L - len - 1))) ;
			h.Add(len , 1) ;
		} 
		
		for (auto p : f) {
			int len = p.second ;
			h.Add(len , -1) ;
		}
		
		f.clear() ;
	}
	
	for (auto e : dir[u]) {
		int v = e.first ;
		if (vis[v])	continue ;
		rt = 0 ;
		all = sz[v] ;
		GetRoot(v , u) ;
		dfs1(rt) ;
	}
}

signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	cin >> n >> L >> R ;
	for (int i = 1 ; i < n ; i ++) {
		int u , v , w ;
		cin >> u >> v >> w ;
		dir[u].push_back({v , w}) ;
		dir[v].push_back({u , w}) ;
	}
	
	all = n ;
	rt = 0 ;
	mxsz[0] = INF ;
	
	GetRoot(1 , 0) ;
	
	dfs1(rt) ;
	
	cout << ans * 2 ;
	
	return 0 ; 
}
```
