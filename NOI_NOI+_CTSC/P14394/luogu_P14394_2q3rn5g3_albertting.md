这东西紫在哪？？？

### 思考

把一个套娃的两个属性看作一个点对。

发现“套住”是一个二维严格偏序关系，一个能被连续套住的是一条上升子序列。

“没有被套住的”意思就是最外层的套娃数量，也就是套娃的组数。于是这就是一个最小链覆盖问题。

由 Dilworth 定理（偏序分解定理），最小链覆盖数等于最长反链长度，于是转化为求最长**非严格**递减子序列，这里的非严格不仅体现在纵坐标，横坐标也是一样的。

这里涉及一个查询的问题，可以离线下来排序，在处理非严格递减子序列的过程中给求了。

可以选择离散化后 Fenwick 维护。 

### Code

```cpp
// Author: albertting
// Time: Gunmu
#include <bits/stdc++.h>
#define __Made return
#define in 0
#define China__ ;
#define ll long long
#define ld long double
#define lll __int128
#define pb push_back
#define eb emplace_back
#define uset unordered_set
#define umap unordered_map
using namespace std;

struct Fenwick {
    vector<int> tree;
    int n;

    Fenwick(int size) : n(size), tree(size + 1, 0) {}

    int lowbit(int x) {
        return x & -x;
    }

    void update(int pos, int delta) {
        while(pos) {
            tree[pos] = max(tree[pos], delta);
            pos -= lowbit(pos);
        }
    }

    int query(int pos) {
        int res = 0;
        while(pos <= n) {
            res = max(res, tree[pos]);
            pos += lowbit(pos);
        }
        return res;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0), clog.tie(0);
    
    int n, q;
    cin >> n >> q;
    vector<tuple<int, char, int, int> > qrys;
    vector<int> xs;
    qrys.reserve(n + q);
    xs.reserve(n + q);
    for(int i = 1; i <= n; i++) {
        int x, y;
        cin >> x >> y;
        qrys.eb(y, 'a', x, i);
        xs.pb(x);
    }
    vector<int> ans(q + 1);
    for(int i = 1; i <= q; i++) {
        int x, y;
        cin >> x >> y;
        qrys.eb(y, 'q', x, i);
        xs.pb(x);
    }
    ranges::sort(xs);
    xs.erase(unique(xs.begin(), xs.end()), xs.end());
    int N = xs.size();
    ranges::sort(qrys, [](const tuple<int, char, int, int>& a, const tuple<int, char, int, int>& b) {
        auto& [y1, op1, x1, i1] = a;
        auto& [y2, op2, x2, i2] = b;
        if(y1 != y2) return y1 < y2;
        if(op1 != op2) return op1 < op2;
        if(x1 != x2) return x1 > x2;
        return i1 < i2;
    });
    Fenwick tr(N + 1);
    for(auto& [y, op, x, i] : qrys) {
        x = distance(xs.begin(), lower_bound(xs.begin(), xs.end(), x)) + 1;
        if(op == 'a') {
            tr.update(x, tr.query(x) + 1);
        } else {
            ans[i] = tr.query(x);
        }
    }
    for(int i = 1; i <= q; i++) cout << ans[i] << '\n';

    __Made in China__
}
```
