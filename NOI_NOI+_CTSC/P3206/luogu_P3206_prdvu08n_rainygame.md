真的很妙的 CDQ 分治，真的是 CDQ 分治入门必刷题！

传统的 CDQ 分治大致的思路是把操作和询问看作一个点对，这样共有 $O(n^2)$ 个点对，然后再用分治去高效地处理点对关系。但是本题并没有这种类似的关系，即**无法单独考虑“一条边的修改对整张图的 MST 的关系”**，这样就比较难做了。

考虑 CDQ 分治的本质是什么，可以发现 CDQ 分治的递归树很像一颗线段树。传统的 CDQ 分治考虑的是线段树左右儿子之间的关系，但这道题可以试着考虑父子之间的关系。设儿子区间的长度为 $k$，**如果在父亲结点的时候将儿子结点处理的信息复杂度变成 $O(k)$ 或 $O(k\log k)$ 的**，就圆满解决问题了。

以下称“静态边”为在分治区间内没有修改的边，这些边权在分治是已经是常量，“动态边”则是在分治区间内修改了的边。那么对于动态边，显然是不好处理的，所以可以考虑简化静态边。观察到以下两种边在儿子都是可以不处理的：

- 对于已经被确定不优的边，即不在静态边集构成的子图的最小生成森林中的边，这些边是一定不可能被选入最小生成树中的，可以提前删掉。
- 对于已经确定会加入的边，如果将动态边边权全部赋为 $-\infin$ 后求一遍最小生成树，发现它们仍在树中，就说明它们是一定在最小生成树中的，可以提前加入，将确定为同一连通块的点缩为一个点。

因为有 $O(k)$ 条动态边，所以此时点数也是 $O(k)$ 的（动态边是用来连通这些点的），和动态边“竞争”的静态边显然也是 $O(k)$ 的，这时跑一遍 kruskal 的复杂度是 $O(k \log n)$ 的，总的复杂度就是 $O(n\log^2 n)$。

这道题的思路建议好好理顺再写代码（可以画一下程序流程图），代码难度也比较高。下面是一些实现的问题：

- 要开两个并查集，一个是维护目前缩点情况的，一个是用于 kruskal 的，两个要注意分开，不要写混了。
- 注意边权以及加入的边回退的问题。
- 记得处理开始时的静态边。
- 分治的思路大概是：先将右儿子的边当作静态边加入，然后处理左儿子，回溯好之后将左儿子的边加入，**并修改相关边权信息**，处理右儿子。
- 分治完毕之后记得回溯，这需要使用可撤销并查集。
- 对于最后 $l=r$ 的区间，**先判断已加入的边是否连通**，如果不连通再将自己修改的边权和可能的一条静态边去 $\min$ 加入答案。

代码（有点乱，可以格式化之后看）：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 20005
#define MAXM 50005

int n, m, q, tp, res; int ans[MAXM], fa[MAXN], siz[MAXN], fa2[MAXN], st[MAXN];
struct Edge{int u, v, w;}egs[MAXM], egs2[MAXM]; struct Que{int x, d;}que[MAXM]; set<int> ps, es;

int find(int x){return fa[x] == x ? x : find(fa[x]);}
void merge(int x, int y){
    int fx(find(x)), fy(find(y)); if (fx == fy) return;
    if (siz[fx] > siz[fy]) swap(fx, fy); fa[fx] = fy; siz[fy] += siz[fx]; ps.erase(st[++tp]=fx);
}
void del(int x){for (; tp^x; --tp) siz[fa[st[tp]]]-=siz[st[tp]], fa[st[tp]]=st[tp], ps.insert(st[tp]);}
int find2(int x){return fa2[x] == x ? x : fa2[x] = find2(fa2[x]);}

set<int> kruskal(set<int> es){
    vector<int> vec; for (auto i: es) vec.push_back(i); set<int> res; for (auto i: ps) fa2[i] = i;
    sort(vec.begin(), vec.end(), [](int x, int y){return egs[x].w<egs[y].w;});
    for (auto i: vec){
        int fu(find(egs[i].u)), fv(find(egs[i].v)), w(egs[i].w);
        if (find2(fu) == find2(fv)) continue; fa2[find2(fu)] = find2(fv); res.insert(i);
    }
    return res;
}

void cdq(int l, int r){
    if (l == r){ans[l] = res; if (siz[find(1)] ^ n) ans[l] += min(que[l].d, es.size() ? egs[*es.begin()].w : INT_MAX); return;}
    int mid((l+r)>>1), las(tp), nw(res); set<int> etp(es), yyx, qyy;
    for (int i(l); i<=mid; ++i) yyx.insert(que[i].x); for (int i(mid+1); i<=r; ++i) qyy.insert(que[i].x);
    for (auto i: qyy) if (!yyx.count(i)) es.insert(i); es = kruskal(es);
    set<int> tmp(es); for (auto i: yyx) egs[i].w = INT_MIN, tmp.insert(i); tmp = kruskal(tmp);
    for (auto i: yyx) egs[i].w = egs2[i].w; for (auto i: tmp) if (es.count(i)) es.erase(i), merge(egs[i].u, egs[i].v), res += egs2[i].w;
    cdq(l, mid); del(las); es = etp; res = nw; for (int i(l); i<=mid; ++i) egs[que[i].x].w = egs2[que[i].x].w = que[i].d;
    for (auto i: yyx) if (!qyy.count(i)) es.insert(i); es = kruskal(es);
    tmp = es; for (auto i: qyy) egs[i].w = INT_MIN, tmp.insert(i); tmp = kruskal(tmp);
    for (auto i: qyy) egs[i].w = egs2[i].w; for (auto i: tmp) if (es.count(i)) es.erase(i), merge(egs[i].u, egs[i].v), res += egs2[i].w;
    cdq(mid+1, r); del(las); res = nw;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    cin >> n >> m >> q; for (int i(1); i<=n; ++i) ps.insert(i), fa[i] = i, siz[i] = 1;
    for (int i(1); i<=m; ++i) cin >> egs[i].u >> egs[i].v >> egs[i].w, es.insert(i); memcpy(egs2, egs, sizeof(egs));
    for (int i(1); i<=q; ++i) cin >> que[i].x >> que[i].d, es.erase(que[i].x);
    es = kruskal(es); for (int i(1); i<=q; ++i) egs[que[i].x].w = INT_MIN;
    set<int> tmp(es); for (int i(1); i<=q; ++i) tmp.insert(que[i].x); tmp = kruskal(tmp);
    for (auto i: tmp) if (es.count(i)) es.erase(i), merge(egs[i].u, egs[i].v), res += egs2[i].w;
    for (int i(1); i<=q; ++i) egs[que[i].x].w = egs2[que[i].x].w; cdq(1, q); for (int i(1); i<=q; ++i) cout << ans[i] << '\n';

    return 0;
}
```
