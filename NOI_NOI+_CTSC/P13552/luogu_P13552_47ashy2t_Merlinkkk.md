调整法证明，先与后加更优。

分成 $k$ 组，每组取按位与加起来。

从高到低位贪心。

首先如果能把所有的 $1$ 都单独分一组则把所有 $1$ 单独分一组再递归处理更低位的 $0$。

否则，把 $0$ 单独分一组，$1$ 递归处理分组，因为 $1$ 的高位一定更优。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

ll ans;

void solve(vector<int> v, int k, int bit) {
    if (bit < 0 || v.empty() || k == 0) return;
    int up = 0;
    for (int x : v) {
        if ((x >> bit) & 1) up++;
    }
    if (up < k) {
        vector<int> nxt;
        for (int x : v) {
            if ((x >> bit) & 1) {
                ans += x;
                k--;
            } else {
                nxt.push_back(x);
            }
        }
        solve(nxt, k, bit - 1);
    } else {
        bool has_zero = (up < (int)v.size());
        if (has_zero) {
            ans += (ll)(k - 1) * (1LL << bit);
        } else {
            ans += (ll)k * (1LL << bit);
        }
        vector<int> nxt;
        int and_zero = -1;
        for (int x : v) {
            if ((x >> bit) & 1) {
                nxt.push_back(x ^ (1 << bit));
            } else {
                and_zero &= x;
            }
        }
        if (and_zero != -1) {
            nxt.push_back(and_zero);
        }
        solve(nxt, k, bit - 1);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) {
        int n, k;
        cin >> n >> k;
        vector<int> a(n);
        for (int i = 0; i < n; i++) {
            cin >> a[i];
        }
        ans = 0;
        solve(a, k, 29);
        cout << ans << '\n';
    }
    return 0;
}
```
