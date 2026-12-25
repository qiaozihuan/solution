## 思路

首先不难发现，对于一个字符串而言，要不就加入它前缀 $k$ 位的集合，要不就加入它后缀 $k$ 位的集合，而且可以两个都加入（我们只要再输出方案时去一下重即可），所以着明显是一个最小点覆盖问题，发现可以将一个字符串所在前缀 $k$ 位向后缀 $k$ 位连边。这样问题就变成了二分图求最小点覆盖问题，而我们又知道二分图的最小点覆盖等于二分图的最大匹配，所以就可以用**匈牙利算法**求了。

但是我们发现要输出一组方案，而我们求的又是最大匹配而不是最小点覆盖。于是我们思考怎么输出方案。

我们先开一个标记数组 $p$，不难想到一个事情，就是如果我们枚举右部点（后缀结点），如果它没打上标记且 $match = 0$，那么给这个点连向的左部点都打上标记，表示可以加入最小点覆盖的点集中，然后枚举这些左部点，把它们连向的右部点打上标记，表示是不能加入点集的。这个应该很好理解，但是一下这组数据可以卡掉它：

```
1 3
1 4
2 4
2 5
```

其中我们发现，$1$ 和 $4$ 竟然没有打标记！所以我们采用 DFS 来实现这一过程，具体步骤如下：

- 枚举右部点，如果这个点 $match_x = 0$，那么进行 DFS。
- DFS 内部，给遍历到的结点 $x$ 打上标记。
- DFS 内部，如果这个点是右部点，那么通过**非匹配边**，也就是不是最大匹配的边走向左部点（注意左部点应该是没有打过标记的）。
- DFS 内部，如果这个点是左部点，那么通过**匹配边**，也就是最大匹配的边走向右部点。

然后输出方案就完成了！

接下来我们解决一些小问题：

- 字符串前缀后缀用 map 和 substr 函数处理。
- 注意右部点打了标记的不能加入点集，左部点没打标记的不能进入点集。
- 最后输出时，可能两个点集里的点覆盖的字符串时一样的，需要去重，但一定不会全部去掉，否则答案就应该少 $1$。

## 代码

接下来上的是作者跳了一个半（~~为什么不是两个半~~）的代码：

```cpp
#include <bits/stdc++.h>

using namespace std;

#define fir first
#define sec second
#define int long long 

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

const int N = 1e4 + 5;
const int M = 2e6 + 5;

int n, k;
int match[N], m2[N];
bool vis[N];

int head[N], tot;

struct Node {
	int to, next;
} edges[M << 1];

void add ( int u, int v ) {
	tot ++;
	edges[tot].to = v;
	edges[tot].next = head[u];
	head[u] = tot;
}

bool hungary ( int x ) { // 匈牙利
	for ( int i = head[x]; i; i = edges[i].next ) {
		if ( !vis[edges[i].to] ) {
			vis[edges[i].to] = true;
			if ( !match[edges[i].to] || hungary ( match[edges[i].to] ) ) {
				match[edges[i].to] = x;
				m2[x] = edges[i].to; // 表示左部点连向的右部点，在 DFS 中有用
				return true;
			}
		}
	}
	return false;
}

int cnt;
int a[N], b[N];
vector < int > f[N], g[N];
unordered_map < string, int > mp, mp2;

int getid ( string t ) {
	if ( mp[t] ) {
		return mp[t];
	}
	mp[t] = ++ cnt;
	return cnt;
}

int getid2 ( string t ) {  // 注意我是分两个 getid 写的，否则可能会存在一个编号 x，使得 x 即是前缀又是后缀，就不好搞了
	if ( mp2[t] ) {
		return mp2[t];
	}
	mp2[t] = ++ cnt;
	return cnt;
}

bool p[N], used[N]; // p 用来打标记，used 用来输出去重

vector < int > e[N];

void dfs ( int x, int op ) {
	p[x] = true;
	if ( op == 0 ) {
		dfs ( m2[x], 1 );
	}
	else {
		for ( int i = 0; i < e[x].size (); i ++ ) {
			int v = e[x][i];
			if ( v != match[i] && !p[v] ) { // 打了标记才能遍历
				dfs ( v, 0 );
			}
		}
	}
}

string s;

void Solve () {
	cin >> n >> k;
	for ( int i = 1; i <= n; i ++ ) {
		cin >> s;
		f[getid ( s.substr ( 0, k ) )].push_back ( i );
		reverse ( s.begin (), s.end () );
		g[getid2 ( s.substr ( 0, k ) )].push_back ( i ); // f 标记一个相同前缀所包含的字符串，g 标记一个相同后缀所包含的字符串
	}
	for ( int i = 1; i <= cnt; i ++ ) {
		if ( f[i].size () ) {
			for ( int j = 0; j < f[i].size (); j ++ ) {
				a[f[i][j]] = i;
			}
		}
		if ( g[i].size () ) {
			for ( int j = 0; j < g[i].size (); j ++ ) {
				b[g[i][j]] = i;
			}
		}
	}
	for ( int i = 1; i <= n; i ++ ) {
		add ( a[i], b[i] );
		e[b[i]].push_back ( a[i] );  // 记一下反边
	}
	int ans = 0;
	for ( int i = 1; i <= cnt; i ++ ) {
		if ( f[i].size () ) { // f[i].size 表示是左部点，g[i].size 表示是右部点
			memset ( vis, false, sizeof ( vis ) );
			ans += hungary ( i );
		}
	}
	cout << ans << '\n';
	for ( int i = 1; i <= cnt; i ++ ) {
		if ( g[i].size () && !match[i] ) { // DFS 打标记
			dfs ( i, 1 );
		}
	}
	for ( int i = 1; i <= cnt; i ++ ) {
		if ( f[i].size () ) {
			if ( p[i] ) {
				int siz = 0;
				for ( int j = 0; j < f[i].size (); j ++ ) {
					if ( !used[f[i][j]] ) {
						siz ++;
					}
				}
				cout << siz << " ";
				for ( int j = 0; j < f[i].size (); j ++ ) {
					if ( !used[f[i][j]] ) { // 表示没有重复
						cout << f[i][j] << " ";
						used[f[i][j]] = true;
					}
				}
				cout << '\n';
			}
		}
		if ( g[i].size () ) {
			if ( !p[i] ) {
				int siz = 0;
				for ( int j = 0; j < g[i].size (); j ++ ) {
					if ( !used[g[i][j]] ) {
						siz ++;
					}
				}
				cout << siz << " ";
				for ( int j = 0; j < g[i].size (); j ++ ) {
					if ( !used[g[i][j]] ) {
						cout << g[i][j] << " ";
						used[g[i][j]] = true;
					}
				}
				cout << '\n';
			}
		}
	}
}

signed main () {
	Solve ();
	return 0;
}
```
