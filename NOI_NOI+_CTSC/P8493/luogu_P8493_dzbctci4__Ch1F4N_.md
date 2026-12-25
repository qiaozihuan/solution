组合意义简单题。

注意到如果点 $u$ 选了 $i$ 个为 $1$ 的儿子，那么贡献就是 $i$，因此可以把贡献拆到每个选了 $1$ 的儿子上，也就是对于一个 $u$ 的儿子 $v$ 记其为 $1$ 的方案数为 $dp_v$，对于 $u$ 其他所有儿子 $w$ 记 $g_w$ 代表 $w$ 子树内的填数方案，那么点 $v$ 的贡献就是 $dp_v \times \prod_{w \in sub_u,w \not = v} g_w$。考虑转置一下设计 $DP_u$ 代表 $dp_u$ 贡献到 $dp_1$ 的系数。从上往下求出 $DP_u$ 后就可以得到每个叶子为 $1$ 的贡献，区间翻转用线段树维护即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod = 1000002022;
const int maxn = 2e5+114;
vector<int> E[maxn];
ll dp[maxn];
void dfs(int u){
    dp[u]=1;
    for(int v:E[u]){
        dfs(v);
        dp[u]=dp[u]*dp[v]%mod;
    }
    if(E[u].size()>0) dp[u]=dp[u]*(ll)(E[u].size())%mod;
}
ll p[maxn];
void DFS(int u){
    if(E[u].size()==0) return ;
    for(int v:E[u]){
        p[v]=p[u];
    }
    ll res=1;
    for(int v:E[u]){
        p[v]=p[v]*res%mod;
        res=res*dp[v]%mod;
    }   
    res=1;
    reverse(E[u].begin(),E[u].end());
    for(int v:E[u]){
        p[v]=p[v]*res%mod;
        res=res*dp[v]%mod;
    }
    reverse(E[u].begin(),E[u].end());
    for(int v:E[u]) DFS(v);
}
ll tr[maxn<<2],sum[maxn<<2],tag[maxn<<2];
int n,m;
void pushup(int cur){
    sum[cur]=(sum[cur<<1]+sum[cur<<1|1])%mod;
    tr[cur]=(tr[cur<<1]+tr[cur<<1|1])%mod;
}
void pushdown(int cur){
    if(tag[cur]==1){
        tr[cur<<1]=(mod+sum[cur<<1]-tr[cur<<1])%mod;
        tag[cur<<1]^=1;
        tr[cur<<1|1]=(mod+sum[cur<<1|1]-tr[cur<<1|1])%mod;
        tag[cur<<1|1]^=1;
        tag[cur]=0;
    }
}
vector<int> a;
void build(int cur,int lt,int rt){
    if(lt==rt){
        sum[cur]=p[lt+n];
        tr[cur]=sum[cur]*a[lt];
        return ;
    }
    int mid=(lt+rt)>>1;
    build(cur<<1,lt,mid);
    build(cur<<1|1,mid+1,rt);
    pushup(cur);
}
void rev(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        tr[cur]=(sum[cur]+mod-tr[cur])%mod;
        tag[cur]^=1;
        return ;
    }
    int mid=(lt+rt)>>1;
    pushdown(cur);
    rev(cur<<1,lt,mid,l,r);
    rev(cur<<1|1,mid+1,rt,l,r);
    pushup(cur);
}
void init(int N, int M, vector<int> P, vector<int> A){
    a=A;
    n=N,m=M;
    for(int i=1;i<n+m;i++) E[P[i]].push_back(i);
    p[0]=1;
    dfs(0);
    DFS(0);
    build(1,0,m-1);
}
int count_ways(int L, int R){
    L-=n,R-=n;
    rev(1,0,m-1,L,R);
    return tr[1];
}
```
