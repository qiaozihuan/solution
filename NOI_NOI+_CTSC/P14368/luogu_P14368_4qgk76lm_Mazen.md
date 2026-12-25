### 一个神奇的思路

题意：求长度为 $n$ 且恰有 $(k-1)$ 个位置满足 $p_i>p_{i+1}$ 的排列的数量。

然后有一个非常神奇的结论，可以将求排列转化为求实数序列。

结论：**当 $\{p\}$ 中元素为属于 $[0,1)$ 的随机数时的方案的概率与 $\{p\}$ 为排列时的概率相等**。

可以感性理解一下，两个连续随机变量相等的概率为 0, 排列中两个值相等的概率也是 0, 每一组随机变量的偏序关系都可以对应成一个排列，感觉非常神奇。

这时，我们将 $\{p\}$ 转化为一个由 $n$ 个值域为 $[0,1)$ 的随机变量组成的序列，再令 $a_i=[p_{i-1}>p_i]+p_i-p_{i-1}$ (其中 ''\[]'' 为艾弗森符号)，发现 $a_i$ 的值域也为 $[0,1)$ 且每个 $\{a\}$ 都对应唯一一个 $\{p\}$。

又因为 $\displaystyle\sum a_i=p_n+\sum [p_{i-1}>p_i]$，所以问题转化为求 $k-1\le\sum a_i<k$ 的概率，求出概率后再乘 $n!$ 即为答案。

又有一个结论：**$n$ 个 $[0,+\infty)$ 的随机数的和小于 $k$ 的概率为 $\frac{k^n}{n!}$**。

那么我们可以差分一下，分别求 $\sum a_i<k$ 和 $\sum a_i<k$ 的概率，就可以利用第二个结论，枚举属于 $[1,+\infty)$ 的元素个数进行容斥。

时间复杂度是 $O(n\log n)$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int const N=1e5+5,P=1e9+7;
int n,k,ans,fac[N],inv_fac[N],pw[N];
int pows(int a,int b)
{
    int an=1;
    while(b)
    {
        if(b&1)
            an=an*a%P;
        a=a*a%P;
        b>>=1;
    }
    return an;
}
void init()
{
    fac[0]=1;
    for(int i=1;i<=n;i++)
        fac[i]=fac[i-1]*i%P;
    inv_fac[n]=pows(fac[n],P-2);
    for(int i=n-1;~i;i--)
        inv_fac[i]=inv_fac[i+1]*(i+1)%P;
    for(int i=1;i<=n;i++)
        pw[i]=pows(i,n);
}
int C(int n,int m)
{
    if(n<m)
        return 0;
    return fac[n]*inv_fac[m]%P*inv_fac[n-m]%P;
}
//f(x)=P(n个属于[0,1)的随机数的和<x)*(n!) 
int f(int x)
{
    int ans=0;
    for(int i=0;i<x;i++)
        ans=(ans+(i&1?-1:1)*C(n,i)*pw[x-i])%P;
    return (ans%P+P)%P;
} 
signed main()
{
//    freopen(".in","r",stdin);
//    freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    init();
    cout<<(f(k)-f(k-1)+P)%P;
    return 0;
}
```
