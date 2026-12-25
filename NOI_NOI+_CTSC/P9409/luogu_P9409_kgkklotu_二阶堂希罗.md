这个毛绒玩具像定时炸弹一样，每个时刻都不能留在身上，这让我们想到什么？网络流！

毛绒玩具像流量一样，每次不能留在原地，必须流出去。

再加上每个时刻小朋友身上只能有一个毛绒玩具，想到拆点限流。总体上，我们的点数是 $(t+1) \times n \times 2$，为什么拆出的时间是 $t+1$？最后 $t$ 时刻之后所有人玩具持有情况也必须考虑。

那么对于 $t$ 时刻的图中的一条边 $x,y$，我们将 $t$ 时刻 $x$ 的出点向 $t+1$ 时刻 $y$ 的入点连一条流量为 $1$ 的边，同理我们将 $t$ 时刻 $y$ 的出点向 $t+1$ 时刻 $x$ 的入点连一条流量为 $1$ 的边。

最后，我们从源点向 $1$ 时刻每个入点连一条流量为 $1$ 的边，从 $t+1$ 时刻每个出点向汇点连一条流量为 $1$ 的边。

跑一边最大流即是答案。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<queue>
#define int long long
#define PII pair<int,int>
using namespace std;
int t,n,m,q,S,T,dis[1000005],now[1000005],ans,vis[1000005];
struct edge{
    int x,v,id;
};
struct node{
    int x,y,r,s;
}p[1000005];
vector<edge>s[1000005];
bool bfs(){
    for(int i=1;i<=T;i++) dis[i]=1e18;
    dis[S]=0;now[S]=0;
    queue<int>q;q.push(S);
    while(q.size()){
        int x=q.front();q.pop();
        for(int i=0;i<s[x].size();i++){
            int y=s[x][i].x,w=s[x][i].v;
            if(w>0&&dis[y]==1e18){
                q.push(y);now[y]=0;dis[y]=dis[x]+1;
                if(y==T) return 1;
            }
        }
    }
    return 0;
}
int dfs(int x,int sum){
    if(x==T) return sum;
    int k,res=0;
    for(int i=now[x];i<s[x].size();i++){
        if(sum==0) break;
        now[x]=i;
        int y=s[x][i].x,w=s[x][i].v,id=s[x][i].id;
        if(w>0&&dis[y]==dis[x]+1){
            k=dfs(y,min(sum,w));
            s[x][i].v-=k;s[y][s[x][i].id].v+=k;
            res+=k;sum-=k;
        }
    }
    if(res==0) dis[x]=0;
    return res;
}
void add(int x,int y,int w){
    s[x].push_back({y,w,(int)s[y].size()});
    s[y].push_back({x,0,(int)s[x].size()-1});
}
signed main(){
    cin>>t>>n;S=(t+1)*n*2+1,T=(t+1)*n*2+2;
    for(int op=1;op<=t;op++){
        cin>>m;
        for(int i=1;i<=m;i++){
            int x,y;cin>>x>>y;
            add(((op-1)*n+x)*2,(op*n+y)*2-1,1);
            add(((op-1)*n+y)*2,(op*n+x)*2-1,1);
        }
    }
    for(int op=1;op<=t+1;op++){
        for(int i=1;i<=n;i++) add(((op-1)*n+i)*2-1,((op-1)*n+i)*2,1);
    }
    for(int i=1;i<=n;i++) add(S,2*i-1,1),add((t*n+i)*2,T,1);
    while(bfs()){
        ans+=dfs(S,1e18);
    }
    cout<<ans<<endl;
    return 0;
}
```
