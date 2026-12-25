题目大意：现在有 $n$ 个篮子和 $m$ 个球，想要把这 $m$ 个球放到 $n$ 个篮子里，要求有球的篮子是一段连续的前缀，且当且仅当所有篮子里都有球的情况下允许有球没放进任何一个篮子里。每个篮子有一个权值 $A_i$，设每个篮子放了 $C_i$ 个球，且前 $k$ 个篮子里是有球的。称一种放球方案的权值为 $\prod\limits_{i=1}^kA_iC_i$，求所有放球方案的权值和。

由于允许在特定条件下不把球放满，所以考虑分类讨论。

首先是所有球都放进去的情况。不难发现这种问题就很适合生成函数做。但是有一个限制就是有球的必须是一个前缀，普通的生成函数无法保证有球的是一个前缀，所以不妨枚举这个前缀，保证这个前缀有球，且不是这个前缀的就没有球。假设这个前缀的长度为 $k$。考虑每个位置的生成函数，记作 $f_i(x)$，有：
$$
f_i(x)=\sum_{j=1}^{\infin}A_ijx^j
\\=A_ix\sum_{j=1}^{\infin}jx^{j-1}
\\=A_ix(\sum_{j=0}^{\infin}x^j)'
\\=A_ix(\frac{1}{1-x})'
\\=\frac{A_ix}{(1-x)^2}
$$
记 $\prod\limits_{i=1}^kA_i=sum_k$，然后前缀的长度为 $k$ 时的答案为：
$$
ans_k=[x^m]\prod_{i=1}^kf_i(x)
\\=[x^m]\prod_{i=1}^k\frac{A_ix}{(1-x)^2}
\\=[x^m]\frac{sum_kx^k}{(1-x)^{2k}}
\\=sum_k[x^{m-k}]\frac1{(1-x)^{2k}}
\\=sum_k{m+k-1\choose 2k-1}
$$
然后枚举 $k$ 把答案全加起来即可。由于 ${m+k-1\choose 2k-1}$ 是可以线性递推的，所以这部分的时间复杂度为 $O(n)$。

接着就是球没放完的情况。这个情况与球放完的情况中 $k=n$ 的类似，只是要把 $m$ 换成放进去的球的数量 $m'$，可以得到：
$$
ans'=\sum_{i=n}^{m-1}sum_n{i+n-1\choose 2n-1}
\\=sum_n\sum_{i=n}^{m-1}{i+n-1\choose 2n-1}
\\=sum_n({2n-1\choose 2n-1}+{2n\choose 2n-1}+…+{m+n-2\choose 2n-1})
\\=sum_n({2n\choose 2n}+{2n\choose 2n-1}+…+{m+n-2\choose 2n-1})
\\=sum_n({2n+1\choose 2n}+{2n+1\choose 2n-1}+…+{m+n-2\choose 2n-1}))
\\=sum_n{m+n-1\choose 2n}
$$
这个后面的组合数可以选择用前面递推的结果改一下，也可以直接暴力求，时间复杂度为 $O(n)$ 或 $O(1)$。

所以总时间复杂度为 $O(n)$ 的。总的答案为：
$$
\sum_{k=1}^nsum_k{m+k-1\choose 2k-1}+sum_n{m+n-1\choose 2n}
$$

实现的时候注意一下 $m$ 的范围特别大，需要提前取模。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int mod=998244353;
int a[200005],sum[200005];
int n,m;
int ksm(int a,int b)
{
    int k=1;
    while(b)
    {
        if(b&1) k*=a,k%=mod;
        a*=a,a%=mod;
        b/=2;
    }
    return k;
}
int C(int n,int m)
{
    if(n<0||m<0||n<m) return 0;
    int re=1;
    for(int i=n;i>=n-m+1;i--) re=re*(i%mod)%mod;
    for(int i=1;i<=m;i++) re=re*ksm(i,mod-2)%mod;
    return re;
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read(),m=read();
    sum[0]=1;
    for(int i=1;i<=n;i++) a[i]=read(),sum[i]=sum[i-1]*a[i]%mod;
    int ans=0,val=m%mod;
    for(int i=1;i<=n;i++)
    {
        ans=(ans+sum[i]*val)%mod;
        val=val*((m-i)%mod)%mod*((m+i)%mod)%mod*ksm(i+i,mod-2)%mod*ksm(i+i+1,mod-2)%mod;
    }
    if(m>n) ans=(ans+sum[n]*C(m+n-1,n+n))%mod;
    cout<<ans<<endl;
}

```
