[题目](https://www.luogu.com.cn/problem/P3259)

~~阅读理解题。~~

首先平均时间是 $\frac{a^2}{2(a+b)}$，这个积分即可，其他题解讲的很清楚了，不说了。

然后在 $start$ 和所有的加油站跑一遍最短路求出 $dis_{u,v,j}$ 表示 $u$ 到达 $v$ 经历了 $j$ 个红绿灯的最短路（$v$ 是其他所有点）。

然后再跑一遍最短路求答案，每次只跳加油站，而且一定会加油（如果不加油的话，就不是最优了）注意如果可以跳到 $end$ 就直接跳走。

细节看代码吧。

最后时间复杂度 $O(GK(N+M)\times \log (N+M))$（$G$ 是加油站数量）。

:::success[code]
```cpp
#include<bits/stdc++.h>
using ll = long long;
using i128 = __int128;
using lb = double;
#define rep(i,l,r) for(int (i)=(l);(i)<=(r);++(i))
#define per(i,r,l) for(int (i)=(r);(i)>=(l);--(i))
using namespace std;
const lb eps = 1e-9,inf=1e9;
const int N=10005;
const string S="start",E="end",G="gas";
int n,m,k,lim,co,a,b,w;  
lb x[N];
string s,t,qwq;
map<string,int>id;
vector<int>g;
vector<pair<int,lb>>ve[N];
lb dis[55][15][N];
int tot;
int nwid[N];
priority_queue<tuple<double,int,int>, vector<tuple<double,int,int>>, greater<tuple<double,int,int>>> q;
bool vis[N][15];
void dij(int s){
	nwid[s]=++tot;
	rep(i,1,n)
		rep(l,0,k) dis[tot][l][i]=inf,vis[i][l]=false;
	
	bool pp=(x[s]>eps);
	dis[tot][pp][s]=0.0;
	q.push({dis[tot][pp][s],s,pp});
	while(!q.empty()){
		auto [d,u,lk]=q.top();q.pop();
		if(vis[u][lk])continue;
		vis[u][lk]=true;
		for(auto [v,val]:ve[u]){
			int kk=lk;
			if(x[v]>eps)++kk;
			if(kk>k)continue;
			if(d+val<dis[tot][kk][v])
				q.push({dis[tot][kk][v]=d+val,v,kk});
		}
	}
}
void solve(){
	cin>>n>>m>>k>>lim>>co;
	int st,en;
	rep(i,1,n){
		cin>>s>>a>>b,id[s]=i;
		if(s==S) st=i;
		if(s==E) en=i;
		if(~s.find(G)) g.push_back(i);
		if(a) x[i]=a*a*0.5/(a+b);
	}
	while(m--) cin>>s>>t>>qwq>>w,ve[id[s]].push_back({id[t],w+x[id[t]]}),ve[id[t]].push_back({id[s],w+x[id[s]]});
	dij(st);
	for(auto u:g)dij(u);
	q.push({0.0,st,0});
	lb ans=inf;
	g.push_back(en);
	memset(vis,false,sizeof vis);	
	while(!q.empty()){
		auto [dt,u,ck]=q.top();q.pop();
		if(vis[u][ck])continue;
		vis[u][ck]=true;
		if(dt>ans)continue;
		if(u==en){ans=dt;continue;}
		rep(nk,ck,k){
			int tid=nwid[u];
			rep(i,0,(int)g.size()-1) 
				if(dis[tid][nk-ck][g[i]]<=lim+eps)
					q.push({dt+dis[tid][nk-ck][g[i]]+co*(g[i]!=en),g[i],nk});
		}
	}
	printf("%.3lf",ans);
}
int main (){
	cin.tie(0)->ios::sync_with_stdio(false);
//	freopen("a.in","r",stdin);
//	freopen("a1.out","w",stdout);
	solve();
}
```
:::
