通过惊人的注意力注意到瓶颈在 $2$ 个 `while`，而不是 `swap`。
::::info[为什么呢？]{open}
设 $T(n)$ 表示长度为 $n$ 的序列最多需要交换多少次。

排序时只能让中间值 $a_x$ 两边的数交换，所以
$$
T(n) = T(x) + T(n-x)+\min(x,n-x)
$$
显然 $\min(x,n-x)\ge \frac{n}2$，类似启发式合并，长度更小需要其长度的代价，让答案至少翻倍，所以交换次数是 $O(n\log n)$ 的。
::::

然后用线段数二分找到要 swap 的 $2$ 个点，直接模拟即可。

::::info[假如你不会线段数二分]
拿找左边界举例：优先递归左儿子，若左儿子无合法答案，则往右儿子递归。

复杂度证明：显然若左儿子不合法，需要递归右儿子，时间是 $O(1)+O(\log n)$，若合法则不会递归到右端点，复杂度 $O(\log n)$。
::::

```cpp
#include<bits/stdc++.h>
#define int long long
#define P9673 114514

using namespace std;

const int N = 5e5 + 10;
int n, m, a[N], ans;
struct Segment_tree {
    int mx[N << 2];
    #define ls (p << 1)
    #define rs (ls | 1)
    void build(int p, int l, int r, int x) {
        mx[p] = a[l] * x;
        if(l == r) return;
        int mid = l + r >> 1;
        build(ls, l, mid, x);
        build(rs, mid + 1, r, x);
        mx[p] = max(mx[ls], mx[rs]);
    }
    void update(int p, int l, int r, int mb, int k) {
        if(l == r) {
            mx[p] = k;
            return;
        } int mid = l + r >> 1;
        if(mb <= mid) update(ls, l, mid, mb, k);
        else update(rs, mid + 1, r, mb, k);
        mx[p] = max(mx[ls], mx[rs]);
    }
    int query_l(int p, int l, int r, int ml, int mr, int k) {
        if(r < ml || mr < l || mx[p] < k) return -1;
        if(l == r) return l;
        int mid = l + r >> 1;
        int res = query_l(ls, l, mid, ml, mr, k);
        if(~res) return res;
        return query_l(rs, mid + 1, r, ml, mr, k);
    }
    int query_r(int p, int l, int r, int ml, int mr, int k) {
        if(r < ml || mr < l || mx[p] < k) return -1;
        if(l == r) return l;
        int mid = l + r >> 1;
        int res = query_r(rs, mid + 1, r, ml, mr, k);
        if(~res) return res;
        return query_r(ls, l, mid, ml, mr, k);
    }
} tr_mx, tr_mi;

int cnt;

int partition(int l, int r) {
    int x = a[l + r >> 1];
    int i = l - 1, j = r + 1;
    while("(⊙▽⊙)") {
        i = tr_mx.query_l(1, 1, n, i + 1, r, x);
        j = tr_mi.query_r(1, 1, n, l, j - 1,-x);
        cnt++;
        if(i >= j) return j;
        swap(a[i], a[j]); ans++;
        tr_mx.update(1, 1, n, i, a[i]);
        tr_mx.update(1, 1, n, j, a[j]);
        tr_mi.update(1, 1, n, i,-a[i]);
        tr_mi.update(1, 1, n, j,-a[j]);
    }
}

void SORT(int l, int r) {
    if(l >= 0 && r >= 0 && l < r) {
        int p = partition(l, r);
        SORT(l, p), SORT(p + 1, r);
    }
}

void solve() {
    cin >> n; ans = 0;
    for(int i = 1; i <= n; i++) cin >> a[i];
    tr_mx.build(1, 1, n, 1); 
    tr_mi.build(1, 1, n,-1);
    SORT(1, n);
    cout << ans << '\n';
}

signed main(void) {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T = P9673; cin >> T; 
    while(T--) solve();
}
```
