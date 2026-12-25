比较套路题。

### 题意：
给定一个网格图上一些点为红色或蓝色，蓝色可以变成红色，要求每行最多一个红色，每列最多一个蓝色，求方案数。

### 思路：
对于红点，我们直接给所在行容量减一就行。蓝点可以变为红点，我们转化成可以选行或列，这种选择性的问题，套路的建图。于是我们现在相当于给边定向使得图中每个点的入度不超过容量，显然不同联通快之间互不影响，我们考虑每个联通块方案最后再乘起来，下面分讨一下。

令 $v,e,cnt$ 分别表示连通块点数，边数，容量为 $0$ 的点有 $cnt$ 个。

- $v < e$ 此时边比点多显然无法让入度到一，方案为 $0$。
- $v = e$ 此时为基环树，其中环的方向确定后其他分支方向自然确定，两种方案。注意若 $cnt > 0$ 显然同样无解。
- $v = e - 1$ 此时为树，当 $cnt = 0$ 时，所有点都可以为根，方案数 $v$，$cnt = 1$时那个 $0$ 度点为根，否则无解。

### 代码：
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mk make_pair
#define ll long long
#define popc __builtin_popcount
#define fr first
#define sc second
#define ull unsigned long long
#define i28 __int128
#define ld long double
using namespace std;
const int mod=218105633;
const int MAXN=2e3+10;
int n,m,cnt[MAXN]; 
vector<int>vec[MAXN];
int vis[MAXN];
struct node{
	int v,e,cnt;
}rs;
void dfs(int now){
	vis[now]=1;rs.v++;
	if(!cnt[now]) rs.cnt++;
	for(int to:vec[now]){
		rs.e++;
		if(vis[to]) continue;
		dfs(to);
	}
}
void mul(int &x,int y){x=1ll*x*y%mod;}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(NULL),cout.tie(NULL);
	cin>>n>>m;
	for(int i=1;i<=2*n;i++) cnt[i]=1; 
	for(int i=1;i<=m;i++){
		int u,v;char c;cin>>u>>v>>c;
		if(c=='R'){
			if((--cnt[u])<0){cout<<0;exit(0);}
		}
		else{
			vec[u].push_back(v+n);
			vec[v+n].push_back(u);
		} 
	}int ans=1;
	for(int i=1;i<=2*n;i++){
		if(vis[i]) continue;
		rs={0,0,0};dfs(i);rs.e>>=1;
		if(rs.e>rs.v) ans=0;
		else if(rs.e==rs.v) mul(ans,(rs.cnt)?0ll:2ll);
		else if(rs.e==rs.v-1){
			if(!rs.cnt) mul(ans,rs.v);
			else if(rs.cnt>1) ans=0;
		} 
	}cout<<ans;
	return 0;
}
