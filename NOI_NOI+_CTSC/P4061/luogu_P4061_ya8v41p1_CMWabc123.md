[题目传送门](https://www.luogu.com.cn/problem/P4061)。

考虑把从 $S$ 到 $T$ 所有最短路上的边取出来，那么会形成一个 DAG。下文均表示在 DAG 上操作。

设 ${dp_1}_u$ 为从 $S$ 到 $u$ 的方案数，${dp_2}_u$ 为从 $u$ 到 $T$ 的方案数，那么经过 $u$ 且是 $S$ 到 $T$ 最短路上的方案数为 $cnt_u\gets {dp_1}_u\times {dp_2}_u$。

题目对于 $A$，$B$ 的条件，可以转化为 $cnt_A+cnt_B={dp_1}_T$。现在就是找出满足条件的 $A$，$B$，且互不可达。

当 $A$，$B$ 满足上述条件时，一定可以找到一个点 $L$，使得路径在 $L$ 处分成两路，一边经过 $A$，一边经过 $B$。自然需要满足 ${dp_1}_L={dp_1}_T$。

令 $L$ 的两个后继节点分别为 $u_1$，$u_2$，那么一定有 ${dp_2}_{u_1}>0$，${dp_2}_{u_2}>0$，同时 ${dp_2}_{u_1}+{dp_2}_{u_2}={dp_2}_L$。

对于 $u_1$ 分支，若任何从 $L$ 出发过 $u_1$ 的路径都经过节点 $x$，那么一定有 ${dp_1}_{x}={dp_1}_L$，${dp_2}_{x}={dp_2}_{u_1}$。因此 $cnt_x$ 必须满足 $cnt_x={dp_1}_L\times {dp_2}_{u_1}$，此时 $x$ 可以作为 $A$ 的一个候选点。

同理，对于 $u_2$ 分支，选择一个点 $y$，则需要满足 $cnt_y={dp_1}_L\times {dp_2}_{u_2}$ 才能作为 $B$ 的候选点。

此时有：

$$
cnt_x+cnt_y={dp_1}_L\times({dp_2}_{u_1}+{dp_2}_{u_2})={dp_1}_L\times {dp_2}_L=cnt_L={dp_1}_L={dp_1}_S
$$

故一定满足条件。

用原图跑正反 Dijkstra，容易构造出上述 DAG。对其拓扑排序，可以得到 ${dp_1}_u$。对着逆拓扑序，可以得到 ${dp_2}_u$。由于容易太大，用哈希维护。

接下来 $cnt_u$ 是好求的。初始答案为 $cnt_u={dp_1}_T$ 的数量乘上 $cnt_u=0$ 的数量，即一个在路径上一个不在路径上。

枚举所有 $cnt_u={dp_1}_T$ 的 $L$，然后看后继节点去重后是否正好为 $2$ 个。对于 $u_1$，考虑 DFS，枚举到 $x$ 时，如果已被访问则跳过，否则判断 $cnt_x$ 是否是一个满足条件的 $L$，是则返回，否则计数 $cnt_x={dp_1}_L\times {dp_2}_{u_1}$，继续遍历。$u_2$ 同理，然后两边计数相乘，累计进答案。最后输出即可。

注意细节和无解情况。

然后需要随机边权以防被卡。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
const int N=5e4+10;
const ll INF=0x3f3f3f3f3f3f3f3f;
const int mod1=1e9+7;
const int mod2=1e9+9;
int n,m,S,T;
struct Edge {
	int v;
	ll w;
};
vector<Edge>G[N];
ll dis1[N],dis2[N];
struct Hash {
	ll h1,h2;
};
struct Edge2{
	int v;
	Hash w;
};
vector<Edge2>G2[N];
Hash dp1[N],dp2[N],cnt[N],tots;
Hash rand_Hash(){
	Hash h;
	h.h1=rng()%mod1;
	h.h2=rng()%mod2;
	if(!h.h1)h.h1=1;
	if(!h.h2)h.h2=1;
	return h;
}
Hash add(Hash a,Hash b) {
	Hash c;
	c.h1=a.h1+b.h1;
	if(c.h1>=mod1)c.h1-=mod1;
	c.h2=a.h2+b.h2;
	if(c.h2>=mod2)c.h2-=mod2;
	return c;
}
Hash mul(Hash a,Hash b) {
	Hash c;
	c.h1=1ll*a.h1*b.h1%mod1;
	c.h2=1ll*a.h2*b.h2%mod2;
	return c;
}
bool same(Hash a,Hash b){
	return a.h1==b.h1&&a.h2==b.h2;
}
int ord[N],tot;
int col[N],co;
ll ans;
int vis[N],tag;
struct node{
	int u;
	ll d;
};
bool operator<(const node &x,const node &y){
	return x.d>y.d;
}
bool operator<(const Edge2 &x,const Edge2 &y){
	return x.v<y.v;
}
bool operator==(const Edge2 &x,const Edge2 &y){
	return x.v==y.v;
}
set<pair<int,int>>s;
void dijkstra(int s,ll dis[]){
	for(int i=1;i<=n;i++){
		dis[i]=INF;
	}
	dis[s]=0;
	priority_queue<node>q;
	q.push({s,0});
	while(!q.empty()){
		int u=q.top().u;
		ll d=q.top().d;
		q.pop();
		if(d!=dis[u])continue;
		for(auto e:G[u]){
			if(dis[e.v]>dis[u]+e.w){
				dis[e.v]=dis[u]+e.w;
				q.push({e.v,dis[e.v]});
			}
		}
	}
}
bool cmp(const int &x,const int &y){
	return dis1[x]<dis1[y];
}
void dfs(int u,Hash h,int st,int &c){
	if(col[u]==co)return;
	col[u]=co;
	if(vis[u]==st&&same(cnt[u],tots))return;
	if(!same(cnt[u],tots)&&same(cnt[u],h))c++;
	for(auto e:G2[u]){
		dfs(e.v,h,st,c);
	}
}
void dfs2(int u,int st){
	if(vis[u]==st)return;
	vis[u]=st;
	for(auto e:G2[u]){
		dfs2(e.v,st);
	}
}
int c1,c2;
int main() {
	cin>>n>>m>>S>>T;
	for(int i=1;i<=m;i++){
		int u,v;
		ll w;
		cin>>u>>v>>w;
		G[u].push_back({v,w});
		G[v].push_back({u,w});
	}
	dijkstra(S,dis1);
	dijkstra(T,dis2);
    if(dis1[T]==INF){
        return cout<<1ll*n*(n-1)/2,0;
    }
	for(int i=1;i<=n;i++){
		for(auto e:G[i]){
			if(dis1[i]+e.w==dis1[e.v]&&dis1[i]+e.w+dis2[e.v]==dis1[T]){
				G2[i].push_back({e.v,{0,0}});
			}
		}
		sort(G2[i].begin(),G2[i].end());
		G2[i].erase(unique(G2[i].begin(),G2[i].end()),G2[i].end());
		for(auto &tmp:G2[i]){
			tmp.w=rand_Hash();
		} 
	}
	for(int i=1;i<=n;i++){
		if(dis1[i]+dis2[i]==dis1[T]){
			ord[++tot]=i;
		}
	}
	sort(ord+1,ord+1+tot,cmp);
	dp1[S].h1=dp1[S].h2=1;
	for(int i=1;i<=tot;i++){
		int u=ord[i];
		for(auto e:G2[u]){
			dp1[e.v]=add(dp1[e.v],mul(dp1[u],e.w));
		}
	}
	dp2[T].h1=dp2[T].h2=1;
	for(int i=tot;i>=1;i--){
		int u=ord[i];
		for(auto e:G2[u]){
			dp2[u]=add(dp2[u],mul(dp2[e.v],e.w));
		}
	}
	tots=dp1[T];
	for(int i=1;i<=n;i++){
		cnt[i]=mul(dp1[i],dp2[i]);
	}
	for(int i=1;i<=n;i++){
		if(same(cnt[i],tots))c1++;
		if(same(cnt[i],{0,0}))c2++;
	}
	ans=1ll*c1*c2;
	for(int L=1;L<=n;L++){
		if(G2[L].size()!=2)continue;
		int u1=G2[L][0].v,u2=G2[L][1].v;
		Hash tmp=add(cnt[u1],cnt[u2]);
		Hash tmp1=mul(dp1[L],dp2[u1]);
		Hash tmp2=mul(dp1[L],dp2[u2]);
		if(!same(tmp,tots))continue;
		if(s.count({u1,u2}))continue;
		c1=c2=0;
		tag++,dfs2(u2,tag);
		co++,dfs(u1,cnt[u1],tag,c1);
		tag++,dfs2(u1,tag);
		co++,dfs(u2,cnt[u2],tag,c2);
		ans+=1ll*c1*c2;
		s.insert({u1,u2});
	}
	cout<<ans;
	return 0;
}
```
:::
