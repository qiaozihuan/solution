较为简单的题目。

### 思路

不难发现，篮子中的状态只会有 $5$ 种状态，分别为：没有鱼，一条阴鱼，一条阳鱼， 两条阴鱼，两条阳鱼。

可以对这 $5$ 种状态分别在线段树上维护，基因突变直接修改，而查询则需要和 [SP6779 GSS7](https://www.luogu.com.cn/problem/SP6779) 运用一样的方法来进行查询，但是由于这道题的特殊性，所以线段树不仅需要维护从左到右，还需要从右到左维护。

### 线段树的维护

基本上，此题的较难的地方就在这里了，可以定义四个数组 $dl,tol,dr,tor$，分别为在进入前篮子的每种状态下，从左到右的吃下鱼的数量，以及篮子之后的状态，从右到左的吃下的鱼的数量，以及篮子之后的状态。

不难发现，从**左到右和从右到左的状态更新是一样的**，所以这里只讲从左到右的更新。

令 $ls$ 为 $i$ 的左儿子，$rs$ 为 $i$ 的右儿子。

所以 $dl_{i,j} = dl_{tol_{ls, j}} + dl_{ls, j},tol_{i, j} = tol_{tol_{ls, j}}$。

然后对于修改和建树时的数组构建，直接分类讨论即可，不再赘述。

### 查询操作

由于这个维护的东西**不具备结合律**，所以**必须**要使用一些特殊的手段来进行查询，也是这道题的难点之一。考虑使用两个变量来记录从 $x$ 跳和从 $y$ 跳的结果，再最后合并即可。但要注意，从 $x$ 跳合并时要将线段树查询的**从左到右的状态和从右到左的状态交换一下**，再**合并到变量的后面**，而从 $y$ 跳时查询的结果要**合并到变量前面**。值得注意的是，**必须要分开记录不能混着记录**，否则就会出错。

code：

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, res, rk[100007];
struct TV{
    vector<int> e;
    int size, top, h, d, id, fa, son;
}v[100007];
struct V{
    int l, r, dl[5], tol[5], dr[5], tor[5];
    V operator + (const V a) const {
        V b;
        b.l = l, b.r = a.r;
        for(int i = 0; i < 5; i++) b.dl[i] = a.dl[tol[i]] + dl[i], b.tol[i] = a.tol[tol[i]], b.dr[i] = dr[a.tor[i]] + a.dr[i], b.tor[i] = tor[a.tor[i]];
        return b;
    }
};
V rev(V a) {
    swap(a.dl, a.dr),swap(a.tol, a.tor);
    return a;
}
namespace xds{
    V tr[4 * 100007 + 7];
    void build(int i, int l, int r) {
        tr[i].l = l, tr[i].r = r;
        if(l == r) {
            if(v[rk[l]].d == 1) tr[i].dl[0] = 0, tr[i].dl[1] = 0, tr[i].dl[2] = 1, tr[i].dl[3] = 0, tr[i].dl[4] = 1, tr[i].tol[0] = 1, tr[i].tol[1] = 3, tr[i].tol[2] = 0, tr[i].tol[3] = 3, tr[i].tol[4] = 2, tr[i].dr[0] = 0, tr[i].dr[1] = 0, tr[i].dr[2] = 1, tr[i].dr[3] = 0, tr[i].dr[4] = 1, tr[i].tor[0] = 1, tr[i].tor[1] = 3, tr[i].tor[2] = 0, tr[i].tor[3] = 3, tr[i].tor[4] = 2;
            else tr[i].dl[0] = 0, tr[i].dl[1] = 1, tr[i].dl[2] = 0, tr[i].dl[3] = 1, tr[i].dl[4] = 0, tr[i].tol[0] = 2, tr[i].tol[1] = 0, tr[i].tol[2] = 4, tr[i].tol[3] = 1, tr[i].tol[4] = 4, tr[i].dr[0] = 0, tr[i].dr[1] = 1, tr[i].dr[2] = 0, tr[i].dr[3] = 1, tr[i].dr[4] = 0, tr[i].tor[0] = 2, tr[i].tor[1] = 0, tr[i].tor[2] = 4, tr[i].tor[3] = 1, tr[i].tor[4] = 4;
            return;
        }
        int mid = tr[i].l + tr[i].r >> 1;
        build(i << 1, l, mid), build((i << 1) | 1, mid + 1, r), tr[i] = tr[i << 1] + tr[(i << 1) | 1];
    }
    void xorr(int i, int x) {
        if(tr[i].l == tr[i].r) {
            if(v[rk[x]].d == 0) tr[i].dl[0] = 0, tr[i].dl[1] = 0, tr[i].dl[2] = 1, tr[i].dl[3] = 0, tr[i].dl[4] = 1, tr[i].tol[0] = 1, tr[i].tol[1] = 3, tr[i].tol[2] = 0, tr[i].tol[3] = 3, tr[i].tol[4] = 2, tr[i].dr[0] = 0, tr[i].dr[1] = 0, tr[i].dr[2] = 1, tr[i].dr[3] = 0, tr[i].dr[4] = 1, tr[i].tor[0] = 1, tr[i].tor[1] = 3, tr[i].tor[2] = 0, tr[i].tor[3] = 3, tr[i].tor[4] = 2;
            else tr[i].dl[0] = 0, tr[i].dl[1] = 1, tr[i].dl[2] = 0, tr[i].dl[3] = 1, tr[i].dl[4] = 0, tr[i].tol[0] = 2, tr[i].tol[1] = 0, tr[i].tol[2] = 4, tr[i].tol[3] = 1, tr[i].tol[4] = 4, tr[i].dr[0] = 0, tr[i].dr[1] = 1, tr[i].dr[2] = 0, tr[i].dr[3] = 1, tr[i].dr[4] = 0, tr[i].tor[0] = 2, tr[i].tor[1] = 0, tr[i].tor[2] = 4, tr[i].tor[3] = 1, tr[i].tor[4] = 4;
            v[rk[x]].d ^= 1;
            return;
        }
        int mid = tr[i].l + tr[i].r >> 1;
        if(x <= mid) xorr(i << 1, x);
        else xorr((i << 1) | 1, x);
        tr[i] = tr[i << 1] + tr[(i << 1) | 1];
    }
    V ask(int i, int l, int r) {
        if(l <= tr[i].l && tr[i].r <= r) return tr[i];
        int mid = tr[i].l + tr[i].r >> 1;
        if(l <= mid && mid < r) return ask(i << 1, l, r) + ask((i << 1) | 1, l, r);
        if(l <= mid) return ask(i << 1, l, r);
        return ask((i << 1) | 1, l, r);
    }
}
void dfs(int u, int fa, int h) {
    v[u].h = h, v[u].fa = fa, v[u].size = 1;
    int cnt = -1;
    for(auto to: v[u].e) {
        if(to == fa) continue;
        dfs(to, u, h + 1), v[u].size += v[to].size;
        if(cnt < v[to].size) v[u].son = to, cnt = v[to].size; 
    }
}
void dfs2(int u, int top) {
    v[u].top = top, v[u].id = ++res, rk[res] = u;
    if(!v[u].son) return;
    dfs2(v[u].son, top);
    for(auto to: v[u].e) {
        if(to == v[u].fa || to == v[u].son) continue;
        dfs2(to, to);
    }
}
V ask(int x, int y) {
    V l, r;
    l.l = l.r = l.dl[0] = l.dl[1] = l.dl[2] = l.dl[3] = l.dl[4] = 0, l.tol[0] = 0, l.tol[1] = 1, l.tol[2] = 2, l.tol[3] = 3, l.tol[4] = 4, l.dr[0] = l.dr[1] = l.dr[2] = l.dr[3] = l.dr[4] = 0, l.tor[0] = 0, l.tor[1] = 1, l.tor[2] = 2, l.tor[3] = 3, l.tor[4] = 4, r = l;
    while(v[x].top != v[y].top) {
        if(v[v[x].top].h > v[v[y].top].h) {
            l = l + rev(xds::ask(1, v[v[x].top].id, v[x].id));
            x = v[v[x].top].fa;
        } else {
            r = xds::ask(1, v[v[y].top].id, v[y].id) + r;
            y = v[v[y].top].fa;
        }
    }
    if(v[x].id >= v[y].id) l = l + rev(xds::ask(1, v[y].id, v[x].id));
    else r = xds::ask(1, v[x].id, v[y].id) + r;
    return l + r;
}
int main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= n; i++) cin >> v[i].d;
    for(int i = 1, x, y; i < n; v[x].e.push_back(y), v[y].e.push_back(x), i++) cin >> x >> y;
    dfs(1, 0, 1), dfs2(1, 1), xds::build(1, 1, n);
    while(m--) {
        int op, x, y;
        cin >> op;
        if(op == 1) {
            cin >> x;
            xds::xorr(1, v[x].id);
        } else {
            cin >> x >> y;
            cout << ask(x, y).dl[0] << "\n";
        }
    }
    return 0;
}
```

代码不长，不到 $106$ 行。
