这题千万别想歪了……

数据范围就这么点，然后一眼看过去也不是什么爆搜或者状压 dp 之类的，就想想能不能建出网络流模型。

很明显一个点要么是黑点要么是白点，我们钦定 $s$ 为黑点部分，$t$ 为白点部分，那么这题就是一个典型的最小割模型。

但是这题并没有一个显然的最小割模型构建方式，考虑放弃 $s$ 和 $t$ 的身份，直接从最大流考虑。

我们钦定一个格子为黑色，就相当于在网络流中使这条边满流（贡献了一个黑色格子），这样设 $i$ 为第 $i$ 行，$i+n$ 为第 $i$ 列，那么我们就可以得出建边方式：

1. $s\to i$ 建流量为 $a_i$，费用为 $1$ 的边。
2. $i+n\to t$ 建流量为 $b_i$，费用为 $1$ 的边。

这样满流的时候第 $i$ 行的总流量是 $a_i$，第 $i$ 列的总流量是 $b_i$，满足题意。

根据定义，我们可以得到：对于每个格子 $(i,j)$，从 $i$ 到 $j+n$ 连流量为 $1$，费用为 $p_{i,j}\div 100$ 的边。

让选择的点权值之积最大，就是使满流的时候费用最大，所以跑最大费用最大流。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=501,inf=1e9;
int n,m,s,t,p[N][N],a[N],b[N],ans[N][N],mcmf[N];
double dis[N];
struct node{
    int v,w,l;
    double f;
};
vector<node>G[N];
PII now[N];
bool bfs(){
    for(int i=1;i<=t;i++) dis[i]=-inf;
    queue<int>q;
    q.push(s);
    dis[s]=0;
    now[s]={s,0};
    mcmf[s]=inf;
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int i=0;i<G[u].size();i++){
            int v=G[u][i].v;
			if(G[u][i].w&&dis[v]<dis[u]*G[u][i].f){
                q.push(v);
				now[v]={u,i};
                mcmf[v]=min(mcmf[u],G[u][i].w);
				dis[v]=dis[u]+G[u][i].f;
            }
        }
    }
	return dis[t]!=-inf;
}
signed main(){
    cin>>n>>m;
    s=n+m+1,t=n+m+2;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>p[i][j];
            G[i].push_back({j+n,1,G[j+n].size(),p[i][j]*0.01});
            G[j+n].push_back({i,0,G[i].size()-1,-p[i][j]*0.01});
        }
    }
    for(int i=1;i<=n;i++){
        cin>>a[i];
        G[s].push_back({i,a[i],G[i].size(),1});
        G[i].push_back({s,0,G[s].size()-1,-1});
    }
    for(int i=1;i<=m;i++){
        cin>>b[i];
        G[i+n].push_back({t,b[i],G[t].size(),1});
        G[t].push_back({i+n,0,G[i+n].size()-1,-1});
    }
    while(bfs()){
		int x=t;
		while(x!=s){
            int u=now[x].fi,v=now[x].se;
			G[u][v].w-=mcmf[t];
			G[x][G[u][v].l].w+=mcmf[t];
			x=G[x][G[u][v].l].v;
		}
    }
    for(int i=1;i<=n;i++){
        for(int j=0;j<G[i].size();j++){
            if(!G[i][j].w) ans[i][G[i][j].v-n]=1;
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++) cout<<ans[i][j];
        cout<<endl;
    }
}
```
