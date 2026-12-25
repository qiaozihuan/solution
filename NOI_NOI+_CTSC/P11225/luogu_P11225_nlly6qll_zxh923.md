### 思路

考虑二分。不难发现二分后变成问你二分图最大匹配是不是 $n$，一个做法是网络流，但是理论上过不了。连边直接预先跑 $k$ 次最短路然后暴力判断即可。

发现 $k$ 很小，于是考虑 Hall 定理，要求每个左部点集合的邻域的 $s$ 之和不小于该集合的大小。

显然枚举左部点集合是没有前途的，考虑一个事情，其实对于同一个邻域，我们只需要考虑左边至多能选出多少点。于是你设 $f_s$ 表示左边有多少点的邻域是 $s$ 的子集，可以用高维前缀和算出。

显然的是，把 $s$ 找的更大不会导致不合法，而我们也总是会处理一次真正的 $s$，所以这样判是对的。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
// #define ll __int128
// #define ull unsigned ll
#define N 150005
#define M 500005
#define K 20
#define B 13331
#define mod 998244853
#define pii pair<int,int>
#define x first
#define y second
#define pct __builtin_popcount
#define mpi make_pair
#define inf 2e18
using namespace std;
int Tc=1,n,m,k,a[N],s[N],dis[K][N];
vector<pii>e[N];
bool st[N];
void add(int a,int b,int c){
	e[a].push_back({b,c});
}
struct node{
	int d,u;
	bool operator<(const node &t)const{
		return d>t.d;
	}
};
void dij(int id){
	memset(st,0,sizeof st);
	dis[id][a[id]]=0;
	priority_queue<node>q;
	q.push({0,a[id]});
	while(!q.empty()){
		auto t=q.top();
		q.pop();
		if(st[t.u])continue;
		st[t.u]=1;
		for(auto it:e[t.u]){
			int v=it.x,w=it.y;
			if(dis[id][v]>dis[id][t.u]+w){
				dis[id][v]=dis[id][t.u]+w;
				q.push({dis[id][v],v});
			}
		}
	}
}
int f[N];
bool check(int x){
	memset(f,0,sizeof f);
	for(int i=1;i<=n;i++){
		int state=0;
		for(int j=0;j<k;j++){
			if(dis[j][i]<=x){
				state|=1<<j;
			}
		}
		f[state]++;
	}
	for(int i=0;i<k;i++){
		for(int j=0;j<1<<k;j++){
			if(j>>i&1){
				f[j]+=f[j^1<<i];
			}
		}
	}
	for(int i=0;i<1<<k;i++){
		if(f[i]>s[i])return 0;
	}
	return 1;
}
void solve(int cs){
    if(!cs)return;
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++){
		int a,b,c;
		cin>>a>>b>>c;
		add(a,b,c);add(b,a,c);
	}
	for(int i=0;i<k;i++){
		cin>>a[i]>>s[1<<i];
	}
	for(int i=0;i<k;i++){
		for(int j=0;j<1<<k;j++){
			if(j>>i&1){
				s[j]+=s[j^1<<i];
			}
		}
	}
	memset(dis,0x3f,sizeof dis);
	for(int i=0;i<k;i++){
		dij(i);
	}
	int l=0,r=1e14,res=1e14;
	while(l<=r){
		int mid=l+r>>1;
		if(check(mid)){
			r=mid-1;
			res=mid;
		}
		else l=mid+1;
	}
	cout<<res<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	// cin>>Tc;
	// init();
	for(int cs=1;cs<=Tc;cs++){
		solve(cs);
	}
    // cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
	// cerr<<(&st-&ed)/1048576.0<<'\n';
	return 0;
}
```
