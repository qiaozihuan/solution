经典的图论建模题目，考虑转化为最小割，最小割代表通过划分所损失的最小评分。那么最后的答案就是所有 $VA_i,VB_i,EA_i,EB_i$ 之和减去最小割。

首先，我们的源点和汇点是 $1,n$，对于 $2$ 到 $n-1$ 这些点，首先从 $1$ 向每个点连流量为 $VA_i$ 的边，每个点再向 $n$ 连流量为 $VB_i$ 的边，代表每个点被划入王国的贡献。

接下来考虑 $m$ 条边的贡献。首先考虑一条边连接的两个点 $x,y$ 被划入同一个王国的贡献。我们建一个新的点，由源点向他连一条流量为 $EA_i$ 的边，他向 $x,y$ 分别连一条流量为无穷的边。由于无穷的边不会被割掉，所以只有源点与 $x,y$ 同处于一个王国时，$EA_i$ 这条边才不会被割掉。同理建新点流向汇点，操作同上。

然后如何体现 $x,y$ 处于不同王国时我们反而会损失 $EC_i$？我们可以直接在 $x,y$ 之间连流量为 $EC_i$ 的边，并且 $EC_i$ 不计入总和 $sum$。根据最小割我们知道，如果 $x,y$ 处于不同的王国，那么这条边一定会被割掉。

此时我们的最小割即是损失的最小值，根据最大流等于最小割，跑一遍最大流即可。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<queue>
#define int long long
using namespace std;
int n,m,S,T,dis[100005],now[100005],ans,tot;
struct edge{
    int x,v,id;
};
vector<edge>s[100005];
bool bfs(){
    for(int i=1;i<=tot;i++) dis[i]=1e18;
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
signed main(){
    cin>>n>>m;S=1,T=n;tot=n;int sum=0;
    for(int i=2;i<n;i++){
        int x;cin>>x;sum+=x;
        s[S].push_back({i,x,(int)s[i].size()});
        s[i].push_back({S,0,(int)s[S].size()-1});
    }
    for(int i=2;i<n;i++){
        int x;cin>>x;sum+=x;
        s[i].push_back({T,x,(int)s[T].size()});
        s[T].push_back({i,0,(int)s[i].size()-1});
    }
    for(int i=1;i<=m;i++){
        int x,y,a,b,c;cin>>x>>y>>a>>b>>c;
        sum+=a+b;
        s[x].push_back({y,c,(int)s[y].size()});
        s[y].push_back({x,c,(int)s[x].size()-1});
        tot++;
        s[S].push_back({tot,a,(int)s[tot].size()});
        s[tot].push_back({S,0,(int)s[S].size()-1});
        s[tot].push_back({x,(int)1e18,(int)s[x].size()});
        s[x].push_back({tot,0,(int)s[tot].size()-1});
        s[tot].push_back({y,(int)1e18,(int)s[y].size()});
        s[y].push_back({tot,0,(int)s[tot].size()-1});
        tot++;
        s[tot].push_back({T,b,(int)s[T].size()});
        s[T].push_back({tot,0,(int)s[tot].size()-1});
        s[x].push_back({tot,(int)1e18,(int)s[tot].size()});
        s[tot].push_back({x,0,(int)s[x].size()-1});
        s[y].push_back({tot,(int)1e18,(int)s[tot].size()});
        s[tot].push_back({y,0,(int)s[y].size()-1});
    }
    while(bfs()){
        ans+=dfs(S,1e18);
    }
    cout<<sum-ans<<endl;
    return 0;
}
```
