# P17693 砕月 题解

:::info[AI 使用声明]
本文使用 AI 更正格式（整理列表和表格）和语病，保证人类的贡献大于 AI。代码和思路讲解部分均是本人完成。
:::

## 题意

注意[题目](https://www.luogu.com.cn/problem/P17693)所求的是 $a$ 的数量对 $998244353$ 取模后的值。

## 思路

直接从 $p$ 出发去重是非常困难的。因此，我们考虑刻画 $a$ 合法的充要条件。

对于一个给定的数组 $a$，如果它能够由某个 $p$ 生成，那么当我们按顺序从前往后填入元素时，最理想的放置策略就是让 $p_i = a_i$ 依次对应填入。

即 $a$ 可以被某个 $p$ 生成 $\Leftrightarrow$ 对任意 $i \in [1, n]$，满足：

- 当前位置 $i$ 足够靠后，即 $i \ge x_{a_i}$。
- 前面已经出现过足够大的数，即 $\max_{1 \le j < i} a_j \ge y_{a_i}$。

发现 $n \le 5000$ 较小，可以设计一个 $O(n^2)$ 的计数 dp 来解决。

## 状态设计

考虑什么因素会影响之后的决策：

- 填到了第几个数。
- 当前前缀最大值。

于是我们可以很自然的想到设计 $dp_{i,j}$ 表示当前已经填了 $i$ 个数，且**当前填入的所有数中的最大值为 $j$ 的方案数**。

## 状态转移和优化

考虑新数 $t$ 与最大值 $j$ 的关系：

### $j < t$

此时，$t$ 成为新的全局最大值。同时 $t$ 必须满足 $i+1\ge x_t$ 或者 $j\ge y_t$。

对于固定的 $i$ 和 $t$，若 $i+1\ge x_t$，则所有满足 $j<t$ 的状态均合法；否则，必须满足 $y_t\le j<t$。

因此，$j$ 构成一个连续区间。故我们可以对上一层 dp 数组求前缀和，从而快速计算区间内所有状态的贡献。

### $j > t$

此时，$t$ 没有成为新的全局最大值，全局最大值仍为 $j$。新数 $t$ 同样必须满足 $i+1\ge x_t$ 或者 $j\ge y_t$。

对于这一部分，我们利用辅助数组 $c$ 维护满足条件的数的数量。初始时，将每个数 $v$ 计入 $c_{\max(v,y_v)}$；当 $i+1=x_v$ 时，再将其从 $c_{\max(v,y_v)}$ 移至 $c_v$，以维护当前的统计信息。

随后从小到大枚举 $j$，累加 $c_j$ 得到当前的统计结果，并据此计算状态转移的贡献。这样就不用枚举所有可能的 $t$ 了。

因为只有上一层状态是有用的，故可以使用滚动数组优化。

## 代码

:::warning[先自己写]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i,a,b) for(int i=(int)(a);i<=(int)(b);++i)
#define repr(i,a,b) for(int i=(int)(a);i>=(int)(b);--i)
#define pb push_back
#define mp make_pair
typedef long long ll;
constexpr int inf=0x3f3f3f3f;
constexpr int mod=998244353;
constexpr int maxn=5005;

int n,x[maxn],y[maxn];
ll dp[2][maxn],s[maxn];
int c[maxn];

inline void solve(){
    cin>>n;
    rep(i,1,n)cin>>x[i];
    rep(i,1,n)cin>>y[i];

    memset(dp,0,sizeof(dp));
    memset(c,0,sizeof(c));
    dp[0][0]=1;

    rep(v,1,n)c[max(v,y[v])]++;

    rep(i,0,n-1){
        int cur=i&1,nxt=cur^1;

        rep(v,1,n){
            if(x[v]==i+1){
                c[max(v,y[v])]--;
                c[v]++;
            }
        }

        s[0]=dp[cur][0];
        rep(j,1,n)s[j]=(s[j-1]+dp[cur][j])%mod;

        rep(j,0,n)dp[nxt][j]=0;

        int cnt=0;
        rep(j,1,n){
            cnt+=c[j];
            dp[nxt][j]=(dp[nxt][j]+1LL*(cnt-i)*dp[cur][j])%mod;
        }

        rep(v,1,n){
            int l=(i+1>=x[v]?0:y[v]);
            int r=v-1;
            if(l<=r){
                ll val=s[r]-(l?s[l-1]:0);
                if(val<0)val+=mod;
                dp[nxt][v]=(dp[nxt][v]+val)%mod;
            }
        }
    }

    cout<<dp[n&1][n]<<'\n';
}

int main(){
    // freopen("tmp.in","r",stdin);
    cin.tie(0),cout.tie(0)->ios::sync_with_stdio(0);
    // srand((unsigned)(time(NULL)));

    int T;
    cin>>T;
    while(T--)solve();

    return 0;
}
```
:::

## 总结 + 复杂度分析

通过条件转化成计数 dp，结合前缀和与桶优化，达到了 $O(n^2)$ 时间、$O(n)$ 空间复杂度。可以完成 [AC](https://www.luogu.com.cn/record/303112793)。

:::info[说句闲话]
猜测题面中的意向代表：

1. 击碎月亮 ——AC 此题。
2. 击碎天穹 —— 相对暴力的计数 dp。
3. 梦想在某一个事物之上的倒影 —— 不从 $p$ 出发去重，转而考虑 $a$ 合法的充要条件。
4. 看自己的本心到底是什么 —— 重新审视题目究竟要求什么。
5. 朝着这个方向去追逐 —— 用桶和前缀和优化 dp。
6. 月亮也就轻松被打碎了 —— 轻↑松↑切↑掉↓蓝题\~
:::
