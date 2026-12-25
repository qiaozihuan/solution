## 题意

给定 $n$ 个字符串 $S_1,\dots,S_n$，和一张 $n$ 个点的**有边权完全图**，连接点 $i$ 和点 $j$ 的边的边权为 $\text{LCS}(S_i,S_j)$。其中 $\text{LCS}$ 表示**最长公共子串**。求这张图的**最大生成树边权和**。

$1\leqslant n\leqslant \sum|S|\leqslant 2\times 10^6$

&nbsp;

## 思路

多个串的 $\text{LCS}$ 问题，考虑 $\text{SAM}$。建一个**广义 $\text{SAM}$**，在上面做**最大生成树**。

对于广义 $\text{SAM}$ 上的一个节点，我们可以维护经过此点的字符串集合。节点 $p$ 对应的字符串长度区间为 $[l_{fp}+1,l_p]$，由于要求最大生成树，可以认为该节点的长度即为 $l_p$。如果节点 $p$ 对应的字符串集合中有多个元素，那么可以认为这些字符串之间存在边权为 $l_p$ 的边。

类似于 $\text{Kruskal}$ 的本原理，直接**贪心**，按照 $l_p$ 从大到小遍历每个节点，如果一个节点维护的字符串集合在图上对应的点不联通，直接连边即可，联通性用**并查集**维护。

当然，维护字符串集合也有一定的小细节，因为在广义 $\text{SAM}$ 中，孩子节点的信息可以更新父亲节点，所以集合需要向上合并，直接维护是 $O(n^2)$ 的。但考虑到 $l_p>l_{fp}$，也就是说孩子节点一定比父亲节点先遍历到，那么此时孩子维护的字符串集合在图上已经联通，只需要向上合并任意一个字符串即可。

时间复杂度 $O(n\alpha(n))$，空间复杂度 $O(n|\sum|)$。

&nbsp;

## 代码

```cpp
#include <vector>
#include <stdio.h>
using namespace std;
typedef const int ci; ci _(4000004); vector<int> v[_];
int a, b(1), c[_][26], e[_], f[_], g[_], h[_], l[_]; char s[_ >> 1];
void insert(ci d) // 在线建广义 SAM
{
    int p(a);
    if (int q(c[p][d]); q) {
        if (l[p] + 1 == l[q]) a = q;
        else {
            l[a = ++b] = l[p] + 1; f[b] = f[q]; f[q] = b;
            for (int i(0); i < 26; ++i) c[b][i] = c[q][i];
            for (; c[p][d] == q; p = f[p]) c[p][d] = b;
    }   } else {
        l[a = ++b] = l[p] + 1;
        for (; p && !c[p][d]; p = f[p]) c[p][d] = a;
        if (!p) f[a] = 1;
        else if (l[p] + 1 == l[q = c[p][d]]) f[a] = q;
        else {
            l[++b] = l[p] + 1; f[b] = f[q]; f[a] = f[q] = b;
            for (int i(0); i < 26; ++i) c[b][i] = c[q][i];
            for (; c[p][d] == q; p = f[p]) c[p][d] = b;
}   }   }
int find(const int p) { return p ^ e[p] ? e[p] = find(e[p]) : p; } // 并查集
int main()
{
    int n; scanf("%d", &n);
    for (int i(1); i <= n; e[i] = i, ++i)
    {
        scanf("%s", s + 1); int m(a = 1); while (s[m]) ++m; --m;
        for (int j(1); j <= m; s[j++] = 0) insert(s[j] - 'a'), v[a].emplace_back(i);
    }
    for (int i(1); i <= b; ++i) ++g[l[i]];
    for (int i(1); i <= b; ++i) g[i] += g[i - 1];
    for (int i(b); i; --i) h[g[l[i]]--] = i; // 按 l 排序
    long long w(0);
    for (int i(b); i; --i) if (ci j(h[i]); !v[j].empty())
    {
        for (int k : v[j]) if (find(k) != find(v[j].back())) w += l[j], e[find(k)] = find(v[j].back()); // 连边
        v[f[j]].emplace_back(v[j].back()); // 更新父节点信息
    }
    return !printf("%lld\n", w);
}
```
