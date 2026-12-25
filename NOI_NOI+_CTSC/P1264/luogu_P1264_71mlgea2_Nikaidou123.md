### 初步分析

首先，我们考虑**枚举**所有点，判断其能否夺冠。为了让一个队伍得冠，我们让它赢的场数尽量多，即每场比赛尽量赢，就可以获得 $all=w_i+\sum_{j=1}^na_{ij}$ 场胜利，这样肯定是最优的。

为了让它夺冠，其他队伍赢的场数不能比它多，后面赢的上界最多是 $all-w_j$ 场。同时，还要看每支队伍赢的场数是否合法。对于两个队 $i,j$ 之间的比赛，我们只需用限制只有 $a_{ij}$ 场比赛胜利即可。

### 完整解法

有这么多限制，我们考虑用**网络流**来处理。对于每一次枚举，首先建模成图，显然，我们从源点到比赛节点连出一条容量为 $a_{ij}$ 的边，代表这两个队间的比赛最多有 $a_{ij}$ 场胜利；然后再分别从比赛节点向 $i,j$ 各连一条容量为 $a_{ij}$ 的边，代表在这类比赛中，队伍最多只能增加 $a_{ij}$ 场胜利；然后再从每个队伍 $i$ 到汇点连出一条容量为 $all-w_i$ 的边，代表此队伍获胜的**总场数**不能超过预定的冠军队伍。

剩下的跑一边网络流即可，判断一下最大流是否等于总比赛数。

### 参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;

constexpr int N=1005,M=1e4+5,inf=1e9+7;
int n,d,sum,s,t;
int w[N],a[N][N],lev[N];
class star{
public:
	int cnt;
	int cur[N],head[N],to[M],w[M],nt[M];
	void addedge(int u,int v,int cap){
		to[cnt]=v,w[cnt]=cap,nt[cnt]=head[u],head[u]=cnt++;
		to[cnt]=u,w[cnt]=0,nt[cnt]=head[v],head[v]=cnt++;
	}
	void fresh(){ memcpy(cur,head,sizeof(cur));}
	void clear(){ cnt=2,memset(head,0,sizeof(head));}
}E;

int id(int i,int j){ return i*n+j;}

int bfs(){
	memset(lev,0,sizeof(lev)); lev[s]=1;
	queue<int>q; q.push(s);
	for(;!q.empty();){
		int u=q.front(); q.pop();
		for(int i=E.head[u];i;i=E.nt[i]){
			int v=E.to[i],w=E.w[i];
			if(w&&!lev[v]){
				lev[v]=lev[u]+1;
				if(v==t) return 1;
				q.push(v);
			}
		}
	}
	return 0;
}

int dfs(int u,int flow){
	if(u==t) return flow;
//	cout<<u<<endl; 
	int res=flow;
	for(int &i=E.cur[u];i;i=E.nt[i]){
		int v=E.to[i],w=E.w[i];
		if(w&&lev[v]==lev[u]+1){
			int k=dfs(v,min(res,w));
			if(!k) lev[v]=0;
			res-=k;
			E.w[i]-=k,E.w[i^1]+=k;
			if(!res) break;
		}
	}
	return flow-res;
}

int dinic(){
	int flow=0;
	for(;bfs();){
		E.fresh();
		flow+=dfs(s,inf);
	}
	return flow;
}

int main(){
	cin>>n; s=n*(n+1)+1,t=n*(n+1)+2;
	for(int i=1;i<=n;i++) cin>>w[i]>>d;
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) cin>>a[i][j],sum+=a[i][j];
//	cout<<sum<<endl;
	for(int i=1;i<=n;i++){
		E.clear();
		int all=w[i],f=0;
		for(int j=1;j<=n;j++) all+=a[i][j];
		for(int j=1;j<=n;j++){
			if(i==j) continue;
            if(all<w[j]){ f=1;continue;}//这里要先判断是否有负流量
			E.addedge(j,t,all-w[j]);
			for(int k=1;k<j;k++){
				if(i==k) continue;
				E.addedge(s,id(j,k),a[j][k]);
				E.addedge(id(j,k),j,a[j][k]);
				E.addedge(id(j,k),k,a[j][k]); 
			}
		}
		// cout<<dinic()<<endl; 
		// cout<<dinic()<<" "<<sum-2*all+2*w[i]<<endl; 
		if(2*dinic()==sum-2*all+2*w[i]&&!f) cout<<i<<" ";
	}
}
```

### 复杂度分析

对于每个节点，我们都要做一次网络流，那么我们的总复杂度就是 $\mathcal O(n^4)$ 的，轻松通过。
