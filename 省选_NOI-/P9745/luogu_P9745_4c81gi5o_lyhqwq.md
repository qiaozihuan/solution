# Solution

喵喵题。

首先从链的部分分入手。

考虑令 $f_i$ 表示前 $i$ 个数的答案，有

$$f_i=\sum_{j=0}^{i-1}f_j\times(s_i \oplus s_j)$$

其中 $s$ 为前缀异或和。

对于为运算的题目，考虑拆位优化。

$f_j$ 的第 $k$ 位对 $f_i$ 有贡献当且仅当 $s_i \oplus s_j$ 的第 $k$ 位为 $1$。

考虑令 $g_{i,k,0/1}$ 表示到 $i$ 为止，所有 $s_i\oplus s_j$ 的第 $k$ 位为 $0/1$ 的 $f_j$ 的和，有

$$f_i=\sum_{k=0}g_{i,k,1}\times2^k$$

考虑将其推广到树上。

令 $f_u$ 表示以 $u$ 为根的子树的答案，$g_{u,i,0/1}$ 表示以 $u$ 为根的子树，$u$ 所在的连通块的权值第 $i$ 位为 $0/1$，其他部分的答案的和。对于目前的儿子 $v$，有

$$g_{u,i,0}=g_{u,i,0}\times f_v+g_{u,i,0}\times g_{v,i,0}+g_{u,i,1}\times g_{v,i,1}$$

$$g_{u,i,1}=g_{u,i,1}\times f_v+g_{u,i,0}\times g_{v,i,1}+g_{u,i,0}\times g_{v,i,1}$$

$$f_u=\sum_{i=0}g{u,i,1}\times2^i$$

时间复杂度 $O(n\log V)$，可以通过。

# Code 
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=500005;
const int M=60;
const int Mod=998244353;
struct edge{
    int v,nxt;
}edge[N<<1];
int head[N],cnt;
int n;
int a[N],Pow[M];
int f[N],g[N][M][2];
void addedge(int u,int v){
    edge[++cnt].v=v,edge[cnt].nxt=head[u],head[u]=cnt;
}
void dfs(int u,int fa){
    for(int i=0;i<M;i++) g[u][i][(a[u]>>i)&1]=1;
    for(int i=head[u];i;i=edge[i].nxt){
        int v=edge[i].v;
        if(v==fa) continue;
        dfs(v,u);
        for(int k=0;k<M;k++){
            int g0=g[u][k][0],g1=g[u][k][1];
            g[u][k][0]=(g0*f[v]%Mod+g0*g[v][k][0]%Mod+g1*g[v][k][1]%Mod)%Mod;
            g[u][k][1]=(g1*f[v]%Mod+g0*g[v][k][1]%Mod+g1*g[v][k][0]%Mod)%Mod;
        }
    }
    for(int i=0;i<M;i++) f[u]=(f[u]+g[u][i][1]*Pow[i]%Mod)%Mod;
}
signed main(){
    scanf("%lld",&n);
    Pow[0]=1;
    for(int i=1;i<M;i++) Pow[i]=Pow[i-1]*2%Mod;
    for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
    for(int i=2;i<=n;i++){
        int fa;
        scanf("%lld",&fa);
        addedge(i,fa);
        addedge(fa,i);
    }
    dfs(1,0);
    printf("%lld\n",f[1]);
    return 0;
}

```
