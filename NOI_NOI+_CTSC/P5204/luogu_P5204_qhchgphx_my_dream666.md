## 前言

就差一点切，性质的最后一步没想到。[题目传送门](https://www.luogu.com.cn/problem/P5204)，[强化版](https://www.luogu.com.cn/problem/AT_abc262_h)。

## 做法

考虑 $c_i$ 变化带来的影响：

- $c_i>c_{i+1}$ 说明 $a_{i+k}=c_{i+1}$。
- $c_i<c_{i+1}$ 说明 $a_{i}=c_i$。

这时一个重要的性质是，这些固定的 $a_i$ 将序列划分成若干段，**每一段均独立，即每一段只有一个有效限制**。

简要理解：一个点被多个区间覆盖，那么令 $tag_i$ 为覆盖它的最大值，每一段的 $tag_i$ 一定相等。

:::success[证明]

稍微理解一下其实是显然的，给一个不是很严谨的证明。

$c_i$ 大的一个限制肯定更紧。

- $c_i>c_{i+1}$，$c_i$ 限制更紧，故 $j\in [i,i+k-1]$ 的 $tag_j$ 至少为 $c_i$，刚好划分在一段。

- $c_i<c_{i+1}$，$c_{i+1}$ 限制更紧，故 $j\in [i+1,i+k]$ 的 $tag_j$ 至少为 $c_{i+1}$，刚好划分在一段。

这样不断划分，每一段的 $tag_i$ 一定相等。

:::

因此只需要知道 $c_i$ 全相等时怎么做即可，令限制为 $v,x=10^9-v$，长度为 $n$。

令 $f_{i}$ 表示前 $i$ 个的方案数，并且 $i$ 强制取到 $v$，有转移方程：

$$
f_{i}=\sum_{j=i-1}^{j-k}f_j\times x^{i-j-1}
$$

答案即为：

$$
\sum_{i=n-k+1}^n f_i\times x^{n-i}
$$

将 $x^{i-j-1}$ 拆成 $x^i$ 与 $x^{-j-1}$，后者提前放到 $f_j$，前缀和优化一下即可。注意 $n$ 不足 $k$ 的情况，下界均可以取到 $0$。

至于如何维护 $tag_i$，直观简单的方法是对 $c_i$ 从大到小排序，用并查集链覆盖。写个线段树也没毛病，但没必要。实际上这一部分可以做到线性。

:::info[code]
```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
const int N=1e5+10;
const int mod=1e9+7;
const int MAXN=1e9;

int k,f[N],c[N],a[N],tag[N],pw[N],ipw[N],fa[N],b[N];

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar();}
    read(args...);
}

int quick(int x)
{
    int b=mod-2,ans=1;
    while(b)
    {
        if(b&1) ans=1ll*ans*x%mod;
        x=1ll*x*x%mod;  b>>=1;
    }
    return ans;
}

inline void MOD(int &x) {if(x>=mod) x-=mod;}

inline int solve(int n,int x)
{
    x=MAXN-x;
    if(!x) return 1;
    int ix=quick(x),sum,ans=0;
    ipw[0]=sum=ix;
    for(int i=1;i<=n;i++)
    {
        pw[i]=1ll*pw[i-1]*x%mod;
        ipw[i]=1ll*ipw[i-1]*ix%mod;
        f[i]=1ll*pw[i]*sum%mod;
        sum=(1ll*f[i]*ipw[i]+sum)%mod;
        if(i-k>=0) MOD(sum+=mod-1ll*f[i-k]*ipw[i-k]%mod);
    }
    for(int i=max(n-k+1,0);i<=n;i++) ans=(1ll*f[i]*pw[n-i]+ans)%mod;
    return ans;
}

inline bool cmp(int x,int y) {return c[x]>c[y];}
int findd(int x) {return x==fa[x]?x:fa[x]=findd(fa[x]);}

int main()
{
    int n,l=1,r=1,ans=1,x;
    read(n,k);  a[0]=1;  f[0]=1;  pw[0]=1;
    for(int i=1;i<=n-k+1;i++) read(c[i]);
    for(int i=1;i<=n+1;i++) fa[i]=i,b[i]=i;
    sort(b+1,b+1+n-k+1,cmp);
    for(int i=1;i<=n-k+1;i++)
    {
        x=findd(b[i]);
        while(x<b[i]+k)
        {
            tag[x]=c[b[i]];
            x=fa[x]=findd(x+1);
        }
    }
    for(int i=1;i<=n-k;i++)
    {
        if(c[i]>c[i+1]) a[i+k]=c[i+1];
        else if(c[i]<c[i+1]) a[i]=c[i];
    }
    while(l<=n)
    {
        while(a[l]&&l<=n) l++;
        if(l>n) break;
        r=l;
        while(!a[r]&&r<=n) r++;
        ans=1ll*ans*solve(r-l,tag[l])%mod;
        l=r;
    }
    printf("%d\n",ans);
    return 0;
}
```
:::
