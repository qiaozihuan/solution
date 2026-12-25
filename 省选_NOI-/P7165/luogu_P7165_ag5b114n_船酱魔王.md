## 题意回顾

$ n $ 个点的树，断掉两条边，使得分出的三个极大连通块大小极差最小化，输出这个最小的极差。

$ 3 \le n \le 2 \times 10^5 $。

## 分析

枚举断掉的第二条边是哪条，不妨设第一条边在第二条边 DFS 顺序之前。

因为第一条边不在第二条边下方，所以第一条边的断开会导致不在第二条边下方的连通块被分解成两部分，为了最小化极差需要最小化这两部分的差。

记第二条边下方子树大小为 $ s $，考虑如果第一条边在第二条边上方，那么第一条边下方的子树大小需要尽可能接近 $ \frac{n-s}{2}+s $，这是因为第一条边下方的子树大小包含第二条边下方的子树；如果第二条边不在第一条边上方，那么子树大小应该最接近 $ \frac{n-s}{2} $，故只需要找到这两类所有边下方的子树大小再用 `set` 等支持快速增删和查询前继后继的数据结构即可。

如何维护一条边上方边集和 DFS 顺序更靠前的边集？在 DFS 过程中，一条边如果被经过的话只能在后面遍历的边的非上方，在被经过之前在后面遍历的边的上方，故可以使用 `multiset` 的增加删除元素功能维护两个集合。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <set>
#define iter set<int>::iterator
using namespace std;
const int N = 2e5 + 5;
int n;
vector<int> g[N];
int siz[N];
void jsx(int u, int fath) {
    for(int i = 0; i < g[u].size(); i++) {
        int v = g[u][i];
        if(v == fath) continue;
        jsx(v, u);
        siz[u] += siz[v];
    }
    siz[u]++;
}
multiset<int> kyu, khj;
int ans = N;
void renew(int x, int y, int z) {
    ans = min(ans, max(max(x, y), z) - min(min(x, y), z));
}
void solve(int u, int fath) {
    khj.insert(siz[u]);
    iter it = khj.upper_bound((n - siz[u]) / 2 + siz[u]);
    if(it != khj.end()) renew(siz[u], (*it) - siz[u], n - (*it));
    if(it != khj.begin()) --it, renew(siz[u], (*it) - siz[u], n - (*it));
    it = kyu.upper_bound((n - siz[u]) / 2);
    if(it != kyu.end()) renew(siz[u], *it, n - siz[u] - (*it));
    if(it != kyu.begin()) --it, renew(siz[u], *it, n - siz[u] - (*it));
    for(int i = 0; i < g[u].size(); i++) {
        int v = g[u][i];
        if(v == fath) continue;
        solve(v, u);
    }
    khj.erase(khj.find(siz[u]));
    kyu.insert(siz[u]);
}
int main() {
    scanf("%d", &n);
    int x, y;
    for(int i = 1; i < n; i++) scanf("%d%d", &x, &y), g[x].push_back(y), g[y].push_back(x);
    jsx(1, 0);
    solve(1, 0);
    printf("%d\n", ans);
    return 0;
}
```
