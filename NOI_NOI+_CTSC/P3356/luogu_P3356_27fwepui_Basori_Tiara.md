不难，但是挺恶心人的。

考虑这个题比较板，看到他的限制条件：要求最大化机器人进传送点的数量并最大化收取石头数量，很容易就能想到费用流，而石头只能取一次的设计很容易就能破解。

首先把格子拆点，然后如果一个地方有石头，入点向出点连一条 $(1,-1)$ 的边表示这块石头只能由一个人来取一次，对于没障碍的锁有点，入点向出点都再连一条 $(\inf,0)$ 的边表示这个点可以随便走而不关乎代价。

然后相通的格子之间，出点向入点连边，跑一下费用流就好了。

但是这个题还要求输出方案，所以我们对于每个 $(i,j)$ 都记录一个新的编号 $id_{(i,j)}=(i-1)\times m+j$，然后在网络流上把所有非 $0$ 反向边拿出来建一张新图，然后乱搜增广路就行了，因为这个正着是增广路所以反着来无论怎么走哪怕只有还有一条边有一点流量都一定还会有增广路的，否则违反前提条件。

找到增广路后方向可以用编号判断，优先级是列比行高。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int k,n,m;
int mp[50][50];
int dx[2]={1,0};
int dy[2]={0,1};
class LTDZ{
	public:
	int dep[1000005];
	int E[1000005];
	int nxt[1000005];
	int head[1000005];
	int flow[1000005];
	bool in[1000005];
	int pos[1000005];
	int cost[1000005];
	int cnt=1;
	int s,t,n;
	void addedge(int u,int v,int fl,int co){
		cnt++;
		E[cnt]=v;
		flow[cnt]=fl;
		cost[cnt]=co;
		nxt[cnt]=head[u];
		head[u]=cnt;
		return;
	}
	void Add(int u,int v,int fl,int co){
		addedge(u,v,fl,co);
		addedge(v,u,0,-co);
		return;
	}
	bool SPFA(){
		queue<int> q;
		q.push(s);
		for(int i=1;i<=n;i++){
			dep[i]=1e16;
		}
		dep[s]=0;
		in[s]=true;
		while(!q.empty()){
			int t=q.front();
			q.pop();
			in[t]=false;
			for(int i=head[t];i;i=nxt[i]){
				int v=E[i];
				int fl=flow[i];
				int co=cost[i];
				if(fl&&dep[t]+co<dep[v]){
					dep[v]=dep[t]+co;
					if(!in[v]){
						q.push(v);
						in[v]=true;
					}
				}
			}
		}
		return dep[t]<10000000000000000;
	}
	bool vis[1000005];
	int ansflow,anscost;
	int dfs(int cur,int mini,int Pre){
		vis[cur]=true;
		if(cur==t){
			ansflow+=mini;
			return mini;
		}
		int fl=0;
		for(int i=pos[cur];i;i=nxt[i]){
			pos[cur]=i;
			if(i==Pre)continue;
			int v=E[i];
			int F=flow[i];
			int C=cost[i];
			if(F&&dep[cur]+C==dep[v]&&(v==t||!vis[v])){
				int tmp=dfs(v,min(mini-fl,F),i^1);
				if(tmp){
					flow[i]-=tmp;
					flow[i^1]+=tmp;
					fl+=tmp;
					anscost+=tmp*C;
					if(fl==mini){
						break;
					}
				}
			}
		}
		vis[cur]=false;
		return fl;
	}
	void dinic(){
		while(SPFA()){
			do{
				for(int i=1;i<=n;i++){
					vis[i]=false;
					pos[i]=head[i];
				}
				dfs(s,1e16,0);
			}while(vis[t]);
		}
		return;
	}
}G;
vector<int> need[50][50];
struct node{
   int v,flow;
};
vector<node>ljb[100005];
void dfs(int cur,int id){
   for(int i=0;i<ljb[cur].size();i++){
      int v=ljb[cur][i].v;
      int flow=ljb[cur][i].flow;
      if(!flow)continue;
      ljb[cur][i].flow--;
      dfs(v,id);
      if(v==cur-1){
         printf("%lld %lld\n",id,1ll);
      }
      else{
         printf("%lld %lld\n",id,0ll);
      }
      return;
   }
   return;
}
signed main(){
   scanf("%lld",&k);
   scanf("%lld%lld",&m,&n);
   for(int i=1;i<=n;i++){
      for(int j=1;j<=m;j++){
         scanf("%lld",&mp[i][j]);
      }
   }
   for(int i=1;i<=n;i++){
      for(int j=1;j<=m;j++){
         int now=(i-1)*m+j;
         if(mp[i][j]==2){
            G.Add(now,now+n*m,1,-1);
         }
         if(mp[i][j]^1)G.Add(now,now+n*m,1e9,0);
      }
   }
   for(int i=1;i<=n;i++){
      for(int j=1;j<=m;j++){
         if(mp[i][j]==1)continue;
         for(int k=0;k<2;k++){
            int xx=i+dx[k];
            int yy=j+dy[k];
            if(xx>n||yy>m)continue;
            if(mp[xx][yy]==1){
               continue;
            }
            int now=(i-1)*m+j;
            int nxt=(xx-1)*m+yy;
            G.Add(now+n*m,nxt,1e9,0);
         }
      }
   }
   G.s=2*n*m+1;
   G.t=2*n*m+2;
   G.n=2*n*m+2;
   G.Add(G.s,1,k,0);
   G.Add(2*n*m,G.t,k,0);
   G.dinic();
   for(int i=1;i<=n;i++){
      for(int j=1;j<=m;j++){
         int now=(i-1)*m+j;
         for(int j=G.head[now];j;j=G.nxt[j]){
            int v=G.E[j];
            if(v<=n*m||v>2*n*m)continue;
            if(v==now+n*m)continue;
            if(G.flow[j]==0)continue;
            ljb[now].push_back(node{v-n*m,G.flow[j]});
         }
      }
   }
   int ans=G.ansflow;
   int pos=0;
   while(ans--){
      dfs(n*m,++pos);
   }
   return 0;
}
```
