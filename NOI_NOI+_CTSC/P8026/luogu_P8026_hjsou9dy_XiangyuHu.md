考虑使用 $d$ 个并查集维护点之间的联通关系

那么两个点在所有图都联通的充要条件即为在所有并查集中的根节点都相等

把每一个点的根节点数组哈希下来加进 `map` 里面动态维护答案即可

具体实现可以使用启发式合并维护点的根节点变化，详见代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int bs = 5003;
int fa[210][5050];
vector<int> p[210][5050];
ull hs[5050];
ull pw[210];
unordered_map<ull, int> cnt;
int ans = 0;
int getfa(int k, int x) {
    if (fa[k][x] == x) return x;
    return fa[k][x] = getfa(k, fa[k][x]);
}
void merge(int k, int x, int y) {
    x = getfa(k, x), y = getfa(k, y);
    if (x == y) return;
    if (p[k][x].size() < p[k][y].size()) swap(x, y); // 启发式合并
    // printf("%d %d %d\n", k, x, y);
    for (int h : p[k][y]) {
        p[k][x].push_back(h); 
        fa[k][h] = x;
        ans -= (--cnt[hs[h]]) * 2; // 删掉之前的点对
        hs[h] += (x - y) * pw[k - 1];
        ans += (cnt[hs[h]]++) * 2; // 加进新的点对
    }
}
int n, m, d;
int main() {
    scanf("%d%d%d", &d, &n, &m);
    ull sm = 0;
    pw[0] = 1;
    ans = n;
    for (int i = d; i >= 1; i--) {
        sm = sm * bs + 1;
        pw[d - i + 1] = pw[d - i] * bs;
    }
    for (int i = 1; i <= n; i++) {
        hs[i] = sm * i;
        cnt[hs[i]]++;
        for (int k = 1; k <= d; k++) {
            fa[k][i] = i;
            p[k][i].push_back(i);
        }
    }
    for (int i = 1; i <= m; i++) {
        int a, b, k;
        scanf("%d%d%d", &a, &b, &k);
        merge(k, a, b);
        // for (auto x : cnt) if (x.second) printf("%llu %d\n", x.first, x.second);
        printf("%d\n", ans);
    }
}
```
