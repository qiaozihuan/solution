## 观察 1

考虑到 $T(n) = 2T(n/2) + O(n)$ 这个恰好是 $O(n\log n)$ 的，实际上带入算一算，恰好是题目给的。

## 做法

所以考虑分治，当构造 $n$ 个点的时候，分成两半：

- 左边 $\left\lceil \frac{n}{2} \right\rceil$ 个点，递归调用一次。
- 右边 $\left\lfloor \frac{n}{2} \right\rfloor$ 个点，直接拿左边的点加上同一个**单位向量**，这样就多了 $\left\lfloor \frac{n}{2} \right\rfloor$ 个点对。

那么这个单位向量怎么取呢？随机！

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define pii array<int, 2>
#define endl "\n"

#define double long double

mt19937_64 rng(time(0));

const int V = 1e13;
using Point = array<double, 2>;
const double pi = acosl(-1);

void solve() {
    int n;
    cin >> n;
    auto dfs = [&](this auto &&dfs, int n) -> vector<Point> {
        if (n == 1) return {Point{0, 0}};
        auto A = dfs((n+1)/2);
        double a = (double)(rng()%(int)(pi*V))/V;
        int len = A.size();
        for (int i = 0; i < len; i++) {
            auto tmp = A[i];
            tmp[0] += cosl(a), tmp[1] += sinl(a);
            A.push_back(tmp);
        }
        while ((int)A.size() > n) A.pop_back();
        return A;
    };

    auto res = dfs(n);
    for (auto [x, y] : res) {
        cout << (int)(x*V) << " " << (int)(y*V) << endl;
    }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t = 1;
    cin >> t;
    while (t--) solve();
    return 0;
}
```
