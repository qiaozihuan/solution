当我们已知每个点的权值时，可以设 $f_{u,0/1}$ 表示在子树 $u$ 中 $u$ 不选/选的最大权独立集的权值和，$O(n)$ dp 计算最大权独立集。

回到原题，考虑将 $f_{u,0/1}$ 作为状态的一部分，设 $g_{u,f_{u,0},f_{u,1}}$ 表示子树 $u$ 中 $u$ 不选、选的最大权独立集的权值和分别为 $f_{u,0}$ 和 $f_{u,1}$ 时的方案数，转移方程为：
$$
g_{u,x+\max(p,q),y+p}=g_{u,x+\max(p,q),y+p}+g_{u,x,y}\times g_{v,p,q}
$$
时间复杂度为 $O(n^3k^2)$。

考虑优化状态数，将 $f_{u,0/1}$ 的定义修改为在子树 $u$ 中 $u$ 不选/**不强制选**的最大权独立集的权值和。可以发现 $f_{x,1}-f_{x,0}\le k$，所以 $g_{u,f_{u,0},f_{u,1}}$ 可以改为 $g_{u,f_{u,0},d}$，表示在子树 $u$ 中 $u$ 不选/**不强制选**的最大权独立集的权值和分别为 $f_{u,0}$ 和 $f_{u,0}+d$ 时的方案数。

则 $g_{u,f_{u,0},d}$ 的转移方程为：
$$
g_{u,i+x+y,\max(i+j+x,i+x+y)-(i+x+y)}=g_{u,i+x+y,\max(i+j+x,i+x+y)-(i+x+y)}+g_{u,i,j}\times g_{v,x,y}
$$
时间复杂度为 $O(n^2k^4)$。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int N=1009,mo=1e9+7;
int n,K,f[N][N*5][6],t[N*5][6],sz[N];
vector<int>e[N];
inline int suf(int x,int y){
    return x+=y,x>=mo?x-mo:x;
}
inline void dp(int u,int fa){
    sz[u]=1;for(int i=1;i<=K;i++)f[u][0][i]=1;
    for(int v:e[u])if(v^fa){
        dp(v,u);
        memset(t,0,sizeof t);
        for(int i=0;i<=sz[u]*K;i++)for(int j=0;j<=K;j++)if(f[u][i][j])
            for(int x=0;x<=sz[v]*K;x++)for(int y=0;y<=K;y++)if(f[v][x][y])
                t[i+x+y][max(i+j+x,i+x+y)-(i+x+y)]=
                    suf(t[i+x+y][max(i+j+x,i+x+y)-(i+x+y)],(ll)f[u][i][j]*f[v][x][y]%mo);
        memcpy(f[u],t,sizeof f[u]),sz[u]+=sz[v];
    }
}
int main(){
    cin>>n>>K;
    for(int i=1,x,y;i<n;i++)
        cin>>x>>y,e[x].push_back(y),
        e[y].push_back(x);
    dp(1,0);
    for(int i=1;i<=n*K;i++){
        int ans=0;
        for(int d=0;d<=min(i,K);d++)
            ans=suf(ans,f[1][i-d][d]);
        cout<<ans<<'\n';
    }
    return 0;
}
```
