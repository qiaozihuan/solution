注意到一个序列合法当且仅当不存在一个位置既是前缀最大值又是后缀最小值（也就是每个位置都在一个逆序对中）。证明：如果不存在，那么取所有前缀最大值作为一个序列，后缀最小值作为另一个序列即可。否则存在位置 $i$，那么所有极长不下降子序列都经过 $i$。

先选出来所有 $b>0$ 的位置，此时有一些位置不合法（既是前缀最大值又是后缀最小值），对于一个不合法的位置，可以选择不选它了，或者选一个 $b\le 0$ 的位置让它合法。

对于每个 $b\le 0$ 的位置，选择它之后能从不合法变成合法的位置构成一个区间。所以问题就转化成，有一个正整数序列，和若干个区间，每个区间有一个代价。选若干个区间，最大化这些区间的并在序列上的和减去区间的代价和。

按照左端点排序，$f_r$ 表示最大右端点为 $r$ 的答案，线段树优化 dp 即可。时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 1e6 + 5;
int n, a[N], b[N], f[N], sum[N];
vector<pair<int, int>> ve[N];
int maxn[N << 2];
void upd(int p, int l, int r, int x, int v) {
    if(l == r) {
        maxn[p] = max(maxn[p], v);
        return;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) upd(p << 1, l, mid, x, v);
    else upd(p << 1 | 1, mid + 1, r, x, v);
    maxn[p] = max(maxn[p << 1], maxn[p << 1 | 1]);
}
int query(int p, int l, int r, int L, int R) {
    if(L <= l && r <= R) return maxn[p];
    int mid = (l + r) >> 1;
    if(R <= mid) return query(p << 1, l, mid, L, R);
    if(L > mid) return query(p << 1 | 1, mid + 1, r, L, R);
    return max(query(p << 1, l, mid, L, R), query(p << 1 | 1, mid + 1, r, L, R));
}
void solve() {
    cin >> n;
    for(int i = 1; i <= n; i++) ve[i].clear(), f[i] = 0;
    for(int i = 1; i <= (n << 2); i++) maxn[i] = -1e18;
    for(int i = 1; i <= n; i++) cin >> a[i];
    for(int i = 1; i <= n; i++) cin >> b[i];
    vector<int> cnt(n + 2);
    int mx = 0, ans = 0;
    for(int i = 1; i <= n; i++) {
        if(b[i] > 0) {
            ans += b[i];
            mx = max(mx, a[i]);
            if(a[i] == mx) cnt[i]++;
        }
    }
    int mn = 1e18;
    for(int i = n; i >= 1; i--) {
        if(b[i] > 0) {
            mn = min(mn, a[i]);
            if(a[i] == mn) cnt[i]++;
        }
    }
    vector<int> pos;
    for(int i = 1; i <= n; i++) if(cnt[i] == 2) pos.push_back(i), ans -= b[i];
    int m = pos.size();
    vector<int> val(m);
    for(int j = 0; j < m; j++) {
        val[j] = a[pos[j]];
        sum[j + 1] = sum[j] + b[pos[j]];
    }
    for(int i = 1; i <= n; i++) if(b[i] <= 0) {
        int x = lower_bound(pos.begin(), pos.end(), i) - pos.begin();
        if(x < pos.size() && a[pos[x]] < a[i]) {
            int p = lower_bound(val.begin(), val.end(), a[i]) - val.begin();
            p--;
            ve[x + 1].push_back({p + 1, -b[i]});
        }
        if(x > 0 && a[pos[x - 1]] > a[i]) {
            int p = upper_bound(val.begin(), val.end(), a[i]) - val.begin();
            ve[p + 1].push_back({x, -b[i]});
        }
    }
    mx = 0;
    for(int i = 1, j = 0; i <= n; i++) {
        while(j + 1 < i) mx = max(mx, f[j + 1]), j++;
        for(auto [r, w] : ve[i]) {
            f[r] = max(f[r], sum[r] - w + max(mx - sum[i - 1], i < r ? query(1, 1, n, i, r - 1) : (int)-1e18));
            upd(1, 1, n, r, f[r] - sum[r]);
        }
    }
    cout << ans + *max_element(f + 1, f + n + 1) << "\n";
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    int C, T; cin >> C >> T;
    while(T--) solve();

}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
