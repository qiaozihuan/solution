这个转移方式很值得学习。

# 树

先考虑图为一棵树，显然需要先枚举 $T$，设包含 $T$ 的极小连通块大小为 $sz$，其贡献就是 $2^{sz}$。我们考虑 DP 求解。

设 $f_u$ 表示虚树的根为 $u$ 时的贡献。由于 $f$ 不好直接转移，我们先设 $g_u$ 表示 $u$ 子树内虚树的贡献。

$$g_u=\sum_{v\in subtree_u}f_v\times 2^{dis(u,v)}$$

再设 $h_i$ 表示 $u$ 有 $i$ 个非空子树的贡献。

$$h_i\leftarrow h_{i-1}\times 2g_{son_u}$$

如果当前点 $u$ 有 $\ge 2$ 个儿子被选中，则 $u$ 可选可不选，否则一定要选。

$$f_u=h_0+h_1+2h_2$$

所以 $h$ 转移到 $2$ 即可。

重新考虑 $g$ 的转移，发现 $dis(u,v)=dis(son_u,v)+1$，所以

$$g_u=2h_1+f_u$$

记得补上 $T$ 为空集的贡献。

$$ans=1+2\sum_{u=1}^{n}f_u$$

时空复杂度 $O(n)$。

# 一般图

将一般图缩点成一棵圆方树，发现 $u\to v$ 可以经过其经过的所有点双的所有点，则考虑将点带权后进行 DP。

发现需要对圆点和方点分讨转移方程。

圆点：

$$f_u=h_0+h_1+2h_2$$

$$g_u=h_1+f_u$$

方点：

$$f_u=2^{sz_u-1}h_2$$

$$g_u=2^{sz_u-1}h_1+f_u$$

其中 $sz-1$ 是为了减去点双相交的贡献，但使得总点数少了 $1$，在最后补回去即可。

$$ans=1+2\sum_{u=1}^{n}f_u$$

时空复杂度 $O(n+m)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 500005
#define Mod 998244353
inline int md(int x){
    return x>=Mod?x-Mod:x;
}
inline void add(int &x,int k){
    x+=k;
    if(x>=Mod) x-=Mod;
}
int n,m;
int pw[MAXN];
vector<int> e[MAXN];
int dfn[MAXN],low[MAXN],tot=0;
int st[MAXN],top=0;
int cnt=0;
vector<int> to[MAXN*2];
int sz[MAXN*2];
void dfs1(int u){
    dfn[u]=low[u]=++tot;
    st[++top]=u;
    for(int v:e[u]){
        if(!dfn[v]){
            dfs1(v);
            low[u]=min(low[u],low[v]);
            if(dfn[u]==low[v]){
                cnt++;
                to[u].push_back(cnt+n);
                to[cnt+n].push_back(u);
                int w;
                do{
                    w=st[top--];
                    to[w].push_back(cnt+n);
                    to[cnt+n].push_back(w);
                }while(w!=v);
                sz[cnt+n]=to[cnt+n].size();
            }
        }else{
            low[u]=min(low[u],dfn[v]);
        }
    }
}
int f[MAXN*2],g[MAXN*2];
void dfs2(int u,int fa){
    if(u!=1&&to[u].size()==1){
        f[u]=g[u]=1;
        return ;
    }
    int h[3]={1,0,0};
    for(int v:to[u]){
        if(v==fa) continue;
        dfs2(v,u);
        add(h[2],1ll*(h[2]+h[1])*g[v]%Mod);
        add(h[1],1ll*h[0]*g[v]%Mod);
    }
    if(u<=n){
        f[u]=(h[0]+h[1]+h[2]*2ll)%Mod;
        g[u]=(h[1]+f[u])%Mod;
    }else{
        f[u]=1ll*pw[sz[u]-1]*h[2]%Mod;
        g[u]=(1ll*pw[sz[u]-1]*h[1]+f[u])%Mod;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    pw[0]=1;
    For(i,1,n){
        pw[i]=2ll*pw[i-1]%Mod;
    }
    For(i,1,m){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs1(1);
    dfs2(1,0);
    int ans=0;
    For(i,1,n+cnt){
        add(ans,f[i]);
    }
    ans=(2ll*ans+1)%Mod;
    cout<<ans<<endl;
    return 0;
}
```

:::
