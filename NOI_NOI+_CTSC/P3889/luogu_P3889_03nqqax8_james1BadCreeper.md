可以将 $[1,l)\cup (r,n]$ 拆开，因此一次询问就变成了在 $[1,l),[l,r]$ 中各选一个数。

高效维护这个问题十分困难，发现值域很小，直接处理出所有数的因数再做考虑。离线，按照右端点升序排序。如果 $pre_{a_i}$ 存在，那么询问的 $l$ 在 $(pre_{a_i},i]$ 的范围内出现时是可以更新到 $a_i$ 的，一个区间修改单点查询的线段树就可以完成。时间复杂度为 $O(n\sqrt{n}\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5; 

int n, m; 
int a[100005], pre[100005], nxt[100005]; 
vector<int> b[100005]; 
struct Query {
    int l, r, id; 
} Q[100005]; 
int ans[100005]; 
int T[400005], tag[400005]; 
inline void maketag(int o, int k) { 
    T[o] = max(T[o], k); tag[o] = max(tag[o], k); 
}
inline void pushdown(int o) {
    if (!tag[o]) return; 
    maketag(o << 1, tag[o]); maketag(o << 1 | 1, tag[o]); 
    tag[o] = 0; 
}
void update(int o, int l, int r, int x, int y, int k) {
    if (x <= l && r <= y) return maketag(o, k); 
    pushdown(o); int mid = l + r >> 1; 
    if (x <= mid) update(o << 1, l, mid, x, y, k); 
    if (mid < y) update(o << 1 | 1, mid + 1, r, x, y, k); 
    T[o] = max(T[o << 1], T[o << 1 | 1]); 
}
int query(int o, int l, int r, int x) {
    if (l == r) return T[o]; 
    pushdown(o); int mid = l + r >> 1; 
    if (x <= mid) return query(o << 1, l, mid, x); 
    return query(o << 1 | 1, mid + 1, r, x); 
}

int main(void) {
    for (int i = 1; i <= N; ++i) for (int j = i; j <= N; j += i) b[j].emplace_back(i); 
    scanf("%d", &n); 
    for (int i = 1; i <= n; ++i) scanf("%d", a + i); 
    scanf("%d", &m); 
    for (int i = 1; i <= m; ++i) scanf("%d%d", &Q[i].l, &Q[i].r), Q[i].id = i; 

    sort(Q + 1, Q + m + 1, [&](auto a, auto b) { return a.r < b.r; }); 
    for (int i = 1, j = 1; i <= n; ++i) {
        for (int x : b[a[i]]) {
            if (pre[x]) update(1, 1, N, pre[x] + 1, i, x); // l 在这部分时可以有答案
            pre[x] = i; 
        }
        while (j <= m && Q[j].r == i) {
            ans[Q[j].id] = max(ans[Q[j].id], query(1, 1, N, Q[j].l)); 
            ++j; 
        }
    }

    memset(T, 0, sizeof T); memset(tag, 0, sizeof tag); 
    sort(Q + 1, Q + m + 1, [&](auto a, auto b) { return a.l > b.l; }); 
    for (int i = n, j = 1; i >= 1; --i) {
        for (int x : b[a[i]]) {
            if (nxt[x]) update(1, 1, N, i, nxt[x] - 1, x); 
            nxt[x] = i; 
        }
        while (j <= m && Q[j].l == i) {
            ans[Q[j].id] = max(ans[Q[j].id], query(1, 1, N, Q[j].r)); 
            ++j; 
        }
    }

    for (int i = 1; i <= m; ++i) printf("%d\n", ans[i]); 
    return 0;
}
```
