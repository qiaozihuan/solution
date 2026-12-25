## 题目分析

观察发现可能在 $u$ 前面的节点整棵树除去 $u$ 子树的部分，因此考虑对这个 DP。

因此状态 $f_{u,i}$ 表示 $u$ 子树外和 $u$ 被放进了拓扑序中，其中 $u$ 排名为 $i$ 的方案数。这个东西从根往下转移。

考虑 $f_{u,i}\to f_{v,j}$ 的系数：一共有 $n-siz_v+1$ 个位置，$1\sim i,j$ 已经定死了，因此剩下的位置有 $n-i-siz_v$ 个。考虑这些位置需要决定到底是选择原来就在序列中的排名 $i$ 后面的部分还是 $u$ 子树内除了 $u$ 和 $v$ 子树的部分。这两者数量分别为 $n-siz_v+1,siz_u-siz_v-1$，任取一个即可得到组合数（显然取哪个都相等）$\binom{n-siz_v-i}{siz_u-siz_v-1}$。考虑另一个系数是这些新加进来的 $siz_u-siz_v-1$ 个数的顺序，这个值是 $\frac{(siz_u-siz_v-1)!}{\prod\limits_{x\in S}siz_x}$。

最终写下来的式子是这个：$f_{v,j}=\frac{(siz_u-siz_v-1)!}{\prod\limits_{x\in S}siz_x}\times\sum\limits_{i=1}^{j-1}f_{u,i}\times\binom{n-siz_v-i}{siz_u-siz_v-1}$。你发现这个和 $j$ 无关，直接前缀和就结束了。

最终求最终答案和转移几乎是同构的：$f_{i,i}\times \binom{n-i}{siz_i-1}\times\frac{(siz_u-1)!}{\prod\limits_{x\in \operatorname{S(u)},x\ne u} siz_x}$。

时间复杂度 $O(n^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5001,p=998244353;
int n,fac[N],ifac[N],fa[N],siz[N],val[N],ival[N],f[N][N];
vector<int>e[N];
int inv(int a){
    int b=p-2,ret=1;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
void init_fac(){
    fac[0]=1;
    for(int i=1;i<N;i++)
        (fac[i]=fac[i-1]*i)%=p;
    ifac[N-1]=inv(fac[N-1]);
    for(int i=N-2;i>=0;i--)
        (ifac[i]=ifac[i+1]*(i+1))%=p;
    return;
}
int binom(int a,int b){
    return fac[a]*(ifac[b]*ifac[a-b]%p)%p;
}
int dfs_info(int u){
    siz[u]=val[u]=ival[u]=1;
    for(auto v:e[u]){
        siz[u]+=dfs_info(v);
        (val[u]*=val[v])%=p,
        (ival[u]*=ival[v])%=p;
    }
    (val[u]*=siz[u])%=p,
    (ival[u]*=inv(siz[u]))%=p;
    return siz[u];
}
void dp(int u){
    for(auto v:e[u]){
        for(int i=1,sum=0;i<=n-siz[v]+1;i++)
            (f[v][i]=sum*(fac[siz[u]-siz[v]-1]*(ival[u]*(siz[u]*val[v]%p)%p)%p))%=p,
            (sum+=f[u][i]*binom(n-siz[v]-i,siz[u]-siz[v]-1))%=p;
        dp(v);
    }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    init_fac();
    cin>>n;
    for(int i=2,fath;i<=n;i++){
        cin>>fath;
        e[fath].push_back(i);
    }
    f[1][1]=1;
    dfs_info(1),dp(1);
    for(int i=1;i<=n;i++)
        print("{} ",f[i][i]*(binom(n-i,siz[i]-1)*(fac[siz[i]]*ival[i]%p)%p)%p);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
