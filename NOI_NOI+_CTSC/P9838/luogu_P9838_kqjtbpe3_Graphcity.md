这道题看起来就不是很正常，所以我们也得想些不正常的做法。看到第 $k$ 小要取模，猜测 $n$ 大于等于某个数时前 $10^{18}$ 个全是最优解。

这个阈值很小，至少不会达到 32。因为 $n=32$ 时，不同的 $f(x)$ 只有五种，每一种分别有 $16,8,4,2,1$ 个。由于相同的 $f(x)$ 在排列中随意调换顺序结果都不会改变，所以最优解至少有 $16!\times 8!\times 4\times 2!\times 1!\ge 10^{18}$ 种。

这就好办了。我们先对 $n$ 大于等于阈值的情况做考虑。第一步是统计每一种 $f$ 值对应多少个 $x$。

不妨枚举 $x$ 与 $n$ 在二进制下的最长公共前缀（高位在前面），如果这个前缀的后一位是 1，那就把 $x$ 这一位强制变为 0，这样 $x$ 再后面的位可以随便填了，每种 $f$ 的个数也是好统计的。

整个过程类似数位 DP。接下来是第二步，也就是统计答案。容易发现整个排列中第 $i$ 个数的贡献次数为 $cnt_i=i(n-i+1)$，这是一个单峰的序列。

根据排序不等式，$f$ 正序排列后一一对应 $cnt$ 倒序排列可以达到最小值。那么 $f$ 的一段前缀填的位置就是一段 $cnt$ 的区间。

不妨枚举前缀，这样可以求出这个前缀对应的区间。$\sum_{i=l}^rcnt_i$ 是好计算的。通过差分的方式就可以求出所有答案。时间复杂度 $O(q\log n)$。

接下来是小于等于阈值的部分。通过打表可以发现阈值不超过 30，那我们就以 30 为阈值吧。

还是一样，根据排序不等式，可以算出来 $n=30$ 的最劣解不超过 $6\times 10^3$。那我们完全可以统计出每一个最终答案对应的排列个数。

设 $f_{s_{0\cdots 4},k}$ 表示 $f=0\cdots 4$ 的值分别填了 $s_{0\cdots 4}$ 个，当前答案为 $k$ 的排列个数。转移就是枚举下一位填的数字的 $f$ 是多少。

算一下，$16\times 8\times 4\times 2\times 6000=6144000$，完全是可以接受的。

```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=2e5,lim=31,Max=6000,Mod=998244353;
const int i2=(Mod+1)/2,i6=(Mod+1)/6;

int T,n,m,ans;
int f[17][9][5][3][2][Max+5];

inline int PointCost(int x) {x%=Mod; return x*(n%Mod-x+1+Mod)%Mod;}
inline int Cost(int n)
{return ((::n+1)%Mod*(n+1)%Mod*n%Mod*i2%Mod-n*(n+1)%Mod*(n+n+1)%Mod*i6%Mod+Mod+Mod)%Mod;}
inline int Cost(int l,int r) {l%=Mod,r%=Mod; return (Cost(r)-Cost(l-1)+Mod)%Mod;}
inline int lowbit(int x) {return __lg(x&-x);}
inline void Work()
{
    static int s[64]; memset(s,0,sizeof(s));
    s[lowbit(n)]++; Rof(i,60,0) if(n&(1ll<<i))
    {
        int m=n-(n&((1ll<<i+1)-1));
        For(j,0,i-1) s[j]+=(1ll<<i-j-1);
        if(m) s[lowbit(m)]++;
    }
    for(int i=0,sum=0,pre=0;i<=60;++i)
    {
        sum+=s[i]; if(sum<=0) continue; int res;
        if(n&1)
        {
            res=(Cost((n+1)/2+1,(n+1)/2+sum/2)*2+PointCost((n+1)/2))%Mod;
            if(sum%2==0) res=(res-PointCost((n+1)/2+sum/2)+Mod)%Mod;
        }
        else
        {
            res=Cost(n/2+1,n/2+sum/2)*2%Mod;
            if(sum%2==1) res=(res+PointCost(n/2+sum/2+1))%Mod;
        }
        ans=(ans+i*(res-pre+Mod))%Mod,pre=res;
    }
    cout<<ans<<endl;
}
inline int Fac(int x) {int res=1; For(i,1,x) res*=i; return res;}
inline void Solve()
{
    cin>>n>>m;
    if(n&1) ans=(Cost(1,n/2)*2+PointCost(n/2+1))%Mod;
    else ans=Cost(1,n/2)*2%Mod;
    if(n>=lim) {Work(); return;}
    memset(f,0,sizeof(f));
    static int s[64]; memset(s,0,sizeof(s));
    For(i,1,n) s[lowbit(i)]++;
    f[0][0][0][0][0][0]=1;
    int w=1; For(i,0,60) w*=Fac(s[i]);
    For(a,0,s[0]) For(b,0,s[1]) For(c,0,s[2]) For(d,0,s[3]) For(e,0,s[4])
    {
        int pos=a+b+c+d+e+1,res=pos*(n-pos+1);
        For(k,0,Max) if(f[a][b][c][d][e][k])
        {
            int now=f[a][b][c][d][e][k];
            if(a<s[0]) f[a+1][b][c][d][e][k]+=now;
            if(b<s[1]) f[a][b+1][c][d][e][k+res]+=now;
            if(c<s[2]) f[a][b][c+1][d][e][k+res*2]+=now;
            if(d<s[3]) f[a][b][c][d+1][e][k+res*3]+=now;
            if(e<s[4]) f[a][b][c][d][e+1][k+res*4]+=now;
        }
    }
    for(int i=0,sum=0;i<=Max;++i)
    {
        sum+=f[s[0]][s[1]][s[2]][s[3]][s[4]][i];
        if(sum*w>=m) {cout<<ans+i<<endl; return;}
    }
}

signed main()
{
    cin>>T;
    while(T--) Solve();
    return 0;
}
```
