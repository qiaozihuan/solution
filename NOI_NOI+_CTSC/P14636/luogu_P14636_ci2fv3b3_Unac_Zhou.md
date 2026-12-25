:::info[$O(n^3)$ 暴力]
易得贪心出错时，某个 $w_i=2$ 之前选的容量恰好 $m-1$，且紧挨着前面的 $w_l=1$ 与紧挨着后面的 $w_r=1$ 满足 $a_l+a_r<a_i$。

从大到小排序 $a$，枚举 $w=2$ 的位置 $i$。考虑每个物品对于性价比 $<\frac{a_i}{2}$ 的容量贡献：

- $j<i$ 时 贡献 $1$ 或 $2$。

- $i<j\land2a_j<a_i$ 时贡献 $0$ 或 $1$。

- $2a_j\ge a_i$ 时贡献 $0$。

显然 $l$ 在前两类且贡献 $1$，$r$ 在第三类。

$j\ge r$ 时的方案数是容易做的，最后和 $l$ 做个双指针即可。下文只考虑 $j=l$ 的方案数。

前两类共选了 $m-1$。

易得前两类贡献 $1$ 的差是个常数。

暴力地，枚举第一类选了多少个，然后组合数处理贡献，时间复杂度 $O(n^3)$。
:::
考虑优化，双指针省不掉，考虑 $j=l$ 方案数大概长这个样子：（除了 $k$ 均为常数，$k$ 任意正整数）

$$
\sum\limits_k\binom{c}{k}\binom{d}{k+e}
$$

这不就是 [abc433f](https://atcoder.jp/contests/abc433/tasks/abc433_f) 变式吗！

考虑把一个组合数选取的集合变成其补集，这样选的数差一定变成了和一定，然后简单组合意义即可。

$$
\sum\limits_k\binom{c}{k}\binom{d}{d-k-e}=\binom{c+d}{d-e}
$$

:::success[code]
赛时脚写的。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=5e3+10,p=998244353;
ll f[N],v[N],a[N],t[N],h[N],n,w,C,T;
bool cmp(ll x,ll y){return x>y;}
ll c(ll x,ll y)
{return f[x]*v[y]%p*v[x-y]%p;}
void e(ll &x,ll y){x=(x+y)%p;}
int main(){
    scanf("%lld%lld",&C,&T),f[0]=v[0]=v[1]=1;
    for(ll i=2;i<N;i++) v[i]=p-p/i*v[p%i]%p;
    for(ll i=1;i<N;i++)
    f[i]=f[i-1]*i%p,v[i]=v[i-1]*v[i]%p;
    while(T--){
        scanf("%lld%lld",&n,&w); ll s=0,j=0;
        for(ll i=1;i<=n;i++)
        scanf("%lld",&a[i]);
        sort(a+1,a+n+1,cmp),h[n+1]=1,h[n+2]=a[n+1]=0;
        for(ll i=n;i;i--) h[i]=h[i+1]*2%p;
        for(ll i=1;i<=n;i++){
            memset(t,0,sizeof(t));
            while(j<n&&a[j+1]*2>a[i]) j++;
            if(2*i-w-2>=0) for(ll k=2*i-w-1;k<i;k++)
            t[k]=c(k-1,2*i-w-2);
            if(w>i) for(ll k=max(i+1,w+1-i);k<=j;k++)
            t[k]=c(k-2,k+i-1-w);
            ll q=n+2;
            for(ll k=1;k<=j;k++){
                while(q>j&&a[k]+a[q-1]<a[i]) q--;
                s=(s+t[k]*h[q])%p;
            }
        }
        printf("%lld\n",(h[1]+p-s)%p);
    }
    return 0;
}
