*注意到* 本题的神秘矩阵中，$a$ 和 $b$ 都没有限制。直接做肯定 T 飞。

于是考虑行列化点：

$\quad$ 我们将第 $x$ 行，第 $y$ 列，第 $x + a$ 行，第 $y + b$ 列作为四个点，然后连边。

$\quad$ 发现四条边中，任意三条边连在一起，就可以使这四个点连通。

所以，问题转化为，用最少的边数，使得 $(1, 1)$ 和 $(1, m)$ 连通。

依旧行列化点后，注意到一共有三个关键点。于是直接当[最小斯坦纳树](https://www.luogu.com.cn/problem/P6192)板子做，然后 [T 飞](https://www.luogu.com.cn/record/309123848)。

那么怎么优化呢？

我们首先剔除无关转移（即 $T$ 为空集的时候），然后发现一个关键性质。

**当 $k = 3$ 的时候，对于斯坦纳树有一个关键性质——存在一个三岔点 $x$，把树拆成三条只在点 $x$ 相交的路径**。

:::info[简单证明]

在树上，一定能找到一个点，使得这三个点分别在它的左子树、它的右子树和剩余部分中。

:::

注意，这是只存在于 $k = 3$ 的特例，无法推广。

那么我们就只需要做三遍全源最短路就可以了，复杂度 $O(k(n + k) \log (n))$。

记得卡常，不然就会 [TLE in $1.01$s](https://www.luogu.com.cn/record/309125505)。

以下代码。

```cpp

#include <iostream>
#include <string.h>
#include <cstdio>
#include <vector>
#include <queue>
using namespace std;
#define int long long
#define pi pair<int, int>
const int maxn = 2e5 + 5;
const int inf = 1e18;
int n, m, k;
vector<pi> g[maxn];
int dp[maxn][5];
// 行: 1~n, 列:n+1~n+m
int vst[maxn];
inline void dijkstra(int T){
	priority_queue<pi, vector<pi>, greater<pi> > p;
	for(int i = 1; i <= n + m; i++) vst[i] = 0; 
	
	for(int i = 1; i <= n + m; i++){
		if(dp[i][T] < inf) p.push({dp[i][T], i});
	}
	
	while(!p.empty()){
		int u = p.top().second; p.pop();
		if(vst[u]) continue;
		vst[u] = 1;
		
		for(pi tp : g[u]){
			int v = tp.first, w = tp.second;
			if(dp[v][T] > dp[u][T] + w){
				dp[v][T] = dp[u][T] + w;
				p.push({dp[v][T], v}); 
			}
		}
	}
}
inline void solve(){
	cin >> n >> m >> k;
	for(int i = 1; i <= k; i++){
		int x, y; cin >> x >> y;
		g[x].push_back({n + y, 1}), g[n + y].push_back({x, 1});
	}
	
	int ans = inf;
	
	for(int i = 1; i <= n + m; i++){
		for(int j = 1; j <= 3; j++){
			dp[i][j] = inf;
		}
	}
	
	dp[1][1] = 0;
	dp[n + 1][2] = 0;
	dp[n + m][3] = 0;
	
	for(int T = 1; T <= 3; T++) dijkstra(T);
	
	for(int i = 1; i <= n + m; i++) ans = min(ans, dp[i][1] + dp[i][2] + dp[i][3]);
	if(ans < inf) cout << ans << '\n';
	else cout << "-1\n";
	
	for(int i = 1; i <= n + m; i++) g[i].clear(); 
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	int T; cin >> T;
	while(T--) solve();
	return 0; 
}

```
