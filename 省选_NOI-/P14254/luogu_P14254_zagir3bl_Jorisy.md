下文的符号表示：
- $\text{dep}_i$：节点 $i$ 的深度。
- $T(i)$：以 $i$ 为根的子树。
- $\text{maxd}_i$：以 $i$ 为根的子树中的所有节点，深度的最大值。

首先题目说序列 $b$ 要求 $\text{dep}_{b_i}$ 不降，于是考虑，如果存在一个 $i$ 使得 $\text{dep}_{b_1}>\text{dep}_{b_i}$，那么此时 $T(b_i)$ 就已经不含深度为 $\text{dep}_{b_1}$ 的节点了，交集也就不可能合法。

于是我们选择的点一定是深度相同的。考虑对每个深度做，下文也是针对同一深度的节点的。首先我们将节点按照 $\text{maxd}$ 升序，然后枚举 $b_1$ 的值。

接下来需要考虑 $b_{2\sim k}$ 和去掉他们后剩余的树。显然地，对于 $\forall i\in[2,k],\text{maxd}_{b_i}\ge\text{maxd}_{b_1}$，不然交集交不出来。

我们考虑枚举 $b_i\ (i\in[2,k])$ 中满足 $\text{maxd}_{b_i}=\text{maxd}_{b_1}$ 的个数 $j$，那么此时我们还有 $k-j$ 个位置需要满足 $\text{maxd}_{b_i}>\text{maxd}_{b_1}$。

设满足 $\text{maxd}_i>\text{maxd}_{b_1}$ 的节点 $i$ 的个数为 $c$，满足 $\text{maxd}_i=\text{maxd}_{b_1}$ 的节点 $i$ 的个数为 $d$，那么此时就对答案贡献了 $\binom dj\binom c{k-j}\cdot (k-1)!\cdot j$，前面的组合数是显然的，后面的乘法是在确定在 $b_1$ 这个位置的节点，来计算排列数量。

思考一下上述过程忽略了什么。发现我们没有考虑剩余的树。我们可能会出现，所有的 $b_i\ (i\in[2,k])$ 都有 $\text{maxd}_{b_i}>\text{maxd}_{b_1}$，这些 $T(b_i)$ 交出来的子树深度是比 $b_1$ 大的，但是对于剩余的树，它最深节点恰好是 $\text{maxd}_{b_1}$，就又合法了。

这个可以比较容易地特判，即此时满足 $c=k-1$（所有比 $\text{maxd}_{b_1}$ 大的都被 $b_i$ 取到了）且 $d>1$（剩余的树恰好能取到 $\text{maxd}_{b_1}$），对应的贡献即为 $(m-1)!\cdot d$。

于是这样就对了。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define N 1000005
#define ll long long
#define mod 998244353
using namespace std;

ll qpow(ll x,ll y)
{
    ll res=1;
    x%=mod;
    while(y)
    {
        if(y&1) res=res*x%mod;
        x=x*x%mod;
        y>>=1;
    }
    return res;
}

vector<int>vec[N];
int n,m,fa[N],dep[N],maxd[N],sum[N],cnt[N];
ll fac[N],ifac[N];

void init()
{
    fac[0]=1;
    for(int i=1;i<N;i++) fac[i]=fac[i-1]*i%mod;
    ifac[N-1]=qpow(fac[N-1],mod-2);
    for(int i=N-1;i;i--) ifac[i-1]=ifac[i]*i%mod;
}

ll C(int n,int m){return n<m?0:fac[n]*ifac[m]%mod*ifac[n-m]%mod;}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    cin>>n>>m;
    maxd[1]=dep[1]=1;
    for(int i=2;i<=n;i++)
    {
        cin>>fa[i];
        maxd[i]=dep[i]=dep[fa[i]]+1;
        vec[dep[i]].push_back(i);
    }
    for(int i=n;i;i--) maxd[fa[i]]=max(maxd[fa[i]],maxd[i]);
    // for(int i=1;i<=n;i++) cerr<<maxd[i]<<' ';cerr<<'\n';
    ll ans=0;
    for(int i=1;i<=n;i++)
    {
        int len=vec[i].size();
        if(len<=m) continue;
        sort(vec[i].begin(),vec[i].end(),[&](int x,int y){return maxd[x]<maxd[y];});
        for(auto j:vec[i]) cnt[maxd[j]]=0;
        for(auto j:vec[i]) cnt[maxd[j]]++;
        int lst=0;
        for(auto j:vec[i])
        {
            if(maxd[j]==lst) sum[maxd[j]]++;
            else sum[maxd[j]]=sum[lst]+1,lst=maxd[j];
        }
        for(int j=0;j<len;j++)
        {
            int num=maxd[vec[i][j]];
            if(j&&maxd[vec[i][j-1]]==num) continue;
            for(int k=2;k<=min(m,cnt[num]);k++)
            {
                int r=len-sum[num];
                if(r<m-k) continue;
                if(k<cnt[num]||r>m-k) (ans+=C(r,m-k)*C(cnt[num],k)%mod*fac[m-1]%mod*k%mod)%=mod;//,cerr<<"r="<<r<<' '<<"cnt="<<cnt[num]<<' '<<"k="<<k<<" m="<<m<<'\n';
            }
            if(len-sum[num]==m-1&&cnt[num]>1) ans=(ans+fac[m-1]*cnt[num]%mod)%mod;
        }
    }
    cout<<ans;
    return 0;
}
```
