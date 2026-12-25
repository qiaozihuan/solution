这里带来一个不太一样的大常数退背包做法。

考虑直接枚举形成中位数的时间，可以发现这样子的时间不超过 $n \times m$ 个。而对于每一个时间考虑去算在该时间后形成的中位数为 $0$ 的概率是多少，可以发现这个时候，如果不去固定中位数是哪一个弹珠，这概率不好求。于是我们可以正难则反，考虑去求在该时间后形成的中位数不为 $0$ 的概率是多少。这个时候就两种情况，一种中位数小于 $0$，一种中位数大于 $0$，而这样子也变得好求了，因为我们只需要看小于 $0$ 的数的个数或者大于 $0$ 的数的个数。

考虑 DP，设 $dp_{1/2,i,j}$ 为前 $i$ 个弹珠当中，有 $j$ 个弹珠在 $t$ 秒后坐标小于 $0$ 或大于 $0$ 的概率，其中 $t$ 是当前枚举的时间，那么可行的概率就为 $1-\sum\limits_{i=\frac{m+1}{2}}^{m}dp_{1,m,i}-\sum\limits_{i=\frac{m+1}{2}}^{m}dp_{2,m,i}$。不过有一个问题，就是对每一个弹珠都可以算出来它的临界坐标在哪里。这个也非常容易解决只需要将 $x$ 数组和 $v$ 数组从小到大排序就行，这样子可以用指针直接维护，时间复杂度 $O(nm^3)$。

我们可以发现如果将时间 $t$ 拿去排序的话，维护所有弹珠的指针都有一个单调的趋势，而上述过程又类似于背包，且加入的元素与顺序无关，所以我们完全可以不用对于每一个时间 $t$ 都做一遍背包，而是从上一个时间的背包延续下来，也就是退背包。所有指针最多移动 $n \times m$ 次，而每一次退背包的时间复杂度是 $O(m)$，所以总时间复杂度就是 $O(nm^2)$。但是我们会发现这样子在算 $dp_2$ 时会处理撤销乘以 $0$ 的情况，为了解决这个问题，我们可以算 $dp_1$ 时，从小到大枚举 $t$，算 $dp_2$ 时，从大到小枚举 $t$。由于会做两遍 DP，所以整个常数会乘个 $2$，因此需要卡常。

