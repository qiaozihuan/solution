简单题，

设 $q_i=\sum_{j=1}^i T_j$，$Q_i=\sum_{j=1}^i C_j$，也就是两个前缀和。

设 $dp_i$ 表示前 $i$ 个任务完成所需的最小费用，然后我们发现需要算出前面的完成时间，这与前面的启动次数是有关的。

于是转换思路，每次启动，直接将后面所有任务因为这次启动而额外造成的费用直接加上。

得：

$$
dp_i=\min_{1\le j\lt i} \{dp_j+s(Q_n-Q_j)+(q_i-q_j)(Q_n-Q_j)\}
$$

化简得到：

$$
dp_i-q_iQ_n=-Q_jq_i+dp_j+sQ_n-sQ_j-q_jQ_n+q_jQ_j
$$

然后用李超线段树计算即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define for1(i,a,b) for(ll i=(a);i<=(b);++i)
#define for0(i,a,b) for(ll i=(a);i>=(b);--i)
const ll N = 3e5+10, M = 0;
const ll MOD = 0;
#define ls (root << 1)
#define rs (root << 1|1)
#define mid (l+r >> 1)

ll rk[N];

struct line {
    ll k, b = 1e18;
    inline ll get (ll x) {return k*x+b;}
} tree[N << 2];

inline bool better (line a, line b, ll x) {return a.get (x) < b.get (x);}

inline void insert (ll root, ll l, ll r, line x){
    if (better (x, tree[root], rk[mid])) swap (tree[root], x);
    if (l == r) return ;
    if (better (x, tree[root], rk[l])) insert (ls, l, mid, x);
    if (better (x, tree[root], rk[r])) insert (rs, mid+1, r, x);
}

inline line query (ll root, ll l, ll r, ll x){
    if (l == r) return tree[root];
    line temp = x <= rk[mid] ? query (ls, l, mid, x) : query (rs, mid+1, r, x);
    return better (temp, tree[root], x) ? temp : tree[root];
}

ll n, s, dp[N], q[N], Q[N], t[N], c[N];

signed main (){
    ios::sync_with_stdio (0);
    cin.tie (0), cout.tie (0);
    cin >>n >>s;
    for1 (i, 1, n){
        cin >>t[i] >>c[i];
        q[i] = q[i-1]+t[i];
        Q[i] = Q[i-1]+c[i];
        rk[i] = q[i];
    }
    sort (rk+1, rk+n+1);
    for1 (i, 1, n){
        insert (1, 1, n, (line) {-Q[i-1], dp[i-1]+s*Q[n]-s*Q[i-1]-q[i-1]*Q[n]+q[i-1]*Q[i-1]});
        line best = query (1, 1, n, q[i]);
        dp[i] = best.get (q[i])+q[i]*Q[n];
    }
    cout <<dp[n];
    return 0;
}
```
