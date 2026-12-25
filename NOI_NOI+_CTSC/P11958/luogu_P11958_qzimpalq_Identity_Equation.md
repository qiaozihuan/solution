容易看出除了 $a$ 的正负性全相同，最优是不划分，否则等价于选择任意个不相交区间使得 $\sum a_l \times a_r$ 最小。

假设 $f_i$ 表示到第 $i$ 这个位置强制选的最小值。 特殊的令 $f_0 = 0$。

$$
f_i=\min_{j=1}^{i-1}(a_i \times a_j + \min_{k=0}^{j-1}f_k)
$$

显然可以斜率优化。

```cpp
#include <bits/stdc++.h>
#define int long long 

using namespace std;
struct Line {
    int k, b;
    int val(int x) {return k * x + b; }
    bool empty = 1;
};
struct Node {
    int l, r;
    Line mn;
    Node *ls = nullptr, *rs = nullptr;
    Node(int x, int y): l(x), r(y) {}
    void ins(Line k) {
        if (mn.empty) mn = k;
        int mid = l + r >> 1;
        bool cmpl = k.val(l) < mn.val(l);
        bool cmpmid = k.val(mid) < mn.val(mid);
        if (cmpmid) swap(k, mn);
        if (l == r) return;
        if (cmpl != cmpmid) {if (!ls) ls = new Node(l, mid); ls -> ins(k); }
        else {if (!rs) rs = new Node(mid + 1, r); rs -> ins(k);}
    } 
    int query(int x) {
        int res = 0; if (!mn.empty) res = mn.val(x);
        int mid = l + r >> 1;
        if (mid >= x && ls) res = min(res, ls -> query(x));
        if (mid < x && rs) res = min(res, rs -> query(x));
        return res; 
    }
};
const int N = 1e6 + 5;
int a[N], f[N];
signed main() {
    Node rt(-1e7, 1e7);
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int n; cin >> n;
    for (int i = 1 ; i <= n ; i ++) cin >> a[i];
	auto [A, B] = minmax_element(a + 1, a + n + 1);
	if (*A >= 0 || *B <= 0) {
        cout << 1ll * *A * *B;
        return 0;
    }
    int mn = 0;
    for (int i = 1 ; i <= n ; i ++) {
        rt.ins({a[i], mn, 0});
        f[i] = rt.query(a[i]);
        mn = min(mn, f[i]);
    }
    cout << mn;
    return 0;
}
```
