## 前置知识

最小割最大流定理，即最小割等于最大流。

简单证一下。考虑一条路径的最大流等于这条路径上最大流量最小的那条边，割掉那条边一定为最小割。

## 解题思路

由于南南和强强的房子需要有墙间隔，所以我们考虑先不考虑这个条件，即全选，接着考虑这个条件的影响。

先考虑弱化版，如果只有两个房子，一栋是南南的，一栋是强强的。因此有以下选择方案：

- 只选南南的
- 只选强强的
- 两个都选，中间盖墙

没错就是最小割。

但是这是在一个图上，且我们的割必须将两栋房子隔开。

因此源点连南南，汇点连强强，反过来也可以，按原图，相邻格建边，边权为墙的费用。最小割定义：删去若干条边，使代价最小，并且图不联通。因此此时两栋房子一定被隔开。

推广到多个房子其实也是一样的，同样源点连南南，汇点连强强，跑网络流即可。

## AC Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std ; 
const int MAXN = 1e5 + 7 ;
const int INF =  1e18 + 7 ;

int n , m ;
int get_dir(int i , int j) {
	return (i - 1) * m + j ;
}
int S , T ;

struct Edge {
	int v , w , head ;
}dir[MAXN * 4] ;
int root[MAXN] ;
int last = 2 ;

int dep[MAXN] ;
queue<int> r ;
void bfs() {
	while (!r.empty())	r.pop() ;
	memset(dep , -1 , sizeof(dep)) ;
	r.push(S) ;
	dep[S] = 1 ;
	while (!r.empty()) {
		int u = r.front() ;
		r.pop() ;
		
		for (int now = root[u] ; now != 0 ; now = dir[now].head) {
			int v = dir[now].v , w = dir[now].w ;
			if (w == 0 or dep[v] != -1)	continue ;
			dep[v] = dep[u] + 1 ;
			r.push(v) ;
			
			if (v == T)	return ;
		}
	}
}

int dfs(int u , int maxflow) {
	if (u == T) return maxflow ;
	if (maxflow == 0)	return 0 ;
	
	int ans = 0 ;
	for (int now = root[u] ; now != 0 ; now = dir[now].head) {
		int v = dir[now].v , &w = dir[now].w ;
		if (dep[v] != dep[u] + 1)	continue ;
		
		int cnt = dfs(v , min(maxflow , w)) ;
		maxflow -= cnt ;
		w -= cnt ;
		dir[now ^ 1].w += cnt ;
		ans += cnt ;
	}
	
	return ans ;
}

void make_edge(int u , int v , int w) {
	dir[last] = {v , w , root[u]} ;
	root[u] = last ++ ;
	dir[last] = {u , 0 , root[v]} ;
	root[v] = last ++ ;
}

signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	cin >> n >> m ;
	S = get_dir(n , m) + 1 ;
	T = get_dir(n , m) + 2 ;
	
	int ans = 0 ;
	for (int i = 1 ; i <= n ; i ++) {
		for (int j = 1 ; j <= m ; j ++) {
			int p ;
			cin >> p ;
			ans += abs(p) ;
			if (p < 0) {
				make_edge(S , get_dir(i , j) , -p) ;
			}
			if (p > 0) {
				make_edge(get_dir(i , j) , T , p) ;
			}
		}
	}
	
	for (int i = 1 ; i < n ; i ++) {
		for (int j = 1 ; j <= m ; j ++) {
			int p ;
			cin >> p ;
			make_edge(get_dir(i , j) , get_dir(i + 1 , j) , p) ;
			make_edge(get_dir(i + 1 , j) , get_dir(i , j) , p) ;
		}
	}
	
	for (int i = 1 ; i <= n ; i ++) {
		for (int j = 1 ; j < m ; j ++) {
			int p ;
			cin >> p ;
			make_edge(get_dir(i , j) , get_dir(i , j + 1) , p) ;
			make_edge(get_dir(i , j + 1) , get_dir(i , j) , p) ;
		}
	}
	
	while (1) {
		bfs() ;
		int cnt = dfs(S , INF) ;
		if (cnt == 0)	break ;
		ans -= cnt ;
	}
	
	cout << ans ;
	
	return 0 ;
}
```
