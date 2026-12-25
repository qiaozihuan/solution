## 思路

首先，考虑将树用 **[ $\operatorname{Prüfer}$ 序列](https://oiwiki.org/graph/prufer/)** 表示出来。

这样就把一个带标号的树用一个唯一的整数序列表示出来了。我们发现，如果一个节点在序列中出现过，则其必不是叶子节点（显然）。

那么问题转换为构造一个长度为 $n-2$ 的序列，要求其中只出现严格小于 $\dfrac{n}{2}$ 种不同的数，且其中每一个数都要在 $[1,n]$ 中。

那么答案就是从 $n$ 中选出 $m$ 个数，再将 $m$ 个数填入 $n-2$ 个空、这 $m$ 个数必须都出现一次的方案数，其中 $m\in\left[1,\dfrac{n-1}{2}\right]$。

从 $n$ 中选出 $m$ 个数显然是组合数，而将 $m$ 个数填入 $n-2$ 个空、这 $m$ 个数必须都出现一次的方案数则是第二类斯特林数。

但式子还没出来， $\operatorname{Prüfer}$ 序列并未考虑根问题，此题还有 $1$ 作为根节点的限制条件，需要分类讨论。

### 其一：令 $1$ 强制在序列中

此时答案为从 $n-1$ 中选出 $m-1$ 个数（$1$ 已被选），再把 $m$ 个数放入 $n-2$ 个空、$m$ 个数必须都出现一次的方案数，即

$$\sum_{m=1}^{\frac{n-1}{2}}\binom{n-1}{m-1} \begin{Bmatrix}n-2\\m\end{Bmatrix}$$

### 其二：令 $1$ 强制不在序列中

此时答案为从 $n-1$ 中选出 $m$ 个数（$1$ 已不被选），再把 $m$ 个数放入 $n-2$ 个空、$m$ 个数必须都出现一次的方案数。

条件为 $2m \le n-2$，因为 $1$ 不在序列中不算有效叶子节点（它是根），故最多仅能有 $\dfrac{n-3}{2}$ 个数非叶子（在序列中），即

$$\sum_{m=1}^{\frac{n-3}{2}}\binom{n-1}{m} \begin{Bmatrix}n-2\\m\end{Bmatrix}$$

## 复杂度分析

用 $\operatorname{NTT}$ 优化行斯特林数是 $\mathcal{O}(n \log n)$ 的，预处理阶乘计算组合数是线性的。综合来看，复杂度为 $\mathcal{O}(Tn \log n)$，足以通过。

:::info[代码]

```cpp
#include<iostream>
#include<vector>
using namespace std;
#define int long long
const int mod = 998244353;
const int g = 3;
const int N = 200000;
int f[N+6],inv[N+6];
int Qpow(int a,int b)
{
    int sum=1;
    while(b)
    {
        if(b&1)sum=sum*a%mod;
        b>>=1;a=a*a%mod;
    }
    return sum;
}
void init()
{
    f[0]=1;
    for(int i=1;i<=N;i++)f[i]=f[i-1]*i%mod;
    inv[N]=Qpow(f[N],mod-2);
    for(int i=N-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int n,int m)
{
    if(m<0||m>n)return 0;
    return f[n]*inv[m]%mod*inv[n-m]%mod;
}
void NTT(vector<int>&a,bool opt)
{
    int n=a.size();
    for(int i=1,j=0;i<n;i++)
    {
        int bit=n>>1;
        for(;j&bit;bit>>=1)j^=bit;
        j^=bit;
        if(i<j)swap(a[i],a[j]);
    }
    for(int len=2;len<=n;len<<=1)
    {
        int tmp=Qpow(g,(mod-1)/len);
        if(opt)tmp=Qpow(tmp,mod-2);
        for(int i=0;i<n;i+=len)
        {
            int w=1;
            for(int j=0;j<len/2;j++,w=w*tmp%mod)
            {
                int x=a[i+j],y=w*a[i+j+len/2]%mod;
                a[i+j]=(x+y)%mod,a[i+j+len/2]=(x-y+mod)%mod;
            }
        }
    }
    if(opt)
    {
        int inv_n=Qpow(n,mod-2);
        for(auto&x:a)x=x*inv_n%mod;
    }
}
vector<int>mul(vector<int>&a,vector<int>&b)
{
    vector<int>rea(a.begin(),a.end()),reb(b.begin(),b.end());
    int n=1;
    while(n<a.size()+b.size())n<<=1;
    rea.resize(n);reb.resize(n);
    NTT(rea,0);
    NTT(reb,0);
    for(int i=0;i<n;i++)rea[i]=rea[i]*reb[i]%mod;
    NTT(rea,1);
    return rea;
}
signed main(void)
{
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int T;cin>>T;
    init();
    while(T--)
    {
        int n;
        cin>>n;
        if(n==1){cout<<1<<'\n';continue;}
        if(n==2){cout<<0<<'\n';continue;}
        int len=n-2;
        vector<int>F(len+1),G(len+1);
        for(int i=0;i<=len;i++)
        {
            int val=Qpow(i,len);
            F[i]=val*inv[i]%mod;
            if(i%2==0)G[i]=inv[i];
            else G[i]=(mod-inv[i])%mod;
        }
        vector<int>h=mul(F,G);
        int ans=0;
        for(int m=1;m<=len;m++)
        {
            int s=h[m]*f[m]%mod;
            int tmp=0;
            if(m*2<n)tmp=(tmp+C(n-1,m-1))%mod;
            if(2*m<n-2)tmp=(tmp+C(n-1,m))%mod;
            ans=(ans+tmp*s%mod+mod)%mod;
        }
        cout<<ans<<"\n";
    }
}
```
:::
