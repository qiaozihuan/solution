首先求出 $val_i=\sum_{j=1}^i\dbinom{i}{j}j!$ 表示有 $i$ 个相同元素，且至少需要选择其中一个时的选择及排列方案。

考虑动态规划。设 $f_i$ 为最后一道题目的难度集合为 $i$ 的方案数。转移则是枚举 $i$ 的子集 $j$，这样是 $O(3^m)$ 的，卡卡常可能能够通过本题。

显然要从子集枚举方面去着手优化。考虑从集合 $i$ 到集合 $i\cup \{s_1,s_2,\cdots s_k\}$ 的转化：假如我们每次从 $i$ 新加入一个元素，那么从 $i$ 到 $i\cup \{s_1,s_2,\cdots s_k\}$ 的方案数为 $k!$。

设 $f_{i,j}$ 表示当前到达集合 $i$，总共走了 $j$ 步的方案数。转移如下：

- 下一步走到的元素不选：$f_{i\cup \{x\},j+1}\gets f_{i,j}$。
- 下一步走到的元素至少得选一个：$f_{i\cup \{x\},0}\gets f_{i,j}\times \dfrac{1}{(j+1)!}\times val_{cnt_i+1}$。这里 $\dfrac{1}{(j+1)!}$ 的系数是由于 $(j+1)!$ 种本质相同的加入方式导致的。

时间复杂度 $O(m^22^m)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=(1<<20),Maxk=1e5,Mod=1e9+7;

inline int Pow(int x,int y)
{
    int res=1;
    while(y)
    {
        if(y&1) res=1ll*res*x%Mod;
        x=1ll*x*x%Mod,y>>=1;
    }
    return res;
}

int n,m,lim,f[Maxn+5][20],cnt[Maxn+5];
int fac[Maxn+5],inv[Maxn+5],val[Maxn+5];
char s[25][Maxk+5];

int main()
{
    scanf("%d%d",&n,&m),fac[0]=inv[0]=1,lim=(1<<m)-1;
    For(i,1,Maxn) fac[i]=1ll*fac[i-1]*i%Mod;
    inv[Maxn]=Pow(fac[Maxn],Mod-2);
    Rof(i,Maxn-1,1) inv[i]=1ll*inv[i+1]*(i+1)%Mod;
    For(i,1,m) scanf("%s",s[i]+1);
    For(j,1,n) {int k=0; For(i,1,m) if(s[i][j]=='H') k|=(1<<i-1); cnt[k]++;}
    For(i,0,lim)
    {
        For(j,1,cnt[i]) val[i]=(val[i]+1ll*fac[cnt[i]]*inv[cnt[i]-j])%Mod;
        f[i][0]=1;
    }
    For(i,0,lim)
    {
        f[i][0]=1ll*f[i][0]*val[i]%Mod;
        For(j,0,m-1) if(!(i&(1<<j)))
        {
            int p=(i|(1<<j));
            For(k,0,m-1) if(f[i][k])
            {
                f[p][k+1]=(f[p][k+1]+f[i][k])%Mod;
                f[p][0]=(f[p][0]+1ll*f[i][k]*inv[k+1])%Mod;
            }
        }
    }
    int ans=0;
    For(i,0,lim) ans=(ans+f[i][0])%Mod;
    cout<<ans<<endl;
    return 0;
}
```
