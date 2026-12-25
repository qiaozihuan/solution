这题调 $inf$ 确实好烦阿（怒。
# 思路：

一开始没仔细看题，以为是所有奶牛的总时间最少....建了个图发现挂了。

如何使最后的到达的奶牛时间最少？直接建图跑是跑不出来的，我们无法确定现在更新的残量网络具体是那哪一批奶牛的移动时间，所以需要考虑多次建图。

如果允许的最后到达时间越长，那么可能到达雨棚的奶牛就越多。如果越短，那么到达雨棚的奶牛就会越少，满足单调性。

$n\le 200$，我们可以先用 floyd 求出全源最短路方便后续处理，时间复杂度 $\mathfrak{O}(n^3)$。

考虑二分答案，每一次我们二分出允许到达的最长时间，然后重新建图，如果有两点之间最短路小于当前 $mid$。那么两点之间建立一条流量为 $inf$ 的边，考虑朴素建图会出现多次经过边导致总长度错误，可以拆点解决这个问题。

最后把源点与每一个点的入点链接上流量等同于该田奶牛数的边，把汇点与每一个点的出点链接上流量等同于该雨棚容量的边，最后跑一下最大流判断是否所有奶牛都有棚子就好了。

# 坑点：

- 数据挺大的，记得开 long long。

- 注意二分最大值应当小于 floyd 初始最大值。

- 如果无法全部躲进牛棚，输出 $-1$。

- 记得清图。

# Code：

```cpp
#include<bits/stdc++.h>
#define inf 100000000000000000
using namespace std;
int n,m,s,t;
struct edge{
    int to,nxt;
    long long val;
}e[5200010];
long long dis[520][520];
long long head[5200010],tot=1,ine[5200010],oute[5200010];
inline void add(int u,int v,long long val){
    e[++tot].to=v;
    e[tot].nxt=head[u];
    e[tot].val=val;
    head[u]=tot;

    e[++tot].to=u;
    e[tot].nxt=head[v];
    e[tot].val=0;
    head[v]=tot;
}
long long sum,ans;
long long dep[5200010],now[5200010];
inline bool bfs(){
    queue<int>q;
    q.push(s);
    for(int i=1;i<=t;i++)dep[i]=inf;
    dep[s]=0;now[s]=head[s];
    while(!q.empty()){
        int x=q.front();q.pop();
        for(int i=head[x];i;i=e[i].nxt){
            int v=e[i].to;
            if(e[i].val&&dep[v]==inf){
                dep[v]=dep[x]+1;
                now[v]=head[v];
                q.push(v);
                if(v==t)return true;
            }
        }
    }
    return false;
}
inline long long dfs(int x,long long sum){
    if(x==t)return sum;
    long long res=0;
    for(int i=now[x];i&&sum;i=e[i].nxt){
        int v=e[i].to;now[x]=i;
        if(e[i].val&&dep[v]==dep[x]+1){
            long long k=dfs(v,min(e[i].val,sum));
            e[i].val-=k;
            e[i^1].val+=k;
            sum-=k;
            res+=k;
        }
    }
    return res;
}
inline void dinic(){
    while(bfs()){
        ans+=dfs(s,inf);
    }
}
inline bool check(long long time){
    memset(head,0,sizeof head);tot=1;ans=0;
    for(int i=1;i<=n;i++){
        add(s,i,ine[i]);
        add(i+n,t,oute[i]);
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(dis[i][j]<=time){
                add(i,j+n,inf);
            }
        }
    }
    dinic();
    // cout<<ans<<" "<<time<<endl;
    return (sum==ans);
}
int main(){
    cin>>n>>m;
    s=52013;t=52014;
    for(int i=1;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            dis[i][j]=dis[j][i]=inf;
        }
    }
    for(long long i=1;i<=n;i++){
        cin>>ine[i]>>oute[i];
        sum+=ine[i];
    }
    for(long long i=1,u,v,w;i<=m;i++){
        cin>>u>>v>>w;
        dis[u][v]=dis[v][u]=min(dis[u][v],w);
    }
    for(int k=1;k<=n;k++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
            }
        }
    }
    long long lef=0,rig=inf-1,qans=-1;
    while(lef<=rig){
        long long mid=lef+rig>>1;
        if(check(mid)){
            rig=mid-1;
            qans=mid;
        }
        else{
            lef=mid+1;
        }
    }
    cout<<qans<<endl;
}
```
