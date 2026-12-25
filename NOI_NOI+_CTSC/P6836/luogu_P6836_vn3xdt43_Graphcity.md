非常有创意的一道动态规划。

首先考虑 $x=1$ 的情况，判断一个 $y$ 怎样才能够合法。

我们按照低位到高位的顺序考虑。对于最低位 $y_0$，那么 $a$ 的最低位个数必须得要大于等于 $y_0$。对于倒数第二位 $y_1$，$a$ 要在填补完 $y_0$ 之后还能够填出来 $y_1$，也就是说 $2y_1+y_0\le 2a_1+a_0$。

以此类推，合法的 **充要条件** 就是 $\forall i\in [0,60)$，都得有 $\sum_{j\le i}2^jy_j\le \sum_{j\le i}2^ja_j$。

接下来我们加入 $x$​，此时合法的充要条件就是 $\forall i\in [0,60)$，都得有 $\sum_{j\le i}2^jy_j\le \dfrac{\sum_{j\le i}2^ja_j}{x}$。

我们发现右边是定值。那我们就要对左边计数。考虑动态规划，转移我们从高位推到低位，设 $f_{i,j}$ 表示考虑到第 $i$ 位，且 $y$ 的前 $i$ 位 $\le j$ 的合法 $y$ 个数。

首先预处理 $g_i=f_{i,s_i}$（$s_i$ 是之前我们预处理出的限制条件）。如果 $j\ge s_i$，那答案显然就是 $g_i$。

当 $y$ 的第 $i$ 位为 0 时，答案为 $f_{i-1,j}$。接下来我们讨论 $y$ 的第 $i$ 位取值为 1 的情况。

如果 $j\ge 2^{i+1}-1$，那么这一位就相当于没有限制，答案为 $g_{i-1}$。

否则，如果 $j\ge 2^i$，那我填了 1 之后还会对接下来一位有影响，答案为 $f_{i-1,j-2^i}$。

边界条件是 $f_{0,k}=\min(s_0,y,1)+1$。

我们发现这个转移非常厉害，它每一次只会递归到下一层的一个 $f$。那我们直接记忆化搜索就可以做到 $O(qk^2)$。

```cpp
#include<bits/stdc++.h>
#include "biscuits.h"
#define ll long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=2e5;

ll f[64],cnt[64],sum[64];
ll F(ll id,ll y,int op=1)
{
    if(id==0) return min(min(sum[0],y),1ll)+1;
    if(op==1 && y>=sum[id]) return f[id];
    ll res=F(id-1,y);
    if(y>=(1ll<<id+1)-1) res+=f[id-1];
    else if(y>=(1ll<<id)) res+=F(id-1,y-(1ll<<id));
    return res;
}
ll Solve(ll x)
{
    For(i,0,59) sum[i]=cnt[i]*(1ll<<i);
    For(i,1,59) sum[i]+=sum[i-1];
    For(i,0,59) sum[i]/=x;
    For(i,0,59) f[i]=F(i,sum[i],0);
    return f[59];
}
ll count_tastiness(ll x,vector<ll> a)
{
    memset(f,0,sizeof(f)),memset(cnt,0,sizeof(cnt));
    for(int i=0;i<a.size();++i) cnt[i]=a[i];
    return Solve(x);
}
```
