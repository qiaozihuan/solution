> $n$ 条灯带，$m$ 个限制：$(a,b,t)$ 表示 $(a,b),(a+1,b+1),\cdots,(a+t-1,b+t-1)$ 灯带的颜色相同。求最多的颜色数。

朴素的并查集复杂度是 $\mathcal O(nm\cdot\alpha(n))$ 的，考虑优化。

注意到每次操作都是对连续区间的，因此考虑类似线段树优化建图的方法来优化并查集的合并。

具体的，尝试用倍增维护并查集。设 $fa_{i,j}$ 表示 $[j,j+2^i)$ 中被合并到别的区间上的左端点。例如 $[i,\cdots,i+2^k)$ 与 $[j,\cdots,j+2^k)$ 颜色分别对应，则 $fa_{k,i}=j$。对于非二的整次幂区间，从大到小分解即可。

继续考虑 $fa_{i,j}\to fa_{i-1,j}$ 的转移，实际上就是分别对 $fa_{i-1,fa_{i,j}}$ 位置与 $fa_{i-1,j}$ 与后半区间的合并，分别合并即可。

复杂度为 $\mathcal O(n\log n\cdot\alpha (n))$。

代码十分好写。

另一种解法是注意到至多有 $\mathcal O(n)$ 次合并，然后线段树维护哈希二分加上启发式合并做到的是 2log。

```cpp
#include <vector>
#include <numeric>
#include <iostream>

using namespace std;

const int LG = 20;

struct DSU {
    vector <int> fa, rnk;
    DSU (int x) { fa.resize (x + 5), rnk.assign (x + 5, 1); iota (fa.begin (), fa.end (), 0); }
    int find (int x) { return fa[x] == x ? x : fa[x] = find (fa[x]); }
    bool merge (int x, int y) { x = find (x), y = find (y); if (x == y) return false; if (rnk[x] < rnk[y]) swap (x, y); if (rnk[x] == rnk[y]) rnk[x] ++; fa[y] = x; return true; }
};

int n, q;

int main (void) {

    scanf ("%d%d", &n, &q);
    vector <DSU> dsu (LG + 5, DSU (n));
    while (q --) {
        int a, b, l; scanf ("%d%d%d", &a, &b, &l);
        for (int i = 20; ~i; i --) if (l >> i & 1) dsu[i].merge (a, b), a += 1 << i, b += 1 << i;
    }   

    for (int i = 19; ~i; i --)
        for (int j = 1; j + (1 << i) - 1 <= n; j ++)
            dsu[i].merge (dsu[i + 1].find (j), dsu[i].find (j)),
            dsu[i].merge (dsu[i + 1].find (j) + (1 << i), dsu[i].find (j + (1 << i)));
    
    int ans = 0;
    for (int i = 1; i <= n; i ++) ans += dsu[0].find (i) == i;
    printf ("%d\n", ans);

    return 0;
}
```
