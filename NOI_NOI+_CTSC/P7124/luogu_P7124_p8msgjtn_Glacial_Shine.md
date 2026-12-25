做的第一道不用卡常的 Ynoi……

又是非常妙。（起码我没见过）

考虑什么时候需要三操作一个点，即除了该子树其余子树全部被选择上。

发现编号分散不好操作，于是先 dfn 序标号。

此时需要三操作变成了除了区间 $[dfn_x, dfn_x + sz_x - 1]$ 都被选择上了。

变成区间操作后可以考虑分治。

对于当前分治到的区间 $[l, r]$，考虑横跨分治点的区间。

不难发现横跨点的区间是包含的，于是我们可以在 $r - l + 1$ 次操作内将所有区间三操作一次。

此时总操作次数就是 $O(n \log n)$ 的，可以通过。

具体实现可以参考代码。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, Ecnt, last[100005], dcnt, dfn[100005], rdfn[100005];
struct Edge { int next, to; } E[200005];
void addedge(int u, int v) { Ecnt++, E[Ecnt].next = last[u], last[u] = Ecnt, E[Ecnt].to = v; }
struct Node {
    int l, r;
    Node(int _l = 0, int _r = 0) : l(_l), r(_r) {}
} ;
vector <Node> vtk;
void solve(vector <Node> p, int l, int r) {
    if (!p.size())
        return ;
    if (l == r) {
        printf("=%d", rdfn[l]);
        return ;
    }
    int mid = l + r >> 1;
    vector <Node> ls, rs;
    ls.clear(), rs.clear();
    int lp = l - 1, rp = r + 1;
    for (auto x : p) {
        if (x.r <= mid)
            ls.push_back(x);
        else if (mid < x.l)
            rs.push_back(x);
        else {
            while (lp < x.l - 1)
                lp++, printf("+%d", rdfn[lp]);
            while (rp > x.r + 1)
                rp--, printf("+%d", rdfn[rp]);
            printf("=%d", rdfn[x.l]);
        }
    }
    for (int i = 1; i <= (lp - l + 1) + (r - rp + 1); i++)
        printf("-");
    for (int i = mid + 1; i <= r; i++)
        printf("+%d", rdfn[i]);
    solve(ls, l, mid);
    for (int i = mid + 1; i <= r; i++)
        printf("-");
    for (int i = l; i <= mid; i++)
        printf("+%d", rdfn[i]);
    solve(rs, mid + 1, r);
    for (int i = l; i <= mid; i++)
        printf("-");
}
void dfs(int x) {
    dcnt++, dfn[x] = dcnt, rdfn[dcnt] = x;
    for (int xy = last[x]; xy; xy = E[xy].next)
        dfs(E[xy].to);
    vtk.push_back(Node(dfn[x], dcnt));
}
void clear() {
    dcnt = Ecnt = 0;
    vtk.clear();
    for (int i = 1; i <= n; i++)
        last[i] = 0;
}
int main() {
    while (scanf("%d", &n) != EOF) {
        for (int u, v = 2; v <= n; v++)
            scanf("%d", &u), addedge(u, v);
        dfs(1);
        reverse(vtk.begin(), vtk.end());//注意一定要 reverse，因为你按照 dfs 序求出的区间是后面包含前面而不是前面包含后面
        solve(vtk, 1, n);
        printf("!\n");
        clear();
    }
    return 0;
}
```
