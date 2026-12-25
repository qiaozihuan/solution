显然的无解情况有 $B_{i,i}$ 为奇数或 $B_{i,j}\not=B_{j,i}$。

$A_{i,j}$ 初始设为 $\lfloor\frac{B_{i,j}}{2}\rfloor$，对于 $B_{i,j}$ 为奇数，我们要在 $A_{i,j}$ 和 $A_{j,i}$ 中选一个加一。由于转置，我们可以只当做在第 $i$ 列或第 $j$ 列加一，满足每列加一的数量与不加一的数量差不超过 $1$。

将 $(i,j)$ 连边，转化为有 $n$ 个点的图将边定向，满足每个点出入度之差不超过 $1$。对每个奇点 $i$ 连边 $(0,i)$，故所有点度数都为偶数（必然也包括 $0$）。然后跑欧拉回路，复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2202,M=5e6+5;
int T,n,a[N][N],b[N][N];
int d[N],head[N],vis[M],tot;
struct edge{int v,nxt;}e[M];
void ed(){cout<<"No\n";}
void add(int u,int v){
    e[++tot]=(edge){v,head[u]},head[u]=tot,++d[v];
}void dfs(int u){
	for(int&i=head[u];i;i=e[i].nxt)
        if(!vis[i>>1])vis[i>>1]=1+i%2,dfs(e[i].v);
}void solve(){
    cin>>n,tot=1;
    for(int i=1;i<=n;++i)
        for(int j=1;j<=n;++j)
            cin>>b[i][j],a[i][j]=b[i][j]/2;
    for(int i=1;i<=n;++i)
        if(b[i][i]&1)return ed();
    for(int i=1;i<=n;++i)
        for(int j=1;j<=n;++j)
            if(b[i][j]!=b[j][i])
                return ed();
    for(int i=1;i<=n;++i)
        for(int j=1;j<i;++j)
            if(b[i][j]&1)add(i,j),add(j,i);
    for(int i=1;i<=n;++i)
        if(d[i]&1)add(i,0),add(0,i);
    for(int i=0;i<=n;++i)dfs(i);
    for(int i=2;i<=tot;i+=2){
        if(e[i].v==0||e[i^1].v==0)break;
        if(vis[i>>1]==2)
            ++a[e[i^1].v][e[i].v];
        else++a[e[i].v][e[i^1].v];
    }cout<<"Yes\n";
    for(int i=1;i<=n;++i)
        for(int j=1;j<=n;++j)
            cout<<a[i][j]<<(j==n?'\n':' ');
    memset(d,0,sizeof(d)),memset(head,0,sizeof(head));
    for(int i=0;i<=tot;++i)vis[i]=0;
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