~~我绝对不会告诉你，我在十分绝望的情况下，给 deepseek 卡常，原本没希望过的，结果一发给我过了。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=510,mod=1e9+7;
int n,m,lst,inv[N],a[N],v[N],ans;
int sum1,sum2,p1[N],p2[N],dp1[N],dp2[N],P[N*N];
int inv_v[N];
struct Time{
    int dis,v,inv_v;
}T[N*N];
bool cmp(Time x,Time y) {return 1ll*x.dis*y.v<1ll*y.dis*x.v;}
int qpow(int x,int y)
{
    int res=1;
    while(y)
    {
        if(y&1) res=1ll*res*x%mod;
        x=1ll*x*x%mod;
        y>>=1;
    }
    return res;
}
int main()
{
    scanf("%d%d",&n,&m),dp1[0]=dp2[0]=1,T[0]=(Time){0,1,1};
    for(int i=1;i<=n;i++) scanf("%d",&a[i]),a[i]*=-1,inv[i]=qpow(i,mod-2);
    for(int i=1;i<=m;i++)
    {
        scanf("%d",&v[i]);
        inv_v[i]=qpow(v[i],mod-2);
        p1[i]=1,p2[i]=n;
        for(int j=1;j<=n;j++)
          T[(i-1)*n+j]=(Time){a[j],v[i],inv_v[i]};
    }
    sort(a+1,a+1+n),sort(T+1,T+1+m*n,cmp);
    int inv_n=inv[n],mid=(m+1)/2;
    for(int i=1;i<=m;i++)
    {
        while(p1[i]<=n&&1ll*v[i]*T[1].dis>1ll*a[p1[i]]*T[1].v) p1[i]++;
        int coef1=1ll*(p1[i]-1)*inv_n%mod;
        int coef2=1ll*(n-p1[i]+1)*inv_n%mod;
        for(int j=i-1;j>=0;j--)
        {
            dp1[j+1]=(dp1[j+1]+1ll*dp1[j]*coef1)%mod;
            dp1[j]=1ll*dp1[j]*coef2%mod;
        }
    }
    for(int i=mid;i<=m;i++) sum1+=dp1[i],sum1%=mod;
    P[1]+=sum1,P[1]%=mod;
    lst=1;
    for(int i=2;i<=n*m;i++)
    {
        if(1ll*T[i-1].dis*T[i].v==1ll*T[i].dis*T[i-1].v) continue;
        lst=i;
        for(int j=1;j<=m;j++)
        {
            if(p1[j]<=n&&1ll*v[j]*T[i].dis>1ll*a[p1[j]]*T[i].v)
            {
                int old_p=p1[j];
                int coef_a=1ll*n*inv[n-old_p+1]%mod;
                int coef_b=1ll*(old_p-1)*inv_n%mod;
                for(int k=0;k<m;k++)
                {
                    dp1[k]=1ll*dp1[k]*coef_a%mod;
                    if(k+1>=mid) sum1=(sum1-dp1[k+1]+mod)%mod;
                    dp1[k+1]=(dp1[k+1]-1ll*dp1[k]*coef_b%mod+mod)%mod;
                }
                while(p1[j]<=n&&1ll*v[j]*T[i].dis>1ll*a[p1[j]]*T[i].v) p1[j]++;
                int new_p=p1[j];
                int coef_c=1ll*(new_p-1)*inv_n%mod;
                int coef_d=1ll*(n-new_p+1)*inv_n%mod;
                for(int k=m-1;k>=0;k--)
                {
                    dp1[k+1]=(dp1[k+1]+1ll*dp1[k]*coef_c)%mod;
                    if(k+1>=mid) sum1=(sum1+dp1[k+1])%mod;
                    dp1[k]=1ll*dp1[k]*coef_d%mod;
                }
            }
        }
        P[i]+=sum1,P[i]%=mod;
    }
    for(int i=1;i<=m;i++)
    {
        while(p2[i]>0&&1ll*v[i]*T[lst].dis<1ll*a[p2[i]]*T[lst].v) p2[i]--;
        int coef1=1ll*(n-p2[i])*inv_n%mod;
        int coef2=1ll*p2[i]*inv_n%mod;
        for(int j=i-1;j>=0;j--)
        {
            dp2[j+1]=(dp2[j+1]+1ll*dp2[j]*coef1)%mod;
            dp2[j]=1ll*dp2[j]*coef2%mod;
        }
    }
    for(int i=mid;i<=m;i++) sum2+=dp2[i],sum2%=mod;
    P[lst]+=sum2,P[lst]%=mod;
    for(int i=lst-1;i>=1;i--)
    {
        if(1ll*T[i-1].dis*T[i].v==1ll*T[i].dis*T[i-1].v) continue;
        for(int j=1;j<=m;j++)
        {
            if(p2[j]>0&&1ll*v[j]*T[i].dis<1ll*a[p2[j]]*T[i].v)
            {
                int old_p=p2[j];
                int coef_a=1ll*n*inv[old_p]%mod;
                int coef_b=1ll*(n-old_p)*inv_n%mod;
                for(int k=0;k<m;k++)
                {
                    dp2[k]=1ll*dp2[k]*coef_a%mod;
                    if(k+1>=mid) sum2=(sum2-dp2[k+1]+mod)%mod;
                    dp2[k+1]=(dp2[k+1]-1ll*dp2[k]*coef_b%mod+mod)%mod;
                }
                while(p2[j]>0&&1ll*v[j]*T[i].dis<1ll*a[p2[j]]*T[i].v) p2[j]--;
                int new_p=p2[j];
                int coef_c=1ll*(n-new_p)*inv_n%mod;
                int coef_d=1ll*new_p*inv_n%mod;
                for(int k=m-1;k>=0;k--)
                {
                    dp2[k+1]=(dp2[k+1]+1ll*dp2[k]*coef_c)%mod;
                    if(k+1>=mid) sum2=(sum2+dp2[k+1])%mod;
                    dp2[k]=1ll*dp2[k]*coef_d%mod;
                }
            }
        }
        P[i]+=sum2,P[i]%=mod;
    }
    for(int i=1;i<=n*m;i++)
    {
        if(1ll*T[i-1].dis*T[i].v==1ll*T[i].dis*T[i-1].v) continue;
        ans=(ans+1ll*(1-P[i]+mod)%mod*T[i].dis%mod*T[i].inv_v)%mod;
    }
    printf("%d",ans);
    return 0;
}
/*这代码写的太丑陋了*/
```
