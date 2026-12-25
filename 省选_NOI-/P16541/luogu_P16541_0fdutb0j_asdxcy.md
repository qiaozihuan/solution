### 思路

首先博弈论 dp 考虑从最终态推初始态。设计 $dp_{i}$ 表示填到后缀 $i$ 时 B 的最大幸福度。有转移：

$$
dp_i = \operatorname*{semax}_{j = i + 1} ^ {n + 1} dp_j + a_{j - 1}
$$

其中 $\operatorname*{semax}$ 表示次大值。

$a_i$ 带修，因此直接懒惰转移是困难的。由于值域很小，所以可以直接维护最大值和次大值的差值的绝对值。维护 $to_x$ 表示当前次大值为 $x$ 所需的差值。对于后缀而言，这个可以从右往左合并，因此可以把这个问题放到线段树上做。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int V = 55;
const int N = 1e5 + 5;
int n, Q, x, k, sum, a[N];

namespace SGT {
    #define mid ((L + R) >> 1)
    #define son p, L, R
    #define lson ls(p), L, mid
    #define rson rs(p), mid + 1, R
    
    int to[N << 2][V];

    inline int ls(int p) {
        return p << 1;
    }

    inline int rs(int p) {
        return p << 1 | 1;
    }

    inline void psup(int p) {
        for(int i = 0 ; i < V ; ++ i)
            to[p][i] = to[ls(p)][to[rs(p)][i]];

        return ;
    }

    inline void build(int p = 1, int L = 1, int R = n) {
        if(L == R) {
            for(int i = 0 ; i < V ; ++ i)
                to[p][i] = abs(i - a[L]);

            return ;
        }

        build(lson), build(rson), psup(p);

        return ;
    }

    inline void add(int x, int k, int p = 1, int L = 1, int R = n) {
        if(L == R) {
            for(int i = 0 ; i < V ; ++ i)
                to[p][i] = abs(i - k);

            return ;
        }

        if(x <= mid) add(x, k, lson);
        else add(x, k, rson);

        psup(p);

        return ;
    }

    #undef mid
    #undef son
    #undef lson
    #undef rson
}


using namespace SGT;
signed main() {
    ios_base :: sync_with_stdio(NULL);
    cin.tie(nullptr);
    cout.tie(nullptr);

    cin >> n >> Q;
    for(int i = 1 ; i <= n ; ++ i)
        cin >> a[i], sum += a[i];

    build();

    cout << (sum - to[1][0]) / 2 << '\n';
    while(Q --) {
        cin >> x >> k;
        ++ x;

        sum += k - a[x];
        a[x] = k;
        add(x, k);

        cout << (sum - to[1][0]) / 2 << '\n';
    }

    return 0;
}
```
