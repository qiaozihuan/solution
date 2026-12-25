下文默认数组下标以 $1$ 开始。

若回答询问时不需要特殊处理开头，对于相同的数组 $a,c$，不同开头的询问，得到的 $b$ 数组是一个固定数组的循环移位。断环为链，先处理出这个固定数组。则一次修改对这个固定数组的修改量是 $\Omicron(1)$ 的。特殊处理开头，可以看作修改这个固定数组的开头处。

可以快速得到 $b$ 数组，于是现在问题仅在于如何处理询问。询问可以变为找一个最大的 $x$，使得存在一个极长 $0$ 段，其左端距离 $b_1$ 有 $\ge x$ 格，右端距离 $b_n$ 有 $\ge x-1$ 格。

显然可以二分答案 $x$。对一个 $x$，检查第一个左端点在 $x+1$ 及其右边的极长 $0$ 段，其右端点是否超出 $n-x+1$。这可以通过用 `std::set` 维护极长 $0$ 段做到。修改时，分讨即可。

时间复杂度 $\Omicron(n\log n + q\log^2 n)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn = 200007, ee = 1e9, p = 1e9 + 7;
int n, m, a[maxn], b[maxn], c[maxn], R[maxn];
set<int> st;
void add(int x) {
    st.insert(x), R[x] = x;
    auto it = st.find(x);
    auto nxt = next(it);
    if (nxt != st.end() && *nxt == x + 1) {
        R[x] = R[*nxt];
        st.erase(nxt);
        it = st.find(x);
    }
    if (it != st.begin()) {
        auto pre = prev(it);
        if (R[*pre] == x - 1) {
            R[*pre] = R[x];
            st.erase(x);
        }
    }
}
void del(int x) {
    auto it = prev(st.upper_bound(x));
    int l = *it;
    if (x < R[l]) {
        st.insert(x + 1);
        R[x + 1] = R[l];
    }
    if (x > l) R[l] = x - 1;
    else R[l] = 0, st.erase(l);
}
int calc(int x) {
    if (c[x]) return (a[x-1] * a[x]) % 10;
    else return (a[x-1] + a[x]) % 10;
}
void upd(int x, int to) {
    if (x >= 2*n || x <= 0) return;
    if (b[x] && !to) add(x);
    else if (!b[x] && to) del(x);
    b[x] = to;
}
bool check(int x, int v) {
    auto it = st.lower_bound(x + v);
    if (v <= 1) {
        if (it != st.end() && *it <= x + n - 1) return 1;
        return 0;
    }
    if (it != st.end() && R[*it] <= x + n - v) return 1;
    return 0;
}
int qry(int x) {
    int l = 0, r = n / 2, mid, res = -1;
    for (; l <= r;) {
        mid = (l + r) >> 1;
        if (check(x, mid)) res = mid, l = mid + 1;
        else r = mid - 1;
    }
    return res;
}
int main(void) {
    //freopen("data.in", "r", stdin);
    //freopen("data.out", "w", stdout);
    ios::sync_with_stdio(0), cin.tie(0);

    cin >> n >> m;
    char t;
    for (int i = 1; i <= n; i++) {
        cin >> a[i] >> t;
        c[i] = (t == '*');
        a[i + n] = a[i], c[i + n] = c[i];
        b[i] = b[i + n] = 1;
    }
    a[0] = a[n], c[0] = c[n];
    for (int i = 1; i < 2*n; i++) {
        upd(i, calc(i));
    }
    for (int i = 1, op, x, y; i <= m; i++) {
        cin >> op >> x;
        x++;
        if (op == 1) {
            cin >> y >> t;
            a[x] = a[x + n] = y, c[x] = c[x + n] = (t == '*');
            if (x == n) {
                a[0] = a[n], c[0] = c[n];
                upd(1, calc(1));
            }
            upd(x + n, calc(x + n)), upd(x + n + 1, calc(x + n + 1));
            upd(x, calc(x)), upd(x + 1, calc(x + 1));
        } else {
            int tmp = b[x];
            upd(x, a[x]);
            cout << qry(x) << "\n";
            upd(x, tmp);
        }
    }

    return 0;
}
```
:::
