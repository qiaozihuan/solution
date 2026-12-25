[题目传送门](https://www.luogu.com.cn/problem/P8447#submit)

## 题意

给定 $m$，可用数为 $1^2,2^2,\cdots,m^2$，每个数可用无限次。每次询问给出 $n$，求凑出 $n$ 的最少个数。\
因为 $1^2=1$ 一定存在，所以一定有解，不需要输出 $-1$。

## 暴力解法

我们可以使用简单 dp 来暴力解决，但时间复杂度高达 $O(\max n\cdot m)$，只能拿到 $45$ 分。

:::warning[暴力 45 分做法]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll INF=1e18;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    ll t;cin>>t;
    while(t--){
        ll m,q;cin>>m>>q;
        ll maxn=-1;ll v[q+1];
        for(ll i=1;i<=q;i++){
            cin>>v[i];maxn=max(maxn,v[i]);
        }
        ll dp[maxn+1];dp[1]=1;dp[0]=0;
        for(ll i=2;i<=maxn;i++){
            dp[i]=INF;
            for(ll j=1;j*j<=i&&j<=m;j++){
                dp[i]=min(dp[i],dp[i-j*j]+1);
            }
        }
        for(ll i=1;i<=q;i++)cout<<dp[v[i]]<<'\n';
    }
    return 0;
}
```
:::

## 思路

容易想到，设 $p=\left\lfloor\dfrac{n}{m^2}\right\rfloor$，则答案 $k$ 满足 $p\le k\le p+4$，所以答案只能是 $p,p+1,p+2,p+3,p+4$ 之一。

:::info[证明过程]{open}
- 下界：每个数最大为 $m^2$，所以 $k$ 个数最多凑出 $k\cdot m^2$。要凑出 $n$，必须 $k\cdot m^2\ge n$，故 $k\ge p$。
- 上界：设 $M=m^2$，$p=\lfloor n/M\rfloor$，$r=n-pM$，则 $0\le r<M$。由四平方定理，$r$ 可表示为四个整数平方和。又因每个平方数都不超过 $r<M=m^2$，所以这四个平方数都 $\le m^2$，均在允许范围内。因此先用 $p$ 个 $m^2$，再用至多 $4$ 个数凑出 $r$，总共至多 $p+4$ 个数。故答案在 $[p,p+4]$ 中。
:::

我们可以先尝试用正向背包解决：

先预处理背包：

$$
dp[j]=\min \text{count}
$$

其中 $dp[j]$ 表示凑出 $j$ 需要多少个数。

对于询问 $n$：

- 令 $k_0=\left\lfloor \dfrac{n}{m^2} \right\rfloor$，$r=n\bmod m^2$。
- 枚举少用 $t$ 个 $m^2$，其中 $t\in \{0,1,2,3,4\}$。
- 剩余 $s=r+t\cdot m^2$，若 $s\le L$，则候选答案为 $(k_0-t)+dp[s]$。
- 取所有候选答案的最小值。

:::warning[正向背包 45 分做法]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll INF=1e18;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    ll t;cin>>t;
    while(t--){
        ll m,q;cin>>m>>q;
        vector<ll> v(q+1);
        ll maxn=0;
        for(ll i=1;i<=q;i++){
            cin>>v[i];
            maxn=max(maxn,v[i]);
        }
        ll M=m*m;
        ll L=maxn;
        vector<ll> dp(L+1,INF);
        dp[0]=0;
        for(ll x=1;x<=m;x++){
            ll w=x*x;
            for(ll j=w;j<=L;j++)if(dp[j-w]+1<dp[j])dp[j]=dp[j-w]+1;
        }
        for(ll i=1;i<=q;i++){
            ll n=v[i];
            ll k0=n/M;
            ll r=n%M;
            ll ans=INF;
            for(ll tt=0;tt<=k0;tt++){
                ll s=r+tt*M;
                if(s>L)continue;
                if(dp[s]==INF)continue;
                ans=min(ans,(k0-tt)+dp[s]);
            }
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```
其实这个本质上和上面的暴力没有太大区别，只是换了种写法。
:::

## 反向背包

假设用了 $k$ 个 $m^2$，总和为 $k\cdot m^2$，目标是 $n$，需要倒扣：

$$
D=k\cdot m^2-n
$$

把一些 $m^2$ 改成 $x^2,\quad 1\le x\le m-1$，倒扣量为 $m^2-x^2$。

定义：

$$
dp[j]=\min(dp[j],dp[j-(m^2-x^2)]+1)
$$

这是一个完全背包。

:::info[背包上限]{open}
因为候选 $k\le p+4$，所以倒扣量 $D=kM-n\le (p+4)M-n=4M-r\le 4M$，所以背包只需要开到 $4m^2$。
:::

对于候选 $k$，计算 $D=k\cdot m^2-n$，若 $k\cdot m^2\le n,\quad D\le 4m^2,\quad dp[D]\ne +\infty,\quad dp[D]\le k$，则 $k$ 可行。

等价地，令

$$
S=\{k\mid k\cdot m^2\le n,\ D\le 4m^2,\ dp[D]\ne +\infty,\ dp[D]\le k\}
$$

则答案为 $\min S$。

:::info[算法整体思路]{open}
1. 令 $M=m^2$，背包上限 $L=4M$。
2. 初始 $dp[0]=0$，其余为 $+\infty$。
3. 对每个 $x=1$ 到 $m-1$，令 $d=M-x^2$，做完全背包。
4. 对每个询问 $n$：\
$\space\space\space\space\circ\space$ 令 $k_0=\left\lfloor \dfrac{n}{M} \right\rfloor$。\
$\space\space\space\space\circ\space$ 枚举 $k=k_0$ 到 $k_0+4$，找到第一个可行的 $k$ 输出。
:::

:::info[复杂度分析]{open}
- 背包：$O(m^3)$
- 询问：$O(q)$
- 总时间：$O(m^3+q)$
- 空间：$O(m^2)$

由于 $\sum m\le 500$，可以通过。
:::

:::success[AC Code]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll INF=1e18;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    ll t;cin>>t;
    while(t--){
        ll m,q;cin>>m>>q;
        vector<ll> v(q+1);
        for(ll i=1;i<=q;i++)cin>>v[i];
        ll M=m*m;
        ll L=4*M;
        vector<ll> dp(L+1,INF);
        dp[0]=0;
        for(ll x=1;x<=m-1;x++){
            ll d=M-x*x;
            for(ll j=d;j<=L;j++){
              if(dp[j-d]+1<dp[j])dp[j]=dp[j-d]+1;
            }
        }
        for(ll i=1;i<=q;i++){
            ll n=v[i];
            ll k0=n/M;
            ll ans=INF;
            for(ll k=k0;k<=k0+4;k++){
                ll D=k*M-n;
                if(D<0||D>L)continue;
                if(dp[D]==INF)continue;
                if(dp[D]<=k){
                    ans=k;
                    break;
                }
            }
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```
:::
