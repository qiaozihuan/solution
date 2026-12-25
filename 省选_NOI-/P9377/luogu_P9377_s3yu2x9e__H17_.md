## 题目分析

首先这个题边特别多，这肯定不好处理，应该考虑拆点（由于我做这样的题比较少没有想到虚点用来优化建图的套路）。

考虑这个东西其实和二进制相关性很大，异或之后求 $\operatorname{popcount}$ 每位独立，非常适合按位考虑。

类似于 DP 的考虑 $(u,i,j)$ 表示前 $i$ 位经过了 $j$ 次修改变成了 $u$。当 $i=0$ 这个点其实就是原来的点；当 $i=k$ 之后说明原图的一条边走完了，也就是应该转移到 $i=0$；其它的就类似 DP 转移到 $i+1$。

然后需要跑 Dijkstra 一个优化是 $0$ 边权的边类似 $01$ BFS 一样直接不加入堆处理，卡卡常就能过去了。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int K=18,N=1<<(K-1);
int n,k,m,s,a[K],dis[N][K][K];
bitset<N>vis[K][K];
vector<array<int,2> >e[N];
queue<pair<int,array<int,3> > >q1;
priority_queue<pair<int,array<int,3> >,vector<pair<int,array<int,3> > >,greater<pair<int,array<int,3> > > >q2;
void dijkstra(){
    memset(dis,0x3f,sizeof(dis));
    q1.push({dis[s][0][0]=0,{s,0,0}});
    while(!q1.empty()||!q2.empty()){
        int d;
        array<int,3>pt;
        if(!q1.empty())
            d=q1.front().first,pt=q1.front().second,q1.pop();
        else
            d=q2.top().first,pt=q2.top().second,q2.pop();
        auto[u,i,j]=pt;
        if(vis[i][j][u])
            continue;
        vis[i][j][u]=1;
        if(!i&&!j){
            for(auto[v,w]:e[u])
                if(!vis[0][0][v]&&d+w<dis[v][0][0])
                    q2.push({dis[v][0][0]=d+w,{v,0,0}});
        }
        if(i==k){
            if(!vis[0][0][u]&&d+a[j]<dis[u][0][0])
                q2.push({dis[u][0][0]=d+a[j],{u,0,0}});
        }
        else{
            if(!vis[i+1][j][u]&&d<dis[u][i+1][j])
                q1.push({dis[u][i+1][j]=d,{u,i+1,j}});
            if(!vis[i+1][j+1][u^(1<<i)]&&d<dis[u^(1<<i)][i+1][j+1])
                q1.push({dis[u^(1<<i)][i+1][j+1]=d,{u^(1<<i),i+1,j+1}});
        }
    }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>k>>m>>s;
    n=(1<<k);
    for(int i=1;i<=k;i++)
        cin>>a[i];
    for(int i=1,u,v,w;i<=m;i++){
        cin>>u>>v>>w;
        e[u].push_back({v,w}),e[v].push_back({u,w});
    }
    dijkstra();
    for(int i=0;i<n;i++)
        print("{} ",dis[i][0][0]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
