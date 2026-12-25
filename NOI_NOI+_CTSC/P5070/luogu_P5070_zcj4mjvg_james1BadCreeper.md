$k$ 比较小，因此我们先考虑只有一个 $k$ 的时候怎么做。

对值域的统计容易想到离线，考虑扫描线维护右端点，数据结构维护左端点。由于 $k$ 实在很小，我们甚至可以对一个元素扫它前后 $k$ 个数来统计。

维护每一个数的最后一次出现。当扫到了一个 $a_r=x$，考虑 $x$ 的出现会对极长值域连续段的长度产生什么影响。考虑找出 $[x-9,x+9]$ 最后出现的位置，按照位置从大到小排序。如果询问的 $l$ 位于 $x-1$ 之前，那么 $x-1$ 就可以被计入极长值域连续段中。注意所有计算的 $l$ 应该在 $x$ 上一次出现的位置之后，因为这样才能保证 $x$ 是新加入的。

在 $[\dots,x-1]$ 的序列计入极长值域连续段时，由于 $x$ 的加入，这一个极长值域连续段要被撤销。整体的过程是一个区间修改单点查询的过程，树状数组可以很方便地维护。

由于我们要统计的最长是 $[x-10,x-1]$ 这一段的极长，因此整体要扫到 $[x-11,x+11]$ 才能统计全部的影响。时间复杂度 $O(k(n+m)\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

inline int read(void) {
    int x = 0, c = getchar_unlocked();
    while (!isdigit(c)) c = getchar_unlocked();
    while (isdigit(c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar_unlocked();
    return x;
}

int n, m; 
int a[1000005], lst[1000015], vis[1000015]; 
vector<pair<int, int>> Q[1000005]; 
int ans[1000005][10]; 

struct Fenwick {
    int C[1000005]; 
    void add(int x, int k) { for (; x; x -= x & -x) C[x] += k; }
    int sum(int x) { int r = 0; for (; x <= n; x += x & -x) r += C[x]; return r; }
} T[11]; 

int main(void) {
    n = read(), m = read(); 
    for (int i = 1; i <= n; ++i) a[i] = read(); 
    for (int i = 1; i <= m; ++i) { int l = read(), r = read(); Q[r].emplace_back(l, i); }
    for (int r = 1; r <= n; ++r) {
        // printf("r = %d:\n", r); 
        vector<pair<int, int>> v; v.emplace_back(lst[a[r]], -1); v.emplace_back(r, a[r]); vis[a[r]] = 1; 
        for (int i = max(1, a[r] - 11); i <= a[r] + 11; ++i) if (lst[i] > lst[a[r]]) v.emplace_back(lst[i], i); 
        lst[a[r]] = r; sort(v.begin(), v.end(), greater<pair<int, int>>()); 
        for (int i = 0, L = 0, R = 0; i < v.size() - 1; ++i) {
            // printf("pos = %d, val = %d\n", v[i].first, v[i].second); 
            if (v[i].second != -1) vis[v[i].second] = 1; 
            while (vis[a[r] - L - 1]) ++L; while (vis[a[r] + R + 1]) ++R; int U = L + R + 1; 
            // printf("L = %d, R = %d, U = %d\n", L, R, U); 
            if (1 <= L && L <= 10) T[L].add(v[i].first, -1), T[L].add(v[i + 1].first, 1); 
            if (1 <= R && R <= 10) T[R].add(v[i].first, -1), T[R].add(v[i + 1].first, 1); 
            if (1 <= U && U <= 10) T[U].add(v[i].first, 1), T[U].add(v[i + 1].first, -1); 
        }
        for (int i = max(1, a[r] - 11); i <= a[r] + 11; ++i) vis[i] = 0; 
        for (auto [l, id] : Q[r]) for (int i = 1; i <= 10; ++i) ans[id][i] = T[i].sum(l) % 10; 
    }
    for (int i = 1; i <= m; ++i, putchar('\n')) for (int j = 1; j <= 10; ++j) putchar(ans[i][j] ^ 48); 
    return 0;
}
```
