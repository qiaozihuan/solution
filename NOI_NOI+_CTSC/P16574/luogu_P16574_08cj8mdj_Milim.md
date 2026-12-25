这个题也太简单了。

不难想到，当 $u$ 子树内的点（不包括 $u$）为完美二叉树的根时，$u$ 一定可以看作是完美二叉树最右侧的一颗二叉树子树。

所以设出三个状态：
- $f_{i,j}$ 表示第 $i$ 个点所在的这一颗完美二叉树，还差一个深度为 $j$ 的二叉树的方案数；
- $g_{i,j}$ 表示第 $i$ 个点在一颗以 $i$ 为根的完美二叉树上的方案数；
- $h_{i}$ 表示将以第 $i$ 个点的子树单独作为一颗树的断边的方案数。

转移是好想的，并且二叉树深最多 $\log n$，所以第二维大小是 $\log n$ 的，复杂度 $O(n\log n)$。

至于规避逆元就是维护一个前缀乘和一些前缀和数组。

**注意开 long long 或着检查是否在乘的时候忘记转 long long**，同时还要注意一下更新顺序。

::::success[code]
```
void dfs(int u,int fa){
    g[u][0]=1;
    int mlh=1;
    for(int v:e[u]){
        if(v==fa)continue;
        dfs(v,u);
        h[u]=1ll*h[u]*h[v]%mod;
        for(int i=0;i<20;i++){
            if(i){
                h[u]=(h[u]+1ll*f[u][i-1]*g[v][i-1]%mod)%mod;
                h[u]=(h[u]+1ll*g[u][i-1]*f[v][i-1]%mod)%mod;
            }
        }
        for(int i=0;i<20;i++){
            g[u][i]=1ll*g[u][i]*h[v]%mod;
            if(i)
                g[u][i]=(g[u][i]+1ll*smg[u][i-1]*g[v][i-1]%mod)%mod;
        }
        for(int i=0;i<20;i++){
            f[u][i]=1ll*f[u][i]*h[v]%mod;
            f[u][i]=(f[u][i]+1ll*mlh*g[v][i]%mod)%mod;
            if(i<19){
                f[u][i]=(f[u][i]+1ll*smf[u][i+1]*g[v][i]%mod)%mod;
                f[u][i]=(f[u][i]+1ll*smg[u][i]*f[v][i+1]%mod)%mod;
            }
            smf[u][i]=1ll*smf[u][i]*h[v]%mod;
            smf[u][i]=(smf[u][i]+1ll*mlh*f[v][i]%mod)%mod;
        }
        for(int i=0;i<20;i++){
            smg[u][i]=1ll*smg[u][i]*h[v]%mod;
            smg[u][i]=(smg[u][i]+1ll*mlh*g[v][i]%mod)%mod;
        }
        mlh=1ll*mlh*h[v]%mod;
    }h[u]=(h[u]+mlh)%mod;
}
```
::::
