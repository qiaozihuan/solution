这题你要跟我说是对偶图那肯定秒切了，但是得对题意进行转化。

容易发现海拔只能是 $0,1$：

1. 先小再大或者先大（大于 $1$）再小的话高度差只可能更大，所以中间的部分只能是在 $0\sim1$ 中间。
2. 让体力和最少的办法就是减少高度差，很明显，有梯度的坡不如一个大坡简便，所以只有 $0,1$ 一定最优（不然为啥要保留到整数啊）。
3. 为了让高度差最小，我们应该让 $0,1$ 有且仅有两部分，这样能保证在每部分的内部没有高度差，进而降低体力和。
4. 我们需要让 $0$ 的部分靠近起点，$1$ 的部分靠近终点，这样就能保证每个人爬且只爬一次坡。

然后我们还能发现，在这种情况下，每个人爬且只爬一次高度为 $1$ 的坡。

那么我们就可以将问题转化为另一个问题：现在有一个连通图，想要分成两部分，求不让他们联通的需要割掉的边权值和。

显然可以最小割，然而我不会。

我们（其实只有我）发现这道题位于 accoders 的 `【省选基础 图论 平面图转对偶图】[Noi2010]海拔` 中，所以可以往对偶图上想。

因为每个人爬且只爬一次高度为 $1$ 的坡，所以边权不用动，直接建对偶图跑最短路就行。

建边的一般过程（其实就是这题）就是把原图的面转化成点，对原图的每条两点之间的边建一条垂直于该边的连接面的边，最上或左面一层连 $0$，最下或右面一层连 $n^2+1$。不会建对偶图的去 [P4001 [ICPC-Beijing 2006] 狼抓兔子](https://www.luogu.com.cn/problem/P4001)，哦对了，这题的建边比那题阳间不少（真的）。

代码：

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=1e5+1;
int n,u,v,w,dis[N],t;
bool vis[N];
priority_queue<PII,vector<PII>,greater<PII> >q;
vector<PII>G[N];
int main(){
    cin>>n;
    n++;
    t=n*n+1;
    for(int i=1;i<=n;i++){
        for(int j=1;j<n;j++){
            cin>>w;
            u=(i-2)*n+j,v=(i-1)*n+j;
            if(i==1) G[0].push_back({w,v});
            else if(i==n) G[u].push_back({w,t});
            else G[u].push_back({w,v});
        }
    }
    for(int i=1;i<n;i++){
        for(int j=1;j<=n;j++){
            cin>>w;
            u=(i-1)*n+j,v=u-1;
            if(j==1) G[u].push_back({w,t});
            else if(j==n) G[0].push_back({w,v});
            else G[u].push_back({w,v});
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<n;j++){
            cin>>w;
            u=(i-2)*n+j,v=(i-1)*n+j;
            if(i==1) G[v].push_back({w,0});
            else if(i==n) G[t].push_back({w,u});
            else G[v].push_back({w,u});
        }
    }
    for(int i=1;i<n;i++){
        for(int j=1;j<=n;j++){
            cin>>w;
            u=(i-1)*n+j,v=u-1;
            if(j==1) G[t].push_back({w,u});
            else if(j==n) G[v].push_back({w,0});
            else G[v].push_back({w,u});
        }
    }
    memset(dis,0x3f,sizeof dis);
    dis[0]=0;
    q.push({0,0});
    while(q.size()){
        int u=q.top().se;
        q.pop();
        if(vis[u]) continue;
        vis[u]=1;
        for(int i=0;i<G[u].size();i++){
            int v=G[u][i].se;
            if(dis[v]>dis[u]+G[u][i].fi){
                dis[v]=dis[u]+G[u][i].fi;
                if(!vis[v]) q.push({dis[v],v});
            }
        }
    }
    cout<<dis[t];
}
```
