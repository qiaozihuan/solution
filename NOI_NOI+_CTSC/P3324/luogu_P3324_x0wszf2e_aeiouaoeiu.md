先二分时间 $x$，那么可以看作每个武器有 $xB_i$ 的能量，可以任意分配给可以攻击的机器人。

那么就是很明显的网络流了。源点连向每个武器，容量 $xB_i$；每个武器连向可以攻击的机器人，容量 $\infty$；每个机器人连向汇点，容量 $A_i$。检查最大流是否达到 $\sum A_i$ 即可。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mkt make_tuple
#define pob pop_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=207,ee=1e18;
ll n,m,a[maxn],b[maxn],stt[maxn][maxn],tot;
ll H[maxn],cur[maxn],ent=1,dep[maxn];
db ans;
struct Edge{ll v,nxt; db c,f;}edge[maxn*maxn];
void addedge(ll u,ll v,db w){
	edge[++ent]=Edge{v,H[u],w,0},H[u]=ent;
	edge[++ent]=Edge{u,H[v],0,0},H[v]=ent;
}
bool bfs(void){
	for(ll i=0;i<=n+m+1;i++) dep[i]=0;
	queue<ll> q;
	dep[0]=1,q.push(0);
	for(ll u,v;!q.empty();){
		u=q.front(),q.pop();
		for(ll i=H[u];i;i=edge[i].nxt){
			v=edge[i].v;
			if(dep[v]||edge[i].c<=edge[i].f) continue;
			dep[v]=dep[u]+1,q.push(v);
		}
	}
	return dep[n+m+1];
}
db dfs(ll u,db flow){
	if(flow==0||u==n+m+1) return flow;
	ll v;
	db now=flow,d;
	for(ll &i=cur[u];i;i=edge[i].nxt){
		v=edge[i].v;
		if(dep[v]==dep[u]+1&&(d=dfs(v,min(now,edge[i].c-edge[i].f)))){
			now-=d,edge[i].f+=d,edge[i^1].f-=d;
			if(now==0) return flow;
		}
	}
	return flow-now;
}
db dinic(void){
	db res=0;
	for(;bfs();){
		for(ll i=0;i<=n+m+1;i++) cur[i]=H[i];
		res+=dfs(0,1e8);
	}
	return res;
}
bool check(db x){
	for(ll i=2;i<=ent;i++) edge[i].f=0;
	for(ll i=1;i<=m;i++) edge[i*2].c=x*b[i];
	return dinic()>=tot;
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    cin>>n>>m;
    for(ll i=1;i<=n;i++) cin>>a[i],tot+=a[i];
    for(ll i=1;i<=m;i++) cin>>b[i];
    for(ll i=1;i<=m;i++)for(ll j=1;j<=n;j++) cin>>stt[i][j];
    for(ll i=1;i<=m;i++) addedge(0,i,0);
    for(ll i=1;i<=m;i++)for(ll j=1;j<=n;j++){
    	if(!stt[i][j]) continue;
    	addedge(i,m+j,ee);
    }
    for(ll i=1;i<=n;i++) addedge(m+i,n+m+1,a[i]);
    for(db l=0,r=5e6,mid;r-l>=1e-5;){
    	mid=(l+r)/2;
    	if(check(mid)) ans=r=mid;
    	else l=mid;
    }
    cout<<fixed<<setprecision(20)<<ans<<"\n";
    return 0;
}
```
:::
