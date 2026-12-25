## 前言

~~谁能告诉我为什么这道题是紫题，P1186 是蓝的，这两道题有什么不同吗？~~

Update：在毒瘤 hack 的折磨下，更新了代码，现已能通过本题。

## 思路

考虑必定是要断掉最短路上的边。

考虑一个事情，我们枚举每一条不在 $1 \to n$ 最短路上边，强制要求经过这条边，那么这个图就如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/gi4mt4zi.png)

我们强制选择 $x \to y$ 这一条边，那么我们假设 $1 \to n$ 的最短路与 $1 \to x$ 的最短路交点为 $a$，肯定会有一个交点。那么我们强制选择这条边的最短路长度便是 $1 \to x + w_{x, y} + y \to n$，但是我们想，这条新的最短路能够成立的话，那么 $a \to b$ 中的边就可以随便删除了！这一句话很重要。也就是说，如果删除的边是 $a \to b$，那么新的最短路就**可能**成为 $1 \to x \to y \to n$。

由于是可能，所以我们定义 $t_i$ 为 $1 \to n$ 这条最短路上删除第 $i$ 条边能够形成的新的最短路的最小值，我们枚举每条不在 $1 \to n$ 上的边 $x, y$，然后用上面那张图上 $a \to b$ 的边的 $t$ 对 $1 \to x \to y \to n$ 的值取个 $\min$。最后对于所有的 $t_i$ 取个 $\max$ 就可以了，统计一下个数就行了，但是如果有多条最短路，那么个数就是 $m$。

我们发现这个东西好像更新起来是连续的，所以我们可以用线段树维护，然后至于上图中的 $a, b$ 怎么求，我们在跑最短路的过程中记一下前驱结点，然后把最短路上的点的前驱记为自己，然后明显用并查集就可以维护了（想一想是为什么），$b$ 就是反过来求就可以了。

时间复杂度 $O(m \log m)$。

## 代码

如果有不懂的可以看代码：

```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long
#define fir first
#define sec second

char _c; bool _f; template < class T > inline void read ( T &x ) {
	_f = 0, x = 0;
	while ( _c = getchar (), !isdigit (_c) ){
		if ( _c == '-' ) { _f = 1; }
	}
	while ( isdigit (_c) ){
		x = x * 10 + _c - '0', _c = getchar ();
		if (_f) { x = -x; }
	}
}

const int N = 1e5 + 5;
const int M = 4e5 + 5;

int n, m, len, ans, p;
int used[M], vis[N], dis1[N], dis2[N], fa[2][N], fir[N]; //  fir 维护 1 -> n 最短路上点是第几个，fa 维护并查集，dis1，dis2 维护最短路

int tree[M << 2];  // 线段树

void build ( int node, int lt, int rt ) {
	tree[node] = 1145141919;
	if ( lt == rt ) {
		return ;
	}
	int mid = lt + rt >> 1;
	build ( node << 1, lt, mid ), build ( node << 1 | 1, mid + 1, rt );
}

void update ( int node, int lt, int rt, int x, int y, int k ) {  // 线段树不用懒标记，用标记永久化
	if ( x <= lt && rt <= y ) {
		tree[node] = min ( tree[node], k );
		return ;
	}
	if ( y < lt || x > rt ) {
		return ;
	}
	int mid = lt + rt >> 1;
	update ( node << 1, lt, mid, x, y, k ), update ( node << 1 | 1, mid + 1, rt, x, y, k );
}

int query ( int node, int lt, int rt, int x ) {
	if ( lt == rt && lt == x ) {
		return tree[node];
	}
	if ( x < lt || x > rt ) {
		return 1145141919;
	}
	int mid = lt + rt >> 1;
	return min ( tree[node], min ( query ( node << 1, lt, mid, x ), query ( node << 1 | 1, mid + 1, rt, x ) ) );
}

int head[N], tot;

struct Node {
	int to, w, next;
} edges[M << 1];

void add ( int u, int v, int w ) {
	tot ++;
	edges[tot].to = v;
	edges[tot].w = w;
	edges[tot].next = head[u];
	head[u] = tot;
}

int find ( int x, int *fa ) {
	if ( x == fa[x] ) {
		return x;
	}
	return fa[x] = find ( fa[x], fa );
}

void dfs ( int x, int *fa ) {  // dfs 遍历
	if ( x == 1 ) {
		fir[x] = ++len;
		return ;
	}
	dfs ( fa[x], fa );
	fir[x] = ++len;
}

void dijkstra ( int s, int t, int *dis, int *fa ) {
	priority_queue < pair < int, int > > q;
	for ( int i = 0; i <= n; i ++ ) {
		dis[i] = 1145141919;
		vis[i] = false;
	}
	dis[s] = 0;
	q.push ( make_pair ( dis[s], s ) );
	while ( !q.empty () ) {
		int x = q.top ().second;
		q.pop ();
		if ( vis[x] ) {
			continue;
		}
		vis[x] = true;
		for ( int i = head[x]; i; i = edges[i].next ) {
			if ( dis[x] + edges[i].w < dis[edges[i].to] ) {
				dis[edges[i].to] = dis[x] + edges[i].w;
				q.push ( make_pair ( -dis[edges[i].to], edges[i].to ) );
				fa[edges[i].to] = x;
			}
		}
	}
	if ( s == 1 ) {
		dfs ( t, fa );
	}
	for ( int i = 1; i <= n; i ++ ) {  // 如果是最短路上的点，就把 fa 设为自己
		if ( fir[i] ) {
			fa[i] = i;
		}
	}
}

void Solve () {
	cin >> n >> m;
	for ( int i = 1; i <= m; i ++ ) {
		int u, v, w;
		cin >> u >> v >> w;
		add ( u, v, w ), add ( v, u, w );
	}
	dijkstra ( 1, n, dis1, fa[0] ), dijkstra ( n, 1, dis2, fa[1] );
	int x = 1;
	while ( x < n ) {  //  标记一下最短路上的边
		for ( int i = head[x]; i; i = edges[i].next ) {
			if ( dis2[edges[i].to] + edges[i].w == dis2[x] ) {
				x = edges[i].to;
				used[i] = true;
				break;
			}
		}
	}
	build ( 1, 1, len );
	for ( int i = 1; i <= n; i ++ ) {
		for ( int j = head[i]; j; j = edges[j].next ) {
			if ( !used[j] ) {
				int l = fir[find ( i, fa[0] )], r = fir[find ( edges[j].to, fa[1])] - 1;  // 由于这里是点的编号，所以要减一
				if ( l <= r ) {
					update ( 1, 1, len, l, r, dis1[i] + edges[j].w + dis2[edges[j].to] );
				}
			}
		}
	}
	for ( int i = 1; i < len; i ++ ) {
		int tmp = query ( 1, 1, len, i );
		if ( ans < tmp && tmp != 1145141919 ) {
			ans = tmp;
			p = 1;
		}
		else if ( ans == tmp && tmp != 1145141919 ) {
			p ++;
		}
	}
	cout << ans << " ";
	if ( ans == dis1[n] ) {  // 如果有多条最短路
		cout << m;
	}
	else {
		cout << p;
	}
}

signed main () {
	Solve ();
	return 0;
}
```
