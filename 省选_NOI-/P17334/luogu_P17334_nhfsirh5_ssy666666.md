十分有趣的题目，赛时 $45$ 分还是太弱了。

## 一些定义

定义 $sum_i = \sum_{j=1}^i a_i$。

定义序列 $p$ 为答案对应的排列。

## 正确解法

首先这个最大值、最小值一看就不好处理，所以先把贡献给拆了。

定义 $d_i$ 表示在 $p$ 中，设 $p_{dir} = i$，则 $d_i=[p_{dir - 1} < i] + [p_{dir + 1} < i]$，那么

$$t(p) = \sum_{i=1}^n sum_{\max(p_{i-1},p_i)} - sum_{\min(p_{i-1},p_i) - 1}$$

$$=\sum_{i=1}^n \left[ d_isum_i - (2-d_i)sum_{i-1} \right]$$

$$=\sum_{i=1}^n d_i(sum_i+sum_{i-1})-2\sum_{i=1}^nsum_{i-1}$$

考虑 $d$ 的本质是什么。可以发现，这其实类似长度为 $2n$ 的括号序列匹配，当 $d_i=0$，对应相当于 `((`，$d_i=1$ 对应 `)(`，$d_i=2$ 对应 `))`，其中 `(` 表示 $-sum_{i-1}$，`)` 表示 $sum_i$。

到这里其实已经可以直接做了，我们考虑如果我们已知长度为 $i-1$ 的答案怎么推到 $i$。此时我们加入了数 $i$，由于没有大于 $i$ 的数，所以目前 $d_i$ 只能等于 $2$，即对应 `))`，此时，我们需要在前面的所有 `)` 中任选一个改为 `(`，此时即为一个满足条件的括号序列。

对应的，这相当于把一个 $d_j$ 减小 $1$。我们贪心地选择所有可能的 $j$ 中，$sum_j+sum_{j-1}$ 最大的即可。

## AC Code

这里用的是官解做法，把前一项拆了一个 $1$ 出去。

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int , int>
using namespace std ;
const int MAXN = 2e5 + 7 ;

int a[MAXN] , sum[MAXN] ;
priority_queue<pii> g ;
int t[MAXN] ;
void solve() {
    int n ;
    cin >> n ;
    
    for (int i = 1 ; i <= n ; i ++) {
        cin >> a[i] ;
        sum[i] = sum[i - 1] + a[i] ;
    }

    if (n == 1) {
        cout << a[1] << "\n" ;
        return ;
    }

    while (!g.empty())    g.pop() ;
    
    int ans = sum[n] ;
    g.push({sum[1] , 1}) ;

    t[1] = 0 ;
    for (int i = 2 ; i <= n ; i ++) {
        t[i] = 1 ;
    }
    
    for (int i = 2 ; i <= n ; i ++) {
        ans -= g.top().first ;
        int dir = g.top().second ;
        t[dir] -- ;
        if (t[dir] == -1) {
            g.pop() ;
        }

        g.push({sum[i] + sum[i - 1] , i}) ;
        ans += sum[i] + sum[i - 1] ;
    }

    cout << ans << "\n" ;
}

signed main() {
    ios::sync_with_stdio(0) ;
    cin.tie(0) ;
    cout.tie(0) ;

    int t ;
    cin >> t ;
    while (t--) {
        solve() ;
    }
    
    return 0 ;
}
```
