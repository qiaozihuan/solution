还愿，两年半之后终于会了这个题。

区间加一减一使得区间有序看着就很差分，我们把他差分之后这个问题就变成了我们有若干种操作，第 $i$ 种操作可以拿出两个距离为 $x_i$ 的数，给其中一个 $+1$ 给另一个 $-1$。

然后这个过程可以抽象成网络流上流量的转移，相当于是在其中一个地方把一点流量输送到另外一个地方去了。

考虑我们的目标是让所有差分数组非负也就是说差分为负数的数都是需要他的绝对值这么多流量灌注他才行，而差分为正数的相当于就是有这么多流量要通过“操作”的桥梁去灌注差分为负数的点，而这也就是这个题中流量的意义。

然后这个题的建模就直接出来了，源点连差分为正的数，差分为负的数连汇点，流量为差分数组的绝对值，费用为 $0$，然后对于每个操作在满足这个操作限制的点对中连 $(\inf,c_i)$ 的边表示流量如果通过这个操作传输要从哪里到哪里，以及代价是多少。

对着这个跑费用流答案就出来了。

无解的判断就是看与汇点相连的边是否全部满流，如果是的话那就有解否则就无解。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m;
int diff[205];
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
   void clear(){
      for(int i=2;i<=cnt;i++){
         E[i]=0,nxt[i]=0,flow[i]=0,cost[i]=0;
      }
      for(int i=1;i<=n;i++){
         head[i]=0;
      }
      cnt=1;
      s=t=n=0;
      anscost=ansflow=0;
      return;
   }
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
		// printf("%lld %lld (%lld,%lld)\n",u,v,fl,co);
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

signed main(){
   scanf("%lld%lld",&n,&m);
   for(int i=1;i<=n;i++){
      scanf("%lld",&diff[i]);
   }
   G.s=n+2;
   G.t=n+3;
   G.n=n+3;
   for(int i=n;i>=1;i--){
      diff[i]-=diff[i-1];
      if(diff[i]>0){
         G.Add(G.s,i,diff[i],0);
      }
      else{
         G.Add(i,G.t,-diff[i],0);
      }
   }
   G.Add(G.s,n+1,1e9,0);
   for(int i=1;i<=m;i++){
      char opt;
      int len,cost;
      cin>>opt;
      scanf("%lld%lld",&len,&cost);
      if(opt=='+'){
         for(int st=1;st+len<=n+1;st++){
            int ed=st+len;
            G.Add(ed,st,1e9,cost);
         }
      }
      else{
         for(int st=1;st+len<=n+1;st++){
            int ed=st+len;
            G.Add(st,ed,1e9,cost);
         }
      }
   }
   G.dinic();
   for(int i=G.head[G.t];i;i=G.nxt[i]){
      int v=G.E[i];
      int flow=G.flow[i^1];
      if(flow){
         puts("-1");
         return 0;
      }
   }
   printf("%lld\n",G.anscost);
   return 0;
}
/*

*/
```
