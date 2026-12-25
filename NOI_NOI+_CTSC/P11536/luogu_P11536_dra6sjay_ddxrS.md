考虑如何判断一个区间 $[s_j,e_j]$ 是否能够被并出来。

考虑对于每个位置 $x$ 维护一个值 $f_x$，表示满足 $l_i\le x\le r_i\le e_j$ 的区间 $[l_i,r_i]$ 中最大的 $l_i$。

那么显然，若 $s_j\le\min_{k=s_j}^{e_j}f_k$（实际上是等于），那么区间 $[s_j,e_j]$ 就可以被并出来。

于是考虑离线下来扫描线，枚举询问区间的右端点 $R$，每次加入 $r_i=R$ 的区间，将区间 $[l_i,r_i]$ 中的 $f$ 与 $l_i$ 取 max。每次询问只需要求区间 $[s_j,e_j]$ 中 $f$ 的最小值即可。

时间复杂度 $O(n+(m+q)\log n)$。

```cpp
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
const int N = 5e5 + 5;
int n, m, q, ans[N];
int tr[N << 2], tag[N << 2];
void pushdown(int p) {
    tr[p << 1] = max(tr[p << 1], tag[p]), tr[p << 1 | 1] = max(tr[p << 1 | 1], tag[p]);
    tag[p << 1] = max(tag[p << 1], tag[p]), tag[p << 1 | 1] = max(tag[p << 1 | 1], tag[p]);
    tag[p] = 0;
}
void change(int p, int l, int r, int ql, int qr, int x) {
    int mid = l + r >> 1;
    if(ql <= l && r <= qr) return tr[p] = max(tr[p], x), tag[p] = max(tag[p], x), void();
    pushdown(p);
    if(ql <= mid) change(p << 1, l, mid, ql, qr, x);
    if(mid < qr) change(p << 1 | 1, mid + 1, r, ql, qr, x);
    tr[p] = min(tr[p << 1], tr[p << 1 | 1]);
}
int query(int p, int l, int r, int ql, int qr) {
    int mid = l + r >> 1;
    if(ql <= l && r <= qr) return tr[p];
    pushdown(p);
    if(qr <= mid) return query(p << 1, l, mid, ql, qr);
    else if(mid < ql) return query(p << 1 | 1, mid + 1, r, ql, qr);
    else return min(query(p << 1, l, mid, ql, qr), query(p << 1 | 1, mid + 1, r, ql, qr));
}
vector<int> vec[N];
vector<pair<int, int> > que[N];
int main() {
#ifdef ddxrS
    freopen("sample.in", "r", stdin);
    freopen("sample.out", "w", stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin>>n>>m>>q;
    for(int i = 1, l, r; i <= m; i++) cin>>l>>r, vec[r].push_back(l);
    for(int i = 1, l, r; i <= q; i++) cin>>l>>r, que[r].push_back({l, i});
    for(int i = 1; i <= n; i++) {
        for(auto p : vec[i]) change(1, 1, n, p, i, p);
        for(auto p : que[i]) ans[p.second] = (query(1, 1, n, p.first, i) >= p.first);
    }
    for(int i = 1; i <= q; i++) cout<<(ans[i] ? "YES" : "NO")<<'\n';
    return 0;
}
```
