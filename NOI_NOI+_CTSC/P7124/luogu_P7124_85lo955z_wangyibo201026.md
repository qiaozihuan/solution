## 题目思路

lxl 上课讲了这道题，但是感觉好复杂，提供一种较为简单的分治做法。

首先对于每个点，考虑 DFS 序把树摊开，然后就是要求一段区间没有在序列中出现过，lxl 说树上子树问题弱于序列区间问题，因为把子树摊开后区间只有包含关系，每次分治一个中点 $mid$，然后把经过 $mid$ 的区间（就是子树）从大到小一个个从 $[l, r]$ 的两边加点过来，然后再还原，然后再为左右两边铺垫就好了（发现区间只有包含，所以显然是对的）。

## 实现过程

实现过程：

1. 处理 $[l, r]$ 区间。
2. 处理出 $[l, mid - 1], [mid + 1, r]$ 和经过 $mid$ 的区间。
3. 从区间两端不断逼近。
4. 退回所有操作。
5. 逼近左区间，然后递归左区间。
6. 退回所有操作。
7. 逼近右区间，然后递归右区间。
8. 退回所有操作。

逼近就是往 DFN 序列的两边加点。

## 代码实现

代码：

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 1e5 + 5;

int n;

int head[N], tot;

struct Graph {
	int to, next;
} edges[N << 1];

void add ( int u, int v ) {
	tot ++;
	edges[tot].to = v;
	edges[tot].next = head[u];
	head[u] = tot;
}

int idx;
int dfn[N], siz[N], p[N];

struct Node {
	int l, r, id;
} a[N];

void dfs ( int x ) {
	dfn[x] = ++ idx;
	p[dfn[x]] = x;
	siz[x] = 1;
	for ( int i = head[x]; i; i = edges[i].next ) {
		dfs ( edges[i].to );
		siz[x] += siz[edges[i].to];
	}
	a[x].l = dfn[x], a[x].r = dfn[x] + siz[x] - 1, a[x].id = x;
}

void cdq ( int l, int r, vector < Node > tmp ) { // 再这个过程中，我们可以保证最开始集合中只有 DFN [1~l - 1, r + 1~n]，执行完后也是如此
	if ( l > r ) {
		return ;
	}
	if ( l == r ) {
		if ( tmp.size () ) {
			cout << "=" << tmp[0].id;
		}
		return ;
	}
	int mid = l + r >> 1;
	if ( !tmp.size () ) {
		return ;
	}
	vector < Node > lt, rt, m;
	for ( Node x : tmp ) { // 处理出三个 vector，不难发现都是有序的
		if ( x.r < mid ) {
			lt.push_back ( x );
		}
		else if ( x.l > mid ) {
			rt.push_back ( x );
		}
		else {
			m.push_back ( x );
		}
	}
	int posl = l, posr = r, cnt = 0;
	for ( Node x : m ) { // 逼近经过 mid 的区间
		while ( posl != x.l ) {
			cout << "+" << p[posl];
			posl ++, cnt ++;
		}
		while ( posr != x.r ) {
			cout << "+" << p[posr];
			posr --, cnt ++;
		}
		cout << "=" << x.id;
	}
	for ( int i = 1; i <= cnt; i ++ ) {
		cout << "-";
	}
	posl = l, posr = r, cnt = 0;
	while ( posr != mid - 1 ) {
		cout << "+" << p[posr];
		posr --, cnt ++;
	}
	cdq ( l, mid - 1, lt );
	for ( int i = 1; i <= cnt; i ++ ) {
		cout << "-";
	}
	posl = l, posr = r, cnt = 0;
	while ( posl != mid + 1 ) {
		cout << "+" << p[posl];
		posl ++, cnt ++;
	}
	cdq ( mid + 1, r, rt );
	for ( int i = 1; i <= cnt; i ++ ) {
		cout << "-";
	}
}

vector < Node > g;

void Solve () {
	ios :: sync_with_stdio ( false );
	cin.tie ( 0 ), cout.tie ( 0 );
	while ( cin >> n ) {
		g.clear (), idx = 0, tot = 0;
		memset ( head, 0, sizeof ( head ) );
		for ( int i = 2; i <= n; i ++ ) {
			int fa;
			cin >> fa;
			add ( fa, i );
		}
		dfs ( 1 );
		sort ( a + 1, a + 1 + n, [] ( Node x, Node y ) { return x.l == y.l ? x.r > y.r : x.l < y.l; } );
		for ( int i = 1; i <= n; i ++ ) {
			g.push_back ( a[i] );
		}
		cdq ( 1, n, g );
		cout << "!" << '\n';
	}
}

signed main () {
	Solve ();
	return 0;
}
```
