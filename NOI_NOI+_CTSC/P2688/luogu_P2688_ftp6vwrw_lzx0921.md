[题目](https://www.luogu.com.cn/problem/P2688)

~~多合一。~~

首先如果一开始就放不进去直接输出 $0$，下面默认初始可以放进去。

设 $V=\max_{1\le i\le c}{t_i}$。

:::info[$q=0$]

都没有问，直接输出 $-1$ 即可。
:::

:::info[$q=1$]

$a_1$ 把序列分成了两段，枚举第一段填多少个，用背包判断能不能凑出来，然后再看一下剩下的能不能全部放进第二段即可。

但是多重背包直接做应该不行，可以二进制拆分优化，用 bitset 实现即可，时间复杂度是 $O(\frac{NC\log V}{\omega})$ 可以通过（当然你也可以用单调队列优化~~但我不会~~）。
:::

:::info[$c=1$]

答案具备单调性可以二分，然后直接判断能不能放进去即可，注意一下 $a$ 没有顺序，需要排序，由于 $n,q$ 同阶，可以桶排（对每个位置计算第一次被攻击到的时间），再注意下不要除以 $0$ 即可。

时间复杂度 $O(N\log Q)$。
:::

:::info[$c=2$]

注意：这里默认 $c_1,c_2\neq 0$，如果有的话就直接跳到 $c=1$ 去即可。

和 $c=1$ 一样还是二分，然后 $dp_{i}$ 表示放 $i$ 个 $c_1$，最多还能放下多少个 $c_2$，每次攻击把棋盘分成了若干段，逐段考虑即可（具体转移看代码吧）。

而这个时间复杂度是 $O(QV\log Q)$ 的，仔细分析一下，因为 $sum\le N$ 的，所以有 $V\le N$。

最后是 $O(NQ\log Q)$ 的（这里有 $N,Q$ 同阶）。

但是这个是可以卡满的，就真的`请注意常数因子对程序效率造成的影响`~~不过可以通过~~。

:::info[补充]
$O(NQ\log Q)$ 还是不够优秀，发现这个可以用 WQS 二分优化，可以做到 $O(N\log N\log Q)$（这里就不展开了~~我也讲不清楚~~）。
:::

:::success[code]

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)
using namespace std;
using ll = long long;
const int N=4e5+5,mod=1e9+7;
int n,m,q,c[N],t[N],a[N],b[N],dp[N];
void solve(){
    cin>>n>>m>>q;ll sum=0;memset(b,0x3f,sizeof b);
    rep(i,1,m)cin>>c[i]>>t[i],sum+=(ll)c[i]*t[i];
    rep(i,1,q)cin>>a[i];
    if(sum>n)return puts("0"),void();
    if(q==0)return puts("-1"),void();
    rep(i,1,q)b[a[i]]=min(b[a[i]],i);b[n+1]=0;
    if(q==1){
        bitset<N>se=1;
        rep(i,1,m){
            int x=t[i];
            for(int j=1;j<=x;x-=j,j<<=1)se|=se<<j*c[i];
            se|=se<<x*c[i];
        }
        rep(i,0,a[1]-1)if(se[i]&&sum-i<=n-a[1])return puts("-1"),void();
        puts("1");
    }
    else if(m==1||!c[1]||!c[2]){
        if(m==2&&c[2])swap(c[1],c[2]),swap(t[1],t[2]);
        if(!c[1])return puts("-1"),void();
        int l=1,r=q,mid;
        auto check=[](int x){
            int d=0,p=0;
            rep(i,1,n+1)if(b[i]<=x)d+=(i-p-1)/c[1],p=i;
            return d>=t[1];
        };
        while(l<=r)mid=l+r>>1,check(mid)?l=mid+1:r=mid-1;
        cout<<(l>q?-1:l)<<'\n';
    }
    else{
        int l=1,r=q,mid;
        auto check=[](int x){
            memset(dp,-1,t[1]+1<<2);
            int p=0;dp[0]=0;
            rep(i,1,n+1)
                if(b[i]<=x){
                    int len=i-p-1;p=i;
                    per(j,t[1],0){
                        int z=~dp[j]?dp[j]+len/c[2]:-1;
                        rep(x,1,min(j,len/c[1]))if(~dp[j-x])z=max(z,dp[j-x]+(len-x*c[1])/c[2]);
                        dp[j]=z;
                    }
                }
            return dp[t[1]]>=t[2];
        };
        while(l<=r)mid=l+r>>1,check(mid)?l=mid+1:r=mid-1;
        cout<<(l>q?-1:l)<<'\n';
    }
}
int main(){
    int T;cin>>T;
    while(T--)solve();
    return 0;
}
```
:::
