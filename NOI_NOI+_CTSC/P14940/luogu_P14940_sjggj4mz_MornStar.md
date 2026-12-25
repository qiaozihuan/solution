## 思路

设最短时间为 $t$，则 $\forall t_i\ge t$，$t_i$ 满足条件，即答案具有单调性，考虑二分答案转化为判定性问题。

设当前二分到 $mid$。

考虑一个总用时为 $T_x$ 的路径，路径上载客量最小值为 $C_x$，则这条路径在 $mid$ 时间内可以运输的总人数为 $C_x\max\{0,(mid-T_x+1)\}$。

所以这个问题可以抽象成网络流，令一条边载客量为流量，用时为费用，去掉 $T_x>mid$ 的增广路，则总运输量可以表示为 $\sum\limits_{x\in flow}C_x\max\{0,(mid-T_x+1)\}=(mid+1)\sum\limits_{x\in flow}C_x-\sum\limits_{x\in flow}C_xT_x$。

考虑到要让总运输量最大，即 $C_x$ 尽可能大，$T_x$ 尽可能小，则令式子前半部分是最大流，后半部分是最小费用最大流，跑一遍费用流即可。

至于去掉 $T_x>mid$ 的路径，我们只需要记录每一条增广路的 $T_x$ 和 $C_x$，二分时枚举即可。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0;
#define NO() cout<<"NO\n",0;
#define Yes() cout<<"Yes\n",0;
#define No() cout<<"No\n",0;
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
const __int128 N=1005,M=20505,INF=0x3f3f3f3f3f3f3f3f;
//N: max of node num
//M: max of edge num
//T: the type of max_flow
//INF: max of max_flow
//eps: is used to check the val is 0 or not
template<int N,int M,typename T,const T INF=0x3f3f3f3f,const T eps=0>
struct MCMF{
	const T inf=INF;
	int vnum,s,t;
	vector<pair<T,T>>ans;
	//w: weight
	//c: cost
	struct edge{int to,pre;T w,c;}e[M<<1];
	int head[N],now[N],cnt=1;
	//use opt=1 to add undirected edge
	void add_edge(int u,int v,T w,T c,int opt=0){
		e[++cnt]={v,head[u],w,c};head[u]=cnt;
		e[++cnt]={u,head[v],w*opt,-c};head[v]=cnt;
	}
	T dis[N],pre[N];
	bool vis[N];
	queue<int>q;
	void set_information(int num,int _s,int _t){vnum=num,s=_s,t=_t;}
	void set_dis(){for(int i=1;i<=vnum;i++)	dis[i]=inf,pre[i]=0;}
	void clear(){cnt=1,clear_head(),set_information(0,0,0);}
	void clear_head(){for(int i=1;i<N;i++)	head[i]=0;}
	void clear_q(){while(!q.empty())	q.pop();}
	bool SPFA(){
		clear_q(),set_dis();
		dis[s]=0,vis[s]=1,now[s]=head[s];q.push(s);
		while(!q.empty()){
			int x=q.front();q.pop();
			vis[x]=0;
			for(int i=head[x];i;i=e[i].pre){
				edge &it=e[i];
				if(it.w>eps&&dis[it.to]>dis[x]+it.c){
					dis[it.to]=dis[x]+it.c;pre[it.to]=i;
					if(!vis[it.to])	q.push(it.to),now[it.to]=head[it.to],vis[it.to]=1;
				}
			}
		}
		return dis[t]!=inf;
	}
#define PTT pair<T,T>
	PTT dinic(int x,T flow){
		if(x==t){	ans.push_back({flow,dis[x]});return {flow,0};}
		vis[x]=1;
		T ret=0,cost=0;
		for(int i=now[x];i&&(flow>eps);i=e[i].pre){
			now[x]=i;
			edge &it=e[i],&rev=e[i^1];
			if(it.w>eps&&!vis[it.to]&&(dis[it.to]==dis[x]+it.c)){
				PTT k=dinic(it.to,min(flow,it.w));
				if(!k.fi)	dis[it.to]=inf;
				it.w-=k.fi,rev.w+=k.fi,flow-=k.fi,ret+=k.fi;
				cost+=it.c*k.fi+k.se;
			}
		}
		vis[x]=0;
		return {ret,cost};
	}
	PTT EK(){
		PTT ret={0,0};
		while (SPFA()){
			PTT tmp={INF,dis[t]};T tt=0;
			for(int i=t;i!=s;i=e[pre[i]^1].to)	tmp.fi=min(tmp.fi,e[pre[i]].w);
			for(int i=t;i!=s;i=e[pre[i]^1].to)	e[pre[i]].w-=tmp.fi,e[pre[i]^1].w+=tmp.fi,tt+=e[pre[i]].c*tmp.fi;
			ans.push_back(tmp);
//			cerr<<tmp.fi<<" "<<tmp.se<<"\n";
			tmp.se=tt;
			add(ret,tmp);
		}
		return ret;
	}
	PTT add(PTT x,PTT y){return {x.fi+y.fi,x.se+y.se};}
	PTT min_cost_max_flow(){
		PTT ret={0,0};
		while(SPFA())	ret=add(ret,dinic(s,INF));
		return ret;
	}
	bool check_full(){
		for(int i=head[s];i;i=e[i].pre){
			if(e[i].w>eps)	return 0;
		}
		return 1;
	}
	bool find(T lim,T ned){
		T tmp=0;
		for(auto it:ans){
//			cerr<<(ll)it.fi<<" "<<(ll)it.se<<"\n";
			if(it.se<=lim)	tmp+=(lim-it.se+1)*it.fi;
			if(tmp>=ned)	return 1;
		}
		return 0;
	}
};
MCMF<N,M,__int128,INF>dc;
ll n,m,c,u[N],v[N],t[N],l[N];
pair<ll,ll>tmp;
bool check(ll x){return dc.find(x,c);}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>m>>c;dc.set_information(n,1,n);
	for(ll i=1,u,v,t,l;i<=m;i++)	cin>>u>>v>>l>>t,dc.add_edge(u,v,l,t);
	tmp=dc.min_cost_max_flow();
	ll l=0,r=1e18;
	while(l<r){
		ll mid=(l+r)>>1;
		if(check(mid))	r=mid;
		else	l=mid+1;
	}
	cout<<l<<"\n";
}
```
