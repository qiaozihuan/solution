考虑 $S,T$ 能到达的都是包括自己的连通块，当这两个连通块不交的时候是简单贪心，有交的话，考虑为什么贪心不对，假设一个点 $dis_{1,i}<dis_{2,i}$，第一次的时候代价是 $dis_{1,i}$ ，第二次的时候代价不是 $dis_{2,i}$ 而是 $dis_{2,i}-dis_{1,i}$，这个玩意在序列上是[一道经典题](https://www.luogu.com.cn/problem/CF436E)，但显然不能直接套到树上，为什么呢？因为树限制了选的先后顺序，这里有一个重要观察：如果能满足父亲权值小于儿子，那么这个限制等价于不存在。事实上，当两者连通块有交的时候说明**两者的路径上的点都被选过至少一次了**，我们考虑路径上的类似“中点”（即左边 $dis_{1,i} \le dis_{2,i}$，右边反之），容易知道如果我们确定路径都被选过至少一次了，那么中点两边都能无视刚才的限制，可以套用刚才那个题的贪心，如果不是都选过一次，就是两者连通块不交，简单贪心。

 宣传一下 [0htoai 提供的原题贪心做法](https://www.luogu.com.cn/blog/hanhan-zz/cf436e-cardboard-box-ti-xie)。
 
```cpp
#include<bits/stdc++.h>
using namespace std;
int T;
typedef long long ll;
const int maxn=6e5+5;
int n,x,y;
ll k;
ll dis1[maxn],dis2[maxn];
struct Edge{
	ll w;
	int v,nxt;
}e[maxn];
int cnt,h[maxn];
void add(int u,int v,ll w){
	e[++cnt].v=v;
	e[cnt].w=w;
	e[cnt].nxt=h[u];
	h[u]=cnt;
}
void dfs1(int u,int fa){for(int i=h[u];i;i=e[i].nxt){int v=e[i].v;if(v==fa)continue;dis1[v]=dis1[u]+e[i].w;dfs1(v,u);}}
void dfs2(int u,int fa){for(int i=h[u];i;i=e[i].nxt){int v=e[i].v;if(v==fa)continue;dis2[v]=dis2[u]+e[i].w;dfs2(v,u);}}
struct node{
	int u,tp;
	ll x;
};
priority_queue<node>q;
inline bool operator <(node a,node b){	
//	if(a.x==b.x)return a.tp>b.tp;
	return a.x>b.x;
}
int dep[maxn],fath[maxn];
void dfs(int u,int fa){
	dep[u]=dep[fa]+1;fath[u]=fa;
	for(int i=h[u];i;i=e[i].nxt){
		int v=e[i].v;
		if(v==fa)continue;
		dfs(v,u);
	}
}
int path[maxn],tot,tmp1[maxn],tmp2[maxn];
void getpath(int x,int y){
	tot=0;
	if(dep[x]<dep[y])swap(x,y);
	while(dep[x]>dep[y])path[++tot]=x,x=fath[x];
//	cout<<x<<" "<<y<<endl;
	int t1=0,t2=0,lca;
	while(x!=y){
		tmp1[++t1]=x;
		tmp2[++t2]=y;
		x=fath[x],y=fath[y];
	}
	for(int i=1;i<=t1;i++)path[++tot]=tmp1[i];
	path[++tot]=x;
	for(int i=t2;i>=1;i--)path[++tot]=tmp2[i]; 
}
bool vis[maxn][2];
const ll inf=1e16;
int solve1(){
	ll tk=k;
	while(q.size())q.pop();
	q.push((node){x,1,0});
	q.push((node){y,2,0});
	int ct=0;
	while(q.size()){
		node t=q.top();
		q.pop();
//		cout<<tk<<" "<<t.u<<" "<<t.x<<endl;
		if(tk<t.x)return ct;
		tk-=t.x;
		ct++;
		int u=t.u;
		vis[u][t.tp]=1;
		for(int i=h[u];i;i=e[i].nxt){
			int v=e[i].v;
			if(vis[v][t.tp])continue;
			if(t.tp==1)q.push((node){v,t.tp,dis1[v]});
			else q.push((node){v,t.tp,dis2[v]});
		}		
	}
	return ct;
} 
priority_queue<node>q1,q2;
bool vis1[maxn],vis2[maxn];
bool vs[maxn],vv[maxn];
#define pop1 while(q1.size()&&vis2[q1.top().u])q1.pop();	
#define pop2 while(q2.size()&&vis1[q2.top().u])q2.pop();
inline ll solve2(bool type){
	int ct=0;
	for(int i=1;i<=tot;i++)vs[path[i]]=1;
	while(q1.size())q1.pop();
	while(q2.size())q2.pop();
	for(int i=1;i<=n;i++){
		vv[i]=0;
		if(vs[i])continue;
		q1.push((node){i,1,min(dis1[i],dis2[i])});
//		cout<<min(dis1[i],dis2[i])<<"----"<<i<<endl;
		q2.push((node){i,2,max(dis1[i],dis2[i])});
	}
	for(int i=1;i<=n;i++)vis1[i]=vis2[i]=0; 
	ll tk=k;
	if(type)q1.push((node){0,0,0});
	for(int i=1;i<=tot;i++){ 
		ct++;
		tk-=min(dis1[path[i]],dis2[path[i]]);
		q1.push((node){path[i],1,labs(dis2[path[i]]-dis1[path[i]])});
//		cout<<path[i]<<":"<<i<<endl;
//		vis2[]
	}
//	cout<<ct<<" "<<tk<<endl;
//	vis2[0]=1;
	if(tk<0)return -inf;
	while(1){
//		cout<<tk<<endl;
		pop1;pop2;
		if(!q1.size()&&!q2.size())break;
		ll x1,x2,x3,c1=0,c2=0,c3=0;
		int id1=0,id2=0,id3=0;
		if(q1.size())x1=q1.top().x,id1=q1.top().u,c1=q1.top().tp,q1.pop();
		else x1=inf;
		pop1;
		if(q1.size())x2=q1.top().x,id2=q1.top().u,c2=q1.top().tp,q1.pop();
		else x2=inf;
		if(q2.size())x3=q2.top().x,id3=q2.top().u,c3=q2.top().tp,q2.pop();
		else x3=inf; 
		if(x3<x1+x2){		
			tk-=x3;
			if(tk<0)return ct;
			vis2[id3]=1;
//			cout<<id3<<":"<<c3<<" ";
//			if(c3)cout<<id3<<endl;
			ct+=c3;
			q1.push((node){id1,c1,x1});
			q1.push((node){id2,c2,x2});
//			upd(id3);
		}
		else{
			tk-=x1;tk-=x2;
			if(tk<0)return ct;
//			cout<<id1<<":"<<c1<<" "<<id2<<":"<<c2<<" ";
//			if(c1)cout<<id1<<endl;
//			if(c2)cout<<id2<<endl;
			ct+=c1;ct+=c2;
			vis1[id1]=vis1[id2]=1;
			q2.push((node){id3,c3,x3});
			if(!vv[id1]&&!vis2[id1]&&!vs[id1]&&id1)q1.push((node){id1,c1,labs(dis2[id1]-dis1[id1])}),vv[id1]=1;
			if(!vv[id2]&&!vis2[id2]&&!vs[id2]&&id2)q1.push((node){id2,c2,labs(dis2[id2]-dis1[id2])}),vv[id2]=1;
		}
	}
	return ct;
}
int max_score(int N, int X, int Y, ll K,vector<int> U, vector<int> V, vector<int> W){
		n=N;x=X;y=Y;k=K;
		x++;y++;
		for(int i=1;i<=n;i++)h[i]=vis[i][0]=vis[i][1]=vs[i]=0;
		cnt=0;
		for(int i=1;i<n;i++){
			int u,v;
			ll w;
			u=U[i-1];
			v=V[i-1];
			w=W[i-1];
			u++;v++;
			add(u,v,w);
			add(v,u,w);
		}
		dis1[x]=dis2[y]=0;
		dfs1(x,0);dfs2(y,0);dfs(1,0);
		int ans=solve1();
		getpath(x,y);
		ans=max(ans,(int)solve2(0));
//		cout<<ans<<endl;
		ans=max(ans,(int)solve2(1));return ans;
}  
```
