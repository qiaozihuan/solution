贪心考虑怎么填是最优的。

首先对于 $a_{i} \ge 0$ 的位置，往前面尽量连边是最优的，对于 $a_{i}<0$ 的位置，不连边是最优的。于是有一个思路是，把非负数取出来，从后往前依次填，把正数取出来，从前往后依次填，可以保证对于非负数所有点都向前有边，负数所有点都向前无边。

但是这样有问题，因为如果最后面有一段连续的负数，这一段负数无法保证和前面的连通。如果想连通需要每个点至少连出一条边，那么有一个策略，不断跳后缀最大值，把这个点前面还没连的点连到这个位置，后面的递归继续跳，这显然是答案的上界，因为对于一个后缀最大值，它只能对前面的位置有贡献，而且边数也无法减少。于是我们会算答案了，对于最后一个非负数前面的直接算，后面的递归跳，可以拍一下发现是对的。

考虑怎么构造，我们让非负数把序列分成若干段，每个非负数都要往前连边，所以直接倒着从 $1$ 开始填。但问题是，怎么保证最后一段的负数被后缀最大值划分成段后，每一段所有点向那一段最后一个点连边，且每一段之间可以通过一条边连起来。一般的构造不太容易做到这一点，我们可以考虑设一个 $pos$ 表示接下来的段连接到哪个点，初始 $pos$ 是第一段最后一个数，我们先不填它，向后遍历每一段，如果长度是 $1$ 直接填，否则先填那一段的最后一个位置，然后把 $pos$ 填了，从前往后填扫到的那一段的每个位置，保留倒数第二个不填，设为新的 $pos$。

这个构造我也在纸上画了一下才想到，刚开始很容易想成向上一段的最后一个点连边，但是显然不对，总之多画一下就可以想清楚了。

注意特判全是负数的情况。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5 + 5;
const int K = 21;
int t, n, a[N], s[N], f[N][K], p[N], ans, pos, cnt, sum, last;
vector<int> vec;
vector<int> ve;
struct Node {
    int l, r;
}q[N];
int Query (int l, int r) {
    int tmp = s[r - l + 1];
    int x = f[l][tmp], y = f[r - (1ll << tmp) + 1][tmp];
    if (a[x] <= a[y]) return y;
    else return x;
}
void solve () {
    cin >> n;
    vec.clear();
    for (int i = 1; i <= n; ++ i) {
        cin >> a[i];
        p[i] = 0;
        f[i][0] = i;
    }
    s[1] = 0;
    for (int i = 2; i <= n; ++ i) {
        s[i] = s[i / 2] + 1;
    }
    for (int j = 1; (1ll << j) <= n; ++ j) {
        for (int i = 1; i + (1ll << j) - 1 <= n; ++ i) {
            int x = f[i][j - 1], y = f[i + (1ll << (j - 1))][j - 1];
            if (a[x] <= a[y]) f[i][j] = y;
            else f[i][j] = x;
        }
    }
    for (int i = n; i >= 1; -- i) {
        if (a[i] >= 0) {
           vec.push_back(i);
        }
    }
    ans = cnt = sum = 0;
    for (int i = 1; i <= n; ++ i) {
        if (a[i] > 0) {
            ans += (a[i] * (i - 1));
        }
    }
    pos = - 1;
    for (int i = n; i >= 1; -- i) {
        if (a[i] >= 0) {
            pos = i + 1;
            break;
        }
    }
    if (pos == - 1) {
        pos = 1;
        ans -= a[Query(1, n)];
    }
    for (int i = 1; i < pos; ++ i) {
        if (a[i] < 0) {
            vec.push_back(i);
        }
    }
    if ((int)(vec.size()) > 0) {
        for (int i = 0; i < vec.size() - 1; ++ i) {
            ++ cnt;
            p[vec[i]] = cnt;
        }
    }
    if (vec.size() > 0) last = vec[(int)(vec.size()) - 1];
    else last = 0;
    while (pos <= n) {
        if (pos == n) {
            ans += a[pos];
            ++ sum;
            q[sum].l = q[sum].r = n;
            break;
        }
        int l = pos;
        pos = Query(l, n) + 1;
        ++ sum;
        q[sum].l = l, q[sum].r = pos - 1;
        ans += (a[pos - 1] * (pos - l));
    }
    cout << ans << '\n';
    int CXM = 0;
    if (last == 0) {
        CXM = 2;
        if (q[1].l == q[1].r) {
            last = q[1].l;
        } else {
            ++ cnt;
            p[q[1].r] = cnt;
            for (int i = q[1].l; i < q[1].r - 1; ++ i) {
                ++ cnt;
                p[i] = cnt;
            }
            last = q[1].r - 1;
        }
    } else {
        CXM = 1;
    }
    while (CXM <= sum) {
        if (q[CXM].r == q[CXM].l) {
            ++ cnt;
            p[q[CXM].l] = cnt;
        } else {
            ++ cnt;
            p[q[CXM].r] = cnt;
            ++ cnt;
            p[last] = cnt;
            for (int i = q[CXM].l; i < q[CXM].r - 1; ++ i) {
                ++ cnt;
                p[i] = cnt;
            }
            last = q[CXM].r - 1;
        }
        ++ CXM;
    }
    p[last] = n;
    for (int i = 1; i <= n; ++ i) {
        cout << p[i] << ' ';
    }
    cout << '\n';
}
signed main () {
   
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> t;
    while (t --) solve();
    return 0;
}
