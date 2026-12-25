小清新题。

首先发现性质：对于一个连通块，总是从下往上整体的一个行后缀全部有水。同时我们也很容易依次规定计数的顺序：按照行从下往上。这就很容易了。对于第 $i$ 行，我们考虑最高有水水位到第 $i$ 行的方案数。令第 $(i + 1)$ 行的连通块为编号集合为 $S$。它们一部分无法合并到第 $i$ 行，我们把它们放到集合 $T$ 内，每次算贡献都要乘 $T$ 中所有 $f_x, x\in T$。另一部分，对于第 $i$ 行连通块 $x$ 令它能合并下面的 $son_x$ 内的元素，那么 $f_x = \prod_{y\in son_x}f_y + 1$。$+1$ 是全部都是水的情况。特别的，$son_x$ 为空集时 $f_x = 2$。对于当前第 $i$ 行的贡献也不难算了。

代码实现上我实现的比较丑陋，十分甚至九分的抱歉呐 TAT
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll Mod = 1e9 + 7;
const int N = 1e3;
inline void upd(ll &x, ll y) {
	x = (x + y) % Mod;
}
map <int, map <int, int> > vis;
ll f[N * N + 10];
int fa[N * N + 10], n, m;
char mp[N + 10][N + 10];
int col[N + 10][N + 10];
int bf[N + 10][N + 10]; 
inline int getind(int x, int y) {
	return (x - 1) * m + y;
}
int Find(int x) {
	if(fa[x] == x) return x;
	else return fa[x] = Find(fa[x]);
}
void Union(int u, int v) {
	int U = Find(u), V = Find(v);
	fa[U] = V;
}
vector <int> sons[N * N + 10];
bool hav[N * N + 10];
void print() {
	for(int i = 1; i <= n; i++) {
		for(int j = 1; j <= m; j++)
			cout << Find(getind(i, j)) << ' ';
		cout << endl;
	}
	cout << "-----" << endl;
}
int main() {
	cin >> n >> m;
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= m; j++) {
			cin >> mp[i][j];
			if(mp[i][j] == '.')
				fa[getind(i, j)] = getind(i, j);
			}
	
	for(int i = 1; i <= m; i++)
		col[n][i] = i, f[getind(n, i)] = 1;

	vector <int> T;
	ll ans = 0;		
	ll rest = 1;
	for(int i = n - 1; i >= 1; i--) {
		for(int j = 2; j <= m; j++) {
			if(mp[i][j] == '.') {
				if(mp[i][j - 1] == '.')
					fa[Find(getind(i, j))] = Find(getind(i, j - 1));
			}
		}
		
		for(int j = 1; j <= m; j++)//要提前记录 
			bf[i + 1][j] = Find(getind(i + 1, j));
		for(int j = 1; j <= m; j++) {//要先维护好，因为有些从第 i 行看上不连通，但是通过第 (i + 1) 行联通的连通块 
			if(mp[i + 1][j] == '.') {
				if(mp[i][j] == '.') {
					fa[Find(getind(i + 1, j))] = Find(getind(i, j)); 
				}
			}
		}
		
		for(int j = 1; j <= m; j++)//考虑第 i 行的连通块由哪些下一行的连通块合并而来 
			if(mp[i + 1][j] == '.' && mp[i][j] == '.' && !vis[Find(getind(i, j))][bf[i + 1][j]])
			sons[Find(getind(i, j))].push_back(bf[i + 1][j]),
			vis[Find(getind(i, j))][bf[i + 1][j]] = 1;//去重
		
		
		for(int j = 1; j <= m; j++)//rest 是统计 T 内 f 的和，也就是不会对当前行造成影响连通块的贡献 
			if(Find(getind(i + 1, j)) == getind(i + 1, j) &&
			mp[i + 1][j] == '.') {
				rest = rest * f[Find(getind(i + 1, j))] % Mod;
			}
			
		ll rt = 1, rr = 1;
		for(int j = 1; j <= m; j++) {
			if(mp[i][j] == '#' || Find(getind(i, j)) != getind(i, j)) continue;
		
			f[getind(i, j)] = 1;
			for(int k = 0; k < sons[getind(i, j)].size(); k++) {
				int v = sons[getind(i, j)][k];
				f[getind(i, j)] = f[getind(i, j)] * f[v] % Mod;
			}
			f[getind(i, j)]++;//+1 是加上全部都是水的情况 
			
			rt = rt * f[getind(i, j)] % Mod;
			rr = rr * (f[getind(i, j)] - 1) % Mod;//减去第 i 行完全没有水的情况，为了计数 
		}
		upd(ans, rest * (rt - rr + Mod) % Mod);
	}
	cout << (ans + 1) % Mod << endl;//因为每次都强制第 i 行一定有水，所以要加上完全没有水的情况 
}
```

whk 归来复建，怎么代码都写不动了（大哭
