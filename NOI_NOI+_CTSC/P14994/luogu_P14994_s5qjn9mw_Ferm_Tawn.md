先对每个连通块单独处理，不连通的点对贡献为 $0$。

在每个连通块内任选一个起点，$\mathrm{DFS}$ 求出每个点到起点的路径异或和 $dis_u$。如果遇到已经访问过的点，就能得到一个环的异或和 $dis_u\oplus dis_v\oplus w$，把它插入线性基即可。

因为异或最短路不要求是简单路径，所以我们可以通过走环来改变路径的异或和。设 $a_u$ 为 $dis_u$ 在线性基下消去所有可以消去的高位后的结果，那么两个点之间的异或最短路就是

$$
d_{uv}=a_u\oplus a_v.
$$

接下来统计所有点对的异或和即可。考虑每个二进制位，设当前连通块有 $sz$ 个点，其中有 $cnt_j$ 个点的第 $j$ 位为 $1$，那么这一位不同的无序点对有 $cnt_j(sz-cnt_j)$ 个。由于题目统计的是有序点对，所以贡献为

$$
2\cdot cnt_j(sz-cnt_j)\cdot 2^j.
$$

把所有连通块、所有二进制位的贡献累加起来就是答案，时间复杂度为 $O((n+m)\log V)$，空间复杂度为 $O(n\log V+m)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 998244353;
int n , m , cnt;
vector<pair<int , int> > vec[200005];
int vis[200005] , id[200005] , dis[200005];
int sz[200005] , b[200005][32] , num[200005][32];
void add(int x , int c){
	for(int i = 30 ; i >= 0 ; i--){
		if(!(x >> i & 1)) continue;
		if(!b[c][i]){
			b[c][i] = x;
			return;
		}
		x ^= b[c][i];
	}
}
int get(int x , int c){
	for(int i = 30 ; i >= 0 ; i--){
		if((x >> i & 1) && b[c][i])
			x ^= b[c][i];
	}
	return x;
}
void dfs(int x , int c){
	vis[x] = 1 , id[x] = c;
	sz[c]++;
	for(auto [y , w] : vec[x]){
		if(!vis[y]){
			dis[y] = dis[x] ^ w;
			dfs(y , c);
		}
		else{
			add(dis[x] ^ dis[y] ^ w , c);
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0) , cout.tie(0);
	cin >> n >> m;
	for(int i = 1 ; i <= m ; i++){
		int x , y , z;
		cin >> x >> y >> z;
		vec[x].push_back({y , z});
		vec[y].push_back({x , z});
	}
	for(int i = 1 ; i <= n ; i++){
		if(!vis[i]){
			cnt++;
			dfs(i , cnt);
		}
	}
	for(int i = 1 ; i <= n ; i++){
		int x = get(dis[i] , id[i]);
		for(int j = 0 ; j <= 30 ; j++){
			if(x >> j & 1) num[id[i]][j]++;
		}
	}
	int ans = 0;
	for(int i = 1 ; i <= cnt ; i++){
		for(int j = 0 ; j <= 30 ; j++){
			ans = (ans + 2ll * num[i][j] % mod * (sz[i] - num[i][j]) % mod * ((1ll << j) % mod)) % mod;
		}
	}
	cout << ans;
	return 0;
}
```
