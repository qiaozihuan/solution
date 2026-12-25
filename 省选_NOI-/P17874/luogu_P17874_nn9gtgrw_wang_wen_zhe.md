## 形式化题意

求有多少长度为 $n$，值域为 $[1,m]$ 的不同序列，使得该序列排序过后去掉最小最大两个元素后的元素种类数恰好为 $k$。

## 做法

我们先考虑 $k\ge2$ 的情形。

我们考虑排序后的序列去除最小最大两个元素后的最小最大值分别为 $x,y(x<y)$，原序列的最小最大值为 ${mn},{mx}$。我们对 ${mn}$ 是否严格小于 $x$ 以及 ${mx}$ 是否严格大于 $y$ 进行分类讨论。

- ${mn}<x,{mx}>y$

  &#x20;显然 ${mn}\in[1,x-1],mx\in[y+1,m]$，共 $(x-1)(m-y)$ 种可能，选位置放 ${mn},{mx}$ 是 $n(n-1)$ 的，其余的数是 $S(n-2,k)$，其中 $S(n,m)$ 是 $n$ 个不同位置划分到 $m$ 个不同的值，即 $m!\left\{\begin{matrix}n\\m\end{matrix}\right\}$。综合起来就是

  $$
  (x-1)(m-y)n(n-1)S(n-2,k)
  $$

- ${mn}=x,{mx}>y$

  &#x20;和上面同理，放 $mx\in[y+1,m]$，共 $m-y$ 种可能，选位置是 $n$，其余的是 $S(n-1,k)-(n-1)S(n-2,k-1)$，这里减去的是 $x$ 只出现一次的可能。综合起来就是

  $$
  (m-y)n(S(n-1,k)-(n-1)S(n-2,k-1))
  $$

- ${mn}<x,{mx}=y$

  &#x20;与上面完全同理，就是

  $$
  (x-1)n(S(n-1,k)-(n-1)S(n-2,k-1))
  $$

- ${mn}=x,{mx}=y$

  ${mn},{mx}$ 的数值固定，位置和其他数一起算，然后仿照上面容斥一下，就是

  $$
  S(n,k)-2nS(n-1,k-1)+n(n-1)S(n-2,k-2)
  $$

上面每种情况都要从中间的 $y-x-1$ 个元素中选取 $k-2$ 个元素（$x,y$ 已固定），所以 $\sum_{1\le x<y \le m}\binom{y-x-1}{k-2}(x-1)(m-y)=\binom{m}{k+2},\sum_{1\le x<y \le m}\binom{y-x-1}{k-2}(x-1)=\sum_{1\le x<y \le m}\binom{y-x-1}{k-2}(m-y)=\binom{m}{k+1}$，前者可视为从 $[1,m]$ 选取 $k+2$ 个元素，其中最大最小两个元素作为最大最小值，后者是从 $[1,m]$ 选取 $k+1$ 个元素，选取其中一个最大或最小元素作为最大或最小值。另外的，$\sum_{1\le x<y \le m}\binom{y-x-1}{k-2}=\binom{m}{k}$。

把上面的式子整合一下，就是

$$
\binom{m}{k+2}n(n-1)S(n-2,k)+\\
2\binom{m}{k+1}n(S(n-1,k)-(n-1)S(n-2,k-1))+\\
\binom{m}{k}(S(n,k)-2nS(n-1,k-1)+n(n-1)S(n-2,k-2))
$$

时间复杂度 $O(k\log n)$。

对于 $k=1$ 的情况，$x=y$，类似于上面的公式，只不过除最大最小元素外的元素只有 $1$ 种排列（因为均相等），也就是

$$
\binom{m}{3}n(n-1)+2\binom{m}{2}n+m
$$

## 实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
using ll=long long;
int qpow(int a,int b)
{
    int res=1;
    while(b)
    {
        if(b&1) res=(ll)res*a%mod;
        a=(ll)a*a%mod;
        b>>=1;
    }
    return res;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,m,k;cin>>n>>m>>k;
    if(k==1) {cout<<((ll)n*(n-1)%mod*m%mod*(m-1)%mod*(m-2)%mod*qpow(6,mod-2)%mod+(ll)n*m%mod*(m-1)%mod+m)%mod<<"\n";return 0;}
    vector<int>fac(k+3);fac[0]=1;
    for(int i=1;i<=k+2;i++)
        fac[i]=(ll)fac[i-1]*i%mod;
    vector<int>inv(k+3);inv[k+2]=qpow(fac[k+2],mod-2);
    for(int i=k+1;i>=0;i--)
        inv[i]=(ll)inv[i+1]*(i+1)%mod;
    auto C=[&](int n,int m)->int
    {
        if(m>n||n<0||m<0) return 0;
        if(n<=k+2) return (ll)fac[n]*inv[m]%mod*inv[n-m]%mod;
        int res=inv[m];
        for(int i=n-m+1;i<=n;i++)
            res=(ll)res*i%mod;
        return res;
    };
    auto S=[&](int n,int m)->int
    {
        int res=0;
        for(int i=0;i<=m;i++)
        {
            int d=(ll)C(m,i)*qpow(i,n)%mod;
            if((m-i)&1) (res+=mod-d)%=mod;
            else (res+=d)%=mod;
        }
        return res;
    };
    int ans=((ll)C(m,k+2)*n%mod*(n-1)%mod*S(n-2,k)%mod+2ll*C(m,k+1)*n%mod*(S(n-1,k)-(ll)(n-1)*S(n-2,k-1)%mod+mod)%mod+(ll)C(m,k)*(S(n,k)-2ll*n%mod*S(n-1,k-1)%mod+mod+(ll)n*(n-1)%mod*S(n-2,k-2)%mod)%mod)%mod;
    cout<<ans<<"\n";
}
```
:::
