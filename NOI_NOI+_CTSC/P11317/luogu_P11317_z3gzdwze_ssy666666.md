水一发题解。

先把边权下放到点上。

首先有一个贪心的结论，就是你考虑按边权长剖，然后贪心的选前 $k$ 大。

简单证一下，考虑有一条链是当前能选的最长的链，如果这上面的点你有一些没选，那你调整一下选上这条链显然不劣。

因此，对于固定根节点就有了一个做法。

那这个题肯定要考虑换根对吧。考虑将根节点从 $u$ 转换到 $v$ 发生的变化。以样例为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/brpudmk7.png)

这是根节点为 $1$ 号节点的剖分，把根换到 $2$：

![](https://cdn.luogu.com.cn/upload/image_hosting/suiy50j3.png)

可以看出，只有两条链发生了变化，其余链都不会变。那具体的，是哪两条链呢？

由图可以看出，设 $u \rightarrow v$ 的边权为 $w$，则 $v$ 所在链的长度会减少 $w$，$u$ 的所有儿子和以 $1$ 为根的树种的父亲中，最长的那一条链长度会加上 $w$。开两个 multiset 动态维护前 $k$ 大即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int , int>
using namespace std ;
const int MAXN = 1e5 + 7 ;
int ans[MAXN] ;
int n , k ;
vector<pii> dir[MAXN] ;
int dep[MAXN] ;
int mxd[MAXN] ;
int hson[MAXN] ;
int hw[MAXN] ;
int fa[MAXN] ;

multiset<int> r , p ;
int sum = 0 ;
void dfs1(int u , int f , int d) {
	dep[u] = d ;
	mxd[u] = d ;
	fa[u] = f ;
	hson[u] = 0 ;
	
	if (f) {
		dir[u].erase(find(dir[u].begin() , dir[u].end() , (pii){f , dep[u] - dep[f]})) ;
	}
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		if (v == f)	continue ;
		dfs1(v , u , d + w) ;
		mxd[u] = max(mxd[u] , mxd[v]) ;
		if (mxd[v] > mxd[hson[u]]) {
			hson[u] = v ;
			hw[u] = w ;
		}
	}
	
	return ;
}

int len[MAXN] ;

void Update() {
	int u = *r.begin() , v = *p.rbegin() ;
	if (u < v) {
		r.erase(r.find(u)) ;
		p.erase(p.find(v)) ;
		r.insert(v) ;
		p.insert(u) ;
		sum -= u ;
		sum += v ;
	}
}

void dfs2(int u , int f , int top , int faw) {
	if (!hson[u]) {
		len[u] = faw ;
		if (r.size() < k) {
			r.insert(dep[u] - dep[fa[top]]) ;
			sum += dep[u] - dep[fa[top]] ;
		}
		else {
			p.insert(dep[u] - dep[fa[top]]) ;
			Update() ;
		}
		
		return ;
	}
	else {
		dfs2(hson[u] , u , top , hw[u]) ;
		len[u] = len[hson[u]] + faw ;
	}
	
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		if (v == f or v == hson[u])	continue ;
		dfs2(v , u , v , w) ;
	}
	
	return ;
}

void Change(int lst , int now) {
	if (lst < *r.begin()) {
		p.erase(p.find(lst)) ;
		p.insert(now) ;
		Update() ; 
	}
	else {
		r.erase(r.find(lst)) ;
		sum -= lst ;
		p.insert(now) ;
		r.insert(*p.rbegin()) ;
		sum += *p.rbegin() ;
		p.erase(p.find(*p.rbegin())) ;
	}
}

int pre[MAXN] , suf[MAXN] ;
void dfs3(int u , int f) {
	ans[u] = sum ;
	
	int mx = 0 ;
	int lst = 0 ;
	for (auto e : dir[u]) {
		int v = e.first , w = e.second ;
		pre[v] = max(pre[lst] , len[v]) ;
		lst = v ;
	}
	
	lst = 0 ;
	for (int i = dir[u].size() - 1 ; i >= 0 ; i --) {
		auto e = dir[u][i] ;
		int v = e.first , w = e.second ;
		suf[v] = max(suf[lst] , len[v]) ;
		lst = v ;
	}
	
	int g = len[u] ;
	for (int i = 0 ; i < dir[u].size() ; i ++) {
		auto e = dir[u][i] ;
		int v = e.first , w = e.second ;
		
		int Del = dep[v] - dep[u] ;
		
		int now = len[v] - Del ; 
		int lst = len[v] ;
		Change(lst , now) ;
		
		int mx = len[f] ;
		if (i != 0) {
			mx = max(mx , pre[dir[u][i - 1].first]) ;
		}
		if (i != dir[u].size() - 1) {
			mx = max(mx , suf[dir[u][i + 1].first]) ;
		}
		
		Change(mx , mx + Del) ;
		
		len[u] = mx + Del ;
		
		dfs3(v , u) ;
		
		Change(now , lst) ;
		Change(mx + Del , mx) ;
		len[u] = g ;
	}
}

signed main() {
	freopen("build.in" , "r" , stdin) ;
	freopen("build.out" , "w" , stdout) ;

	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	cin >> n >> k ;
	for (int i = 1 ; i < n ; i ++) {
		int u , v , w ;
		cin >> u >> v >> w ;
		dir[u].push_back({v , w}) ;
		dir[v].push_back({u , w}) ;
	}
	
	k = min(k , n - 1) ;
	
	for (int i = 1 ; i <= k ; i ++) {
		r.insert(0) ;
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		p.insert(0) ;
	}
	
	dfs1(1 , 0 , 0) ;
	dfs2(1 , 0 , 1 , 0) ;
	dfs3(1 , 0) ;
	
	for (int i = 1 ; i <= n ; i ++) {
		cout << ans[i] << "\n" ;
	}
	
	return 0 ;
}
```
