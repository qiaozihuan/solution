### [P6976 [NEERC 2015] Distance on Triangulation](https://www.luogu.com.cn/problem/P6976)

#### solution

因为给出的图是一个三角剖分，所以当我们拉出一条边以它为分界线，一定可以把这张图分为点集（除了这条边本身）互相独立的两部分。相当于两个独立子问题。

于是考虑分治。$dvd(Q,P,E)$ 表示当前分治到的询问集合为 $Q$，点集为 $P$，边集为 $E$。

选出一条边后，这张图上询问的答案被分为了“经过这条边的端点”和“不经过这条边端点”两种情况。

“经过”的部分显然可以直接从该边的两端点进行 bfs，求出答案。“不经过”在子问题中考虑。

显然，选择的边应该是分出两个点集大小较大值最小的一条边。因为这是一个按顺序编号的多边形，所以算这条边两边分别有几个点也是容易的。具体来说，假设选的边为 $(u,v)$（$u< v$），那么两个点集的编号范围分别为 $[1,u] \vee [v,n]$，$[u,v]$。可以做到 $O(1)$ 计算当前点集分别有几个点落在这两个范围内。

复杂度 $O(n\log n)$。

注意，分出的这两个集合**必须包含** $u,v$ 本身。

:::info[感性理解]
否则不能保证分出的点集是连通图。这样显然有问题，因为在不连通图中，不一定能找到一条边，使得两个点集较大值不超过原来的一半（即子问题规模并没有减半），时间复杂度无法得到保障。
:::

#### code

使用 vector 维护集合。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=100004,maxq=5e5+4;
inline void chkn(int &x,int y){x=min(x,y);}
int n,m,q;
struct EDGE{int u,v;};
vector <EDGE> ED;
struct Edge{int to,nxt;}edg[maxn<<2];
int hd[maxn],tt;
inline void add_(int u,int v){edg[++tt]={v,hd[u]},hd[u]=tt;}
inline void adde(int u,int v){ED[m++]={u,v};}
inline void ae(int u,int v){add_(u,v),add_(v,u);}
int id[maxn],dis[maxn];
void bfs(int s){
	queue <int> pq;dis[s]=0;
	pq.push(s);
	while(!pq.empty()){
		const int u=pq.front();pq.pop();
		for(int e=hd[u],v;e;e=edg[e].nxt){
			v=edg[e].to;if(dis[v]<=dis[u]+1) continue;
			dis[v]=dis[u]+1;pq.push(v);
		}
	}
}
vector <int> P;
struct Qnode{int X,Y,id;};
vector <Qnode> Q;
int ans[maxq];
int ql,qr;
inline bool iny(int x){return (id[x]<=ql||qr<=id[x]);}
inline bool ine(int x){return (ql<=id[x]&&id[x]<=qr);}
void dvd(const vector <Qnode> &o,const vector <int> &p,const vector <EDGE> &E){
	if(o.empty()||p.empty()||E.empty()) return;
	if(p.size()<=3){for(Qnode i:o) ans[i.id]=(i.X!=i.Y);return;}
	for(int i=p.size()-1;i>=0;i--) id[p[i]]=i;
	EDGE liz={0,0};int W=n,cur;
	for(EDGE e:E){
		ae(e.u,e.v);
		cur=id[e.v]-id[e.u];cur=max(cur+1,(int)p.size()-cur+1);
		if(cur<W) liz=e,W=cur;
	}
	for(int i:p) dis[i]=n;
	bfs(liz.u);
	for(Qnode i:o) if(~dis[i.X]&&~dis[i.Y]) chkn(ans[i.id],dis[i.X]+dis[i.Y]);
	for(int i:p) dis[i]=n;
	bfs(liz.v);
	for(Qnode i:o) if(~dis[i.X]&&~dis[i.Y]) chkn(ans[i.id],dis[i.X]+dis[i.Y]);
	tt=0;
	for(int i:p) hd[i]=0,dis[i]=-1;
	ql=id[liz.u],qr=id[liz.v];
	vector <Qnode> qx,qy;
	vector <int> px,py;
	vector <EDGE> Ex,Ey;
	for(Qnode i:o){
		if(!ans[i.id]) continue;
		if(iny(i.X)&&iny(i.Y)) qx.emplace_back(i);
		if(ine(i.X)&&ine(i.Y)) qy.emplace_back(i);
	} 
	for(int i:p){if(iny(i)) px.emplace_back(i);if(ine(i)) py.emplace_back(i);}
	for(EDGE i:E){
		if(iny(i.u)&&iny(i.v)) Ex.emplace_back(i);
		if(ine(i.u)&&ine(i.v)) Ey.emplace_back(i); 
	}
	dvd(qx,px,Ex);
	dvd(qy,py,Ey);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	ED.resize(n+n-3),P.resize(n);
	for(int i=1;i<n;i++) adde(i,i+1);adde(1,n);
	for(int i=n-3,u,v;i>=1;i--){cin>>u>>v;(u>v)&&(swap(u,v),1121);adde(u,v);}
	cin>>q;Q.resize(q);
	for(int i=0;i<q;i++){cin>>Q[i].X>>Q[i].Y;Q[i].id=i+1;ans[i+1]=(Q[i].X==Q[i].Y?0:n);}
	iota(P.begin(),P.end(),1);memset(dis,-1,sizeof(dis));
	dvd(Q,P,ED);
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
