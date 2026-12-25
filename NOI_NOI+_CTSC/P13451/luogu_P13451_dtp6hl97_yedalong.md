[![](https://img.shields.io/badge/Luogu-P7233-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P7233) [![](https://img.shields.io/badge/Luogu-P13451-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P13451)

## Solution

下文提及的 $w_i$ 为某个基站的收益。

典型的最大权闭合子图。

把正的收益看成收益，把负的收益看成代价。把点分成两类。然后使用一个变量 $sum$ 来统计所有收益为正的收益和。

建图方式如下：  
1. 源点向收益为正的基站连边权为 $w_i$ 的边，并将 $sum$ 加上 $w_i$。
2. 收益为负的基站向汇点连边权为 $-w_i$ 的边。
3. 所有有依赖的基站之间连边权位正无穷的边。

然后答案就是 $sum$ 减去最大流。接下来我来讲一下为什么。

首先，这里的最大流其实是图的最小割。

先假设我们每个有收益的基站都能建，那么答案就是 $sum$。但是他们之间有依赖。建一个基站可能都有一定的代价。按照上面的方式建图后，我们发现代价和收益只能二选一。如果不建的话就是收益拿不到，相当于把第一类边割去，需要从 $sum$ 中扣除。如果建的话对应的代价也得付出，相当于把第二类边割去，额外产生花费。  
至于第三类边，只表示依赖关系，绝对不能割掉，因此边权设为正无穷。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=505;
const double eps=1e-8;
struct node{int u,v,w;};
int T,n,s,t=501,x[N],y[N],r[N],w,flag[N],d[N],sum;
vector<node> edges;
vector<int> e[505];
queue<int> q;
void add(int u,int v,int w){
    edges.push_back({u,v,w});
    edges.push_back({v,u,0});
    e[u].push_back(edges.size()-2);
    e[v].push_back(edges.size()-1);
}
double dist(int a,int b,int c,int d){return sqrt((a-c)*(a-c)+(b-d)*(b-d));}
bool bfs(){
    memset(d,0,sizeof d);
    while(!q.empty()) q.pop();
    q.push(s),d[s]=1;
    while(!q.empty()){
        int u=q.front();q.pop();
        for(auto to:e[u]){
            int v=edges[to].v;
            if(!d[v]&&edges[to].w){
                d[v]=d[u]+1;
                q.push(v);
                if(v==t) return 1;
            }
        }
    }
    return 0;
}
int dfs(int u,int flow){
    if(u==t) return flow;
    int sum=0;
    for(int i = flag[u];i<e[u].size();i++){
        int v=edges[e[u][i]].v;
        flag[u]=i;
        if(d[v]==d[u]+1&&edges[e[u][i]].w){
            int tmp=dfs(v,min(flow,edges[e[u][i]].w));
            flow-=tmp,sum+=tmp,edges[e[u][i]].w-=tmp,edges[e[u][i]^1].w+=tmp;
            if(!flow) break;
        }
    }
    if(!sum) d[u]=-1;
    return sum;
}
int dinic(){
    int ans=0;
    while(bfs()){
        memset(flag,0,sizeof flag);
        ans+=dfs(s,1e18);
    }
    return ans;
}
void input(){
    scanf("%lld",&n);
    for(int i = 1;i<=n;i++){
        scanf("%lld%lld%lld%lld",&x[i],&y[i],&r[i],&w);
        if(w>=0) add(s,i,w),sum+=w;
        else add(i,t,-w);
    }
    for(int i= 1;i<=n;i++)
        for(int j = 1;j<=n;j++)
            if(i!=j&&dist(x[i],y[i],x[j],y[j])-r[i]<eps)
                add(i,j,1e9);
}
void solve(int id){
    edges.clear(),sum=0;
    for(int i = s;i<=t;i++) e[i].clear();
    input();
    printf("Case #%lld: %lld\n",id,sum-dinic());
}
signed main(){
    scanf("%lld",&T);
    for(int i = 1;i<=T;i++) solve(i);
    return 0;
}
