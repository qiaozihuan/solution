先考察能不能直接贪心做。

比方说有规律的填入最大的数和最小的数，如果你是外星人能够给出这种贪心策略我没话说，反正我不会。

此时需要一些手法，比方说二分。

二分后转化为 $01$ 问题，现在变成让你插入一些 $0/1$，使得最后剩下的那个数是 $1$。

你发现直接填和最开始的外星人做法没有本质区别，思考这种值域为 $2$ 带给我们的特殊性。

由于每次加入的数的个数都是一定的，也就是整个过程的结构都是一定的，只是其中填的数有不同，不妨设计一个 DP，在跑这个的过程中记录一下该位置为 $1$ 的最少花费 $1$ 的数量，为 $0$ 的花费显然为 $0$。

这样规避了一次操作到底是选 $0$ 还是 $1$ 的问题，同样，转移和最后的 check 已经是简单的了。

这同样也是中位数类问题的经典解法，决策类问题转最优化问题。

code：

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 2e5 + 5;

int n, m;
int d[N], p[N], val[N];

inline bool check ( int mid ) {
    deque < int > q;
    for ( int i = 1; i <= n; i ++ ) {
        if ( val[i] ) {
            q.push_back ( val[i] >= mid ? 0 : 1e11 );
        }
        else {
            q.push_back ( 1 );
        }
    }
    while ( q.size () > 1 ) {
        int a = q[0], b = q[1], c = q[2];
        q.pop_front (), q.pop_front (), q.pop_front ();
        int res = 1e11;
        res = min ( res, a + b ), res = min ( res, b + c ), res = min ( res, a + c );
        q.push_back ( res );
    }
    int cnt = 0;
    for ( int i = m + 1; i <= n; i ++ ) {
        cnt += d[i] >= mid;
    }
    return q[0] <= cnt;
}

signed main () {
    ios :: sync_with_stdio ( false );
    cin.tie ( 0 ), cout.tie ( 0 );
    cin >> n >> m;
    for ( int i = 1; i <= m; i ++ ) {
        cin >> d[i] >> p[i];
        val[p[i]] = d[i];
    }
    for ( int i = m + 1; i <= n; i ++ ) {
        cin >> d[i];
    }
    int l = 0, r = 1e9 + 1;
    while ( l + 1 < r ) {
        int mid = l + r >> 1;
        if ( check ( mid ) ) {
            l = mid;
        }
        else {
            r = mid;
        }
    }
    cout << l;
    return 0;
}
```
