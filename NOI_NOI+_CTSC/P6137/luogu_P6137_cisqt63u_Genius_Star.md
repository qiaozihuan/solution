大牛逼题。

### 思路：

考虑转化成分别计算横向和竖向的贡献。

对于横向的贡献，相当于将横坐标相同的一个连续段段看成一条链（链之间边权为 $0$），相邻的两个链之间之间有着边权为 $1$ 的边；容易发现此时横向和竖向的贡献是不影响的，因为从一个点到另外一个点必须是要跨越这些链。

根据原图的性质，此时图转化成了一颗树，在这颗树上算每条边被经过的次数 $siz_v(n - siz_v)$ 即可。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
ll ans;
int n;
int x[N], y[N], siz[N];
map<pair<int, int>, int> mp;
vector<pair<int, int>> E[N];
inline void add(int u, int v, int w){
	E[u].push_back({v, w});
	E[v].push_back({u, w});
}
inline void dfs(int u, int fa){
	siz[u] = 1;
	for(auto t : E[u]){
		int v = t.fi, w = t.se;
		if(v == fa)
		  continue;
		dfs(v, u);
		ans += 1ll * siz[v] * (n - siz[v]) * w;
		siz[u] += siz[v];
	}
}
inline void solve(){
	for(int i = 1; i <= n; ++i){
		swap(x[i], y[i]);
		mp[{x[i], y[i]}] = i;
	}
	for(int u = 1; u <= n; ++u){
		int v = mp[{x[u] + 1, y[u]}];
		if(v)
		  add(u, v, 0);
		v = mp[{x[u], y[u] + 1}];
		if(v && (!mp[{x[u] - 1, y[u]}] || !mp[{x[u] - 1, y[u] + 1}]))
		  add(u, v, 1);
	}
	dfs(1, 1);
//	cerr << ans << '\n';
	for(int i = 1; i <= n; ++i)
	  E[i].clear();
	mp.clear();
}
bool End;
int main(){
	n = read();
	for(int i = 1; i <= n; ++i)
	  x[i] = read(), y[i] = read();
	solve();
	solve(); 
	write(ans % 1000000000);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
