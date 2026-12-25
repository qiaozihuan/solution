好高妙。

首先路径的行走约束要求的是最大值，大概可以想到按照约束大小顺序加边/删边。

其次能够不断行走一定是跟环相关的，所以走不到环上的节点都可以被先行删除了。

之后我们肯定是要做一个类似 dp 转移的东西的，比如我们设 $dp_u$ 表示从 $u$ 出发需要的最小资产，则对于每条边 $(u,v)$ 有：
$$
dp_u=\min(dp_u,\max(r_{(u,v)},dp_v-p_{(u,v)}))
$$
所以现在我们要做的其实就是，利用第一点性质，找到一个序去掉环的限制，从而进行转移。

观察转移中的 $\max$ 式子，考虑在何时可以拆掉它、减少决策。发现其实 $dp$ 值一定是 $\le r_{\max}$ 的，再大就冗余了。故对于 $r_{max}$ 这条边，在 $\max$ 式子中一定可以作为决策，所以我们可以直接利用这条边 $(u,v)$ 对 $u$ 进行一次转移，之后将其删除，因为边的作用只是转移出点，它的作用已经达到了。

考虑若一个点 $u$ 在某一时刻存在出边（设当前图上 $r_{\max}=k$），则说明它此时仍然可以到达环 $r_{\max}$ 至多为 $k$ 的环，真实的 $dp_u$ 仍然一定不大于 $r_{\max}$，所以只要当前图上没有出现出度为 $0$ 的节点，我们就可以不断取剩余边中 $r_i$ 最大的边进行转移；直到出现出度为 $0$ 的节点 $u$ 时，说明 $u$ 的答案一定确定了，此时我们就可以从 $u$ 向其所有前驱 dp 转移，不断在反图上做拓扑排序，把一连串的出度为 $0$ 的节点全部处理掉。

不断重复这个过程即可处理完整张图，时间复杂度 $O(n+m)$，其实还有个排序的 log。


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+5;
int n,m,in[N],dp[N];
bool vis[N];
struct Edge{
    int to[N<<1],next[N<<1],head[N],tot,r[N<<1],p[N<<1];
    void adde(int u,int v,int rr,int pp){
        to[++tot]=v,next[tot]=head[u],head[u]=tot,r[tot]=rr,p[tot]=pp;
    }
}S;
struct node{
    int u,v,r,p,id;
    node (int u=0,int v=0,int r=0,int p=0,int id=0)
        :u(u),v(v),r(r),p(p),id(id){}
}d[N];
int read(){
    int w=0,f=1;
    char ch=getchar();
    while (ch>'9'||ch<'0') {
        if (ch=='-') f=-1;
        ch=getchar();
    }
    while (ch>='0'&&ch<='9') {
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
bool cmp(node x,node y){
    return x.r>y.r;
}
queue<int> q;
int main(){
#ifndef ONLINE_JUDGE
    freopen("in.in","r",stdin);
    freopen("out.out","w",stdout);
#endif
    memset(dp,0x3f,sizeof(dp));
    n=read(),m=read();
    for (int i=1;i<=m;i++){
        int u=read(),v=read(),r=read(),p=read();
        S.adde(v,u,r,p),++in[u];
        d[i]=node(v,u,r,p,i);
    }
    for (int i=1;i<=n;i++)
        if (!in[i]) q.push(i);
    sort(d+1,d+1+m,cmp);
    for (int f=1;f<=m;f++){
        // cout<<"----------- "<<f<<" ------------\n";
        while (!q.empty()){
            int u=q.front();
            // cout<<u<<"\n";
            q.pop();
            for (int i=S.head[u];i;i=S.next[i]){
                if (vis[i]) continue;
                vis[i]=1;
                int v=S.to[i];
                --in[v];
                if (dp[u]<=1e9) dp[v]=min(dp[v],max(S.r[i],dp[u]-S.p[i]));
                if (in[v]==0) q.push(v);
            }
        }
        if (vis[d[f].id]) continue;
        vis[d[f].id]=1,--in[d[f].v];
        // cout<<"delete : "<<d[f].v<<"\n";
        dp[d[f].v]=min(dp[d[f].v],d[f].r);
        if (in[d[f].v]==0) q.push(d[f].v);
    }
    for (int i=1;i<=n;i++)
        if (dp[i]>1e9) cout<<-1<<" ";
        else cout<<dp[i]<<" ";
    puts("");
    return 0;
}
```
