以下将 $c_u=1$ 的点 $u$ 称为关键点。

首先，不考虑交换操作，我们来看怎么求出答案。

可以证明，对于任意两个匹配的点对 $(x_1,y_1),(x_2,y_2)$，满足 $x_1,y_1$ 之间的路径与 $x_2,y_2$ 之间的路径**无交**。证明考虑反证法，如果它们有交，可以通过交换两个点，来使得两条路径无交。无交的时候肯定是更优的。

这个结论相当于，如果对每个点对 $(x,y)$ 间的路径进行标记，则**每条边最多被标记一次**。

同样地，对于任意一个节点 $u$，**至多有一个** $u$ 子树内的节点，与一个 $u$ 子树外的节点有匹配。因为如果有至少两个这样的节点的话，$u$ 到其父亲的边就会被经过两次，与上面结论矛盾。

这个时候就可以考虑设计 DP 状态了。设 $dp_{i,0/1}$ 表示在 $i$ 子树内，除掉 $0/1$ 个关键点的答案即可。

如果考虑交换操作，容易发现它相当于删掉一个关键点，然后添加一个关键点。所以设 $dp_{i,0/1/2,0/1}$ 表示在 $i$ 子树内删掉 $0/1/2$ 个关键点，加上 $0/1$ 个关键点的答案即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define yes cout<<"Yes\n"
#define no cout<<"No\n"
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e6+5;
int n,c[N],f[N][3][2],g[N][3][2],sz[N];
vector<pii>e[N];
void dfs(int u,int fa){
    f[u][0][0]=0;
    if (c[u])
        f[u][1][0]=0;
    else f[u][0][1]=0;
    sz[u]=c[u];
    for (auto i:e[u]){
        int v=i.fr,w=i.sc;
        if (v==fa)
            continue;
        dfs(v,u);
        sz[u]+=sz[v];
        fo(x,0,2)
            fo(y,0,1)
                g[u][x][y]=1e18;
        fo(x1,0,2)
            fo(y1,0,1)
                fo(x2,0,2-x1)
                    fo(y2,0,1-y1){
                        int x=x1+x2,y=y1+y2;
                        g[u][x][y]=min(g[u][x][y],f[v][x2][y2]+f[u][x1][y1]+w*((sz[v]+x2+y2)&1));
                    }
        fo(x,0,2)
            fo(y,0,1)
                f[u][x][y]=g[u][x][y];
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    fo(i,1,n){
        cin>>c[i];
        fo(x,0,2)
            fo(y,0,1)
                f[i][x][y]=1e18;
    }
    fo(i,1,n-1){
        int u,v,w;
        cin>>u>>v>>w;
        e[u].push_back({v,w});
        e[v].push_back({u,w});
    }
    dfs(1,0);
    cout<<min(f[1][sz[1]&1][0],f[1][1+(sz[1]&1)][1])<<'\n';
    return 0;
}
```

应该有正赛 S 组 T3 的难度了。

祝大家 rp++！！！！！
