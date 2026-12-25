## 题目分析

首先这样直接做题肯定是不行，而且特别难受的地方在于这个题点的贡献和进来、出去的边都有关系。目前我们并不了解任何处理 $3$ 个点的套路，但是这个关系只有两个边，我们考虑用点边互换的套路解决。此时新的两个点连边表示走了一个 $a\to b\to c$ 的结构。

点边互换一般最麻烦的地方在于一个菊花图的所有边在新图中构成完全图。对于这个题，这个麻烦也存在，所以有 $O(m^2)$ 个边。

不过一般情况下都有一个套路——利用大部分边都没有用。比如说 $(a,b,3),(b,c,2),(a,c,5)$，那么最有一个边就是没用的（这里考虑的是有向边）。

考虑这个题能不能这么干。首先这个题需要把所有无向边当作两个有向边，因为三个有共同端点的无向边不能连续走过（具体参考第一段我们互换的目的）。

为了消除最值，我们对于同一个点 $x$ 有关的边排序（原图）。容易发现一个边与自己反向边的连边应该是边权，因为这个边与自己边权的最大值就是原来的边权。其次考虑边权较大的边 $x\to b$ 和边权较小的边 $x\to a$。如果 $c\to x$ 要向这两个边连边的话（这个边边权更小），权值分别是 $w_b,w_a$，那其实把这两个边之间连一个 $w_b-w_a$ 的边就可以。类似的，反过来如果 $c\to x$ 的边权极大，那两个边权都是 $c$，差距是 $0$，连接一个 $0$ 权边即可。

相当于原图中 $a\to b\to c$ 首先能拆成两个边之间走，然后根据刚才的发现，一定可以通过若干步从 $a\to b$ 走到 $b\to c$（$a\to b,b\to a,b\to x,b\to y,\dots,b\to c$，把直接连接的过程拆开了而已，也可以理解为差分了一个序列）来代替两者之间的直接连边。从而边数降为 $O(m)$。

最后就是与 $1,n$ 连接的边应该连到超级源点、超级汇点上。边权显然应该是原本权值。

最后跑 Dijkstra，时间复杂度 $O(n+m\log m)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+1,M=4e5+2;
int n,m,dis[M];
vector<array<int,3> >oe[N];
vector<array<int,2> >e[M];
void add(int u,int v,int w){
    e[u].push_back({v,w});
    return;
}
int dijkstra(){
    priority_queue<array<int,2>,vector<array<int,2> >,greater<array<int,2> > >q;
    memset(dis,0x3f,sizeof(dis));
    q.push({dis[0]=0,0});
    while(!q.empty()){
        auto[d,u]=q.top();
        q.pop();
        if(dis[u]!=d)
            continue;
        for(auto[v,w]:e[u])
            if(d+w<dis[v])
                q.push({dis[v]=d+w,v});
    }
    return dis[2*m+1];
}
string program(){
    cin>>n>>m;
    for(int i=1,u,v,w;i<=m;i++){
        cin>>u>>v>>w;
        oe[u].push_back({v,w,2*i-1}),oe[v].push_back({u,w,2*i});
        add(2*i-1,2*i,w),add(2*i,2*i-1,w);
        if(u==1)
            add(0,2*i-1,w);
        if(v==1)
            add(0,2*i,w);
        if(v==n)
            add(2*i-1,2*m+1,w);
        if(u==n)
            add(2*i,2*m+1,w);
    }
    for(int i=1;i<=n;i++){
        sort(oe[i].begin(),oe[i].end(),[](array<int,3>a,array<int,3>b)->bool{
            return a[1]<b[1];
        });
        for(int j=0;j+1<oe[i].size();j++){
            auto[tar1,val1,eid1]=oe[i][j];
            auto[tar2,val2,eid2]=oe[i][j+1];
            add(eid1,eid2,val2-val1),add(eid2,eid1,0);
        }
    }
    print("{}",dijkstra());
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
