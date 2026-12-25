[P4895 独钓寒江雪](https://www.luogu.com.cn/problem/P4895)

求树上不同构独立集数目。

我们考虑如果忽略不同构这个限制，我们如何做树上独立集计数。显然的，我们设 $f_{u, 0/1}$ 表示在不选择/选择点 $u$ 的情况下，$u$ 的子树中能得到的独立集数量有多少。根据乘法原理，容易得到转移方程：

$$\forall v \in \operatorname{subtree}_u, \quad f_{u, 1} = \prod f_{v, 0}, \quad f_{u, 0} = \prod (f_{v, 0} + f_{v, 1})$$

对于同构的情况，我们考虑把所有同构的子树看作一个集合，处理这个集合内有多少种本质不同独立集，然后再把所有集合按照乘法原理（类似上面的转移方法）去计算。先讨论如何计算同构子树集合内部的本质不同独立集数量。注意到，每个子树都是同构的，所以每个子树的独立集是一样的；我们可以任意交换子树的顺序而不影响计数，也就是哪个子树是什么状态对我们的答案没有影响，我们真正关心的是每个独立集状态出现了多少次。问题变成了，对于 $m$ 个子树，有 $k$ 种独立集，每个子树分配一个独立集，有几种分配方案？其本质就是求解 $\sum_{i=1}^k x_i = m$ 的解数量，求非负整数解的组数，令 $y_i = x_i + 1$，这样就可使用经典的隔板法得到答案是 $\begin{pmatrix}m+k-1 \\k-1\end{pmatrix}$。这个组合数计算是困难的，因为状态很多，不过我们利用组合变换恒等式得到这个等于 $\begin{pmatrix}m+k-1 \\m\end{pmatrix}$，所以我们得到了转移方程是：

$$f_{u, 1} = \prod \begin{pmatrix}m+f_{v, 0}-1 \\m\end{pmatrix}, \quad f_{u, 0} = \prod \begin{pmatrix}m+f_{v, 0}+f_{v, 1}-1 \\m\end{pmatrix}$$

如何快速判断树同构呢？使用树哈希即可。

先讲一下这里的组合数计算的细节。我们可以把组合数拆开，得到：

$$\frac{(m + k - 1)!}{m! (k - 1)!} = \frac{\prod_{i=k}^{m+k-1} i}{m!} = \frac{\prod_{i=0}^{m-1} (i + k)}{m!}$$

下面的阶乘逆元可以预处理，上面的这部分枚举计算复杂度是 $O(m)$ 的，所以总复杂度就是 $O(\sum_u \sum_i m_i) = O(\sum_u \operatorname{deg}_u) = O(n)$ 的。

对于无根无标号树，我们常见处理方法是选取（最多）两个重心作为根，然后处理。只有一个根的情况下答案就是 $f_{rt, 1} + f_{rt, 0}$，两个根的情况下，这两个重心一定相邻，我们选择这两个重心剖分开整棵树，分别以其为根算出来 DP 值，然后分类讨论：

- 如果两个部分不同构，那么答案就是一边选一边不选，或者都不选的三种情况求和：
  $$f_{rt_1, 1} \times f_{rt_2, 0} + f_{rt_1, 0} \times f_{rt_2, 1} + f_{rt_1, 0} \times f_{rt_2, 0}$$
- 如果两个部分同构，那么答案就是两边先做一个隔板计数，再枚举一边选一边不选再除以二（因为同构导致重复计数了两次），答案就是：
  $$\begin{pmatrix}f_{rt_1, 0}+1 \\2\end{pmatrix} + \frac{f_{rt_1, 0} \times f_{rt_2, 1} + f_{rt_1, 1} \times f_{rt_2, 0}}{2} = \begin{pmatrix}f_{rt_1, 0}+1 \\2\end{pmatrix} + f_{rt_1, 0} \times f_{rt_1, 1}$$

这样我们就做完了这道题目。
:::success[代码]
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
const int N=1e6+5;
const int mod=1e9+7;
const int k=1;
int f[N][2];
ull sub[N];
int to[N],ne[N],h[N],idx;
const ull salt=mt19937_64(rand())();
ull xor_shift(ull x)
{
    x^=salt;
    x^=(x<<(ull)13);
    x^=(x>>(ull)7);
    x^=(x<<(ull)17);
    x^=salt;
    return x;
}
void add(int u,int v)
{
    to[idx]=v;
    ne[idx]=h[u];
    h[u]=idx++;
}
int n;
int sz[N];
int rt1,rt2;
int max_part[N];
int fpow(int a,int b)
{
    int ans=1;
    while(b)
    {
        if(b%2==1) ans=(ans*a)%mod;
        a=(a*a)%mod;
        b/=2;
    }
    return (ans%mod+mod)%mod;
}
int fac[N];
int inv_fac[N],inv_num[N];
void init()
{
    fac[0]=inv_fac[0]=1;
    inv_num[1]=1;
    for(int i=2;i<N;i++)
        inv_num[i]=(mod-mod/i)*inv_num[mod%i]%mod;
    for(int i=1;i<N;i++){
        fac[i]=fac[i-1]*i%mod;
        inv_fac[i]=inv_fac[i-1]*inv_num[i]%mod;
    }

}
int c(int s,int m)
{
    if(!m) return 1;
    s=(s%mod+mod)%mod;
    int num=1;
    for(int i=0;i<m;i++)
        num=(num*(s+i)%mod)%mod;
    return (num*inv_fac[m])%mod;
}
void get_root(int u,int fa)
{
    sz[u]=1;
    max_part[u]=0;
    for(int i=h[u];~i;i=ne[i])
    {
        int j=to[i];
        if(j==fa) continue;
        get_root(j,u);
        sz[u]+=sz[j];
        max_part[u]=max(max_part[u],sz[j]);
    }
    max_part[u]=max(max_part[u],n-sz[u]);
    if(max_part[u]<=n/2)
    {
        if(!rt1) rt1=u;
        else rt2=u;
    }
}
void dfs(int u,int fa)
{
    sub[u]=k;
    vector<int> son;
    for(int i=h[u];~i;i=ne[i])
    {
        int j=to[i];
        if(j==fa) continue;
        dfs(j,u);
        son.push_back(j);
        sub[u]+=xor_shift(sub[j]);
    }
    unordered_map<ull,vector<int>> mp;
    for(int j:son)
        mp[sub[j]].push_back(j);
    f[u][0]=1;
    f[u][1]=1;
    for(auto p:mp)
    {
        int su=p.second[0];
        int m=p.second.size();
        f[u][1]=(f[u][1]*c(f[su][0],m))%mod;
        f[u][0]=(f[u][0]*c((f[su][0]+f[su][1])%mod,m))%mod;
    }
}
signed main()
{
    init();
    memset(h,-1,sizeof h);
    cin>>n;
    for(int i=2;i<=n;i++)
    {
        int u,v;
        cin>>u>>v;
        add(u,v);
        add(v,u);
    }
    get_root(1,0);
    if(!rt2){
        dfs(rt1,0);
        int ans=(f[rt1][0]+f[rt1][1])%mod;
        cout<<ans<<"\n";
    }else{
        dfs(rt1,rt2);
        dfs(rt2,rt1);
        int ans=0;
        if(sub[rt1]!=sub[rt2])
        {
            ans=(ans+f[rt1][0]*f[rt2][0])%mod;
            ans=(ans+f[rt1][1]*f[rt2][0])%mod;
            ans=(ans+f[rt1][0]*f[rt2][1])%mod;
        }else{
            ans=c(f[rt1][0],2);
            ans=(ans+f[rt1][1]*f[rt1][0])%mod;
        }
        cout<<ans<<"\n";
    }
    return 0;
}
```
:::
