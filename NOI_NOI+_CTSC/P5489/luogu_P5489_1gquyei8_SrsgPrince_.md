# Luogu P5489 EntropyIncreaser 与 动态图 Solution

题面传送门：[Luogu P5489 EntropyIncreaser 与 动态图](https://www.luogu.com.cn/problem/P5489)。

推荐在我的 [博客](https://www.luogu.com.cn/blog/fy123333/LuoguP5489Solution) 中查看。

## 题目分析 Hint

题目如下：

有一个 $n$ 个点的图，初始没有边。

有 $q$ 个操作，分为 $3$ 种：
1. `1 u v` 表示在 $u, v$ 之间连一条无向边
2. `2 u v` 表示求 $u, v$ 之间的割边数量
3. `3 u v` 表示求 $u, v$ 之间的割点数量

对于操作 $2, 3$，如果边不连通，那么输出 $-1$。

强制在线，每次的输入的 $u, v$ 都需要异或上 $last$。

操作 $1$ 中的动态加边说明这题是 LCT，动态加边比较基础，考虑的是用 LCT 动态维护割边和割点。

## 思路 Solution

首先是维护割边。首先能想到，环没有割边，链上每条边都是割边，那么维护割边的时候，当加边时产生了环，那么这条环上的所有边都不是割边。做法是联结一条边之后，如果不连通，则把两边权值设为 $1$，如果已经联通，那么两节点之间的链以及新加的这条边的权值设为 $0$，维护权值和。

接下来是割点。先转为静态的割点来讲，正常来说，我们会先考虑到圆方树。根据这个思路，我们可以动态维护圆方树。原本的所有点都是圆点，如果像上文一样，连接边是发现这两个节点已经联通，那么断开这个环上的连接并把这个子树上的点连接到一个方点上。维护和的时候直接求圆点的数量，因为对于每一个方点，都不存在割点，保证了正确性。

这两个操作我放在了两棵 LCT 里。时间复杂度每一个操作均摊下来都是 $O(n \log n)$。

下面放上通过代码：

```cpp
int n, q, opt, u, v, last, tot, res, cnt, fa[maxn];
struct LinkCutTree { // 这个棵 LCT 用来维护割边
    int chd[maxn][2], fa[maxn], revtag[maxn], val[maxn], sum[maxn], mrk[maxn];
    inline bool nRoot(int x) {
        return chd[fa[x]][0] == x || chd[fa[x]][1] == x;
    }
    inline void reverse(int x) {
        if (x) {
            swap(chd[x][0], chd[x][1]);
            revtag[x] ^= 1;
        }
    }
    inline void pushTag(int x) {
        if (x) {
            val[x] = sum[x] = 0;
            mrk[x] = 1;
        }
    }
    inline void pushUp(int x) {
        sum[x] = sum[chd[x][0]] + sum[chd[x][1]] + val[x];
    }
    inline void pushDown(int x) {
        if (revtag[x]) {
            reverse(chd[x][0]);
            reverse(chd[x][1]);
            revtag[x] = 0;
        }
        if (mrk[x]) {
            pushTag(chd[x][0]);
            pushTag(chd[x][1]);
            mrk[x] = 0;
        }
    }
    inline void pushAll(int x) {
        if (nRoot(x))
            pushAll(fa[x]);
        pushDown(x);
    }
    inline void rotate(int x) {
        int y = fa[x], z = fa[y], k = x == chd[y][1];
        chd[y][k] = chd[x][!k];
        chd[x][!k] = y;
        if (nRoot(y))
            chd[z][y == chd[z][1]] = x;
        if (chd[y][k])
            fa[chd[y][k]] = y;
        fa[y] = x;
        fa[x] = z;
        pushUp(y);
    }
    inline void splay(int x) {
        int y, z;
        for (pushAll(x); nRoot(x); rotate(x)) {
            y = fa[x], z = fa[y];
            if (nRoot(y))
                rotate((chd[y][1] == x) ^ (chd[z][1] == y) ? x : y);
        }
        pushUp(x);
    }
    inline void access(int x) {
        for (int y = 0; x; x = fa[y = x]) {
            splay(x);
            chd[x][1] = y;
            pushUp(x);
        }
    }
    inline void makeRoot(int x) {
        access(x);
        splay(x);
        reverse(x);
    }
    inline void link(int x, int y) {
        makeRoot(x);
        fa[x] = y;
    }
    inline void cut(int x, int y) {
        makeRoot(x);
        access(y);
        splay(y);
        fa[x] = chd[y][0] = 0;
        pushUp(y);
    }
} lct;
struct LinkCutTree2 { // 这棵 LCT 用来维护割点
    int chd[maxn][2], fa[maxn], revtag[maxn], val[maxn], sum[maxn], mrk[maxn], stk[maxn], num;
    inline bool nRoot(int x) {
        return chd[fa[x]][0] == x || chd[fa[x]][1] == x;
    }
    inline void reverse(int x) {
        if (x) {
            swap(chd[x][0], chd[x][1]);
            revtag[x] ^= 1;
        }
    }
    inline void pushTag(int x) {
        if (x) {
            val[x] = sum[x] = 0;
            mrk[x] = 1;
        }
    }
    inline void pushUp(int x) {
        sum[x] = sum[chd[x][0]] + sum[chd[x][1]] + val[x];
    }
    inline void pushDown(int x) {
        if (revtag[x]) {
            reverse(chd[x][0]);
            reverse(chd[x][1]);
            revtag[x] = 0;
        }
        if (mrk[x]) {
            pushTag(chd[x][0]);
            pushTag(chd[x][1]);
            mrk[x] = 0;
        }
    }
    inline void pushAll(int x) {
        if (nRoot(x))
            pushAll(fa[x]);
        pushDown(x);
    }
    inline void rotate(int x) {
        int y = fa[x], z = fa[y], k = x == chd[y][1];
        chd[y][k] = chd[x][!k];
        chd[x][!k] = y;
        if (nRoot(y))
            chd[z][y == chd[z][1]] = x;
        if (chd[y][k])
            fa[chd[y][k]] = y;
        fa[y] = x;
        fa[x] = z;
        pushUp(y);
    }
    inline void splay(int x) {
        int y, z;
        for (pushAll(x); nRoot(x); rotate(x)) {
            y = fa[x], z = fa[y];
            if (nRoot(y))
                rotate((chd[y][1] == x) ^ (chd[z][1] == y) ? x : y);
        }
        pushUp(x);
    }
    inline void access(int x) {
        for (int y = 0; x; x = fa[y = x]) {
            splay(x);
            chd[x][1] = y;
            pushUp(x);
        }
    }
    inline void makeRoot(int x) {
        access(x);
        splay(x);
        reverse(x);
    }
    inline void link(int x, int y) {
        makeRoot(x);
        fa[x] = y;
    }
    inline void cut(int x, int y) {
        makeRoot(x);
        access(y);
        splay(y);
        fa[x] = chd[y][0] = 0;
        pushUp(y);
    }
    inline void cpy(int now) {
        if (now) {
            pushDown(now);
            cpy(chd[now][0]);
            stk[++num] = now;
            cpy(chd[now][1]);
        }
    }
} lct2;
inline int find(int x) { // 并查集维护缩点之后的点
    return (x == fa[x]) ? x : fa[x] = find(fa[x]);
}
inline void getEdge(int u, int v) {
    int x = find(u), y = find(v);
    if (x != y) {
        res = -1;
        return;
    }
    lct.makeRoot(u);
    lct.access(v);
    lct.splay(v);
    res = lct.sum[v];
}
inline void getPoint(int u, int v) {
    int x = find(u), y = find(v);
    if (x != y) {
        res = -1;
        return;
    }
    lct2.makeRoot(u);
    lct2.access(v);
    lct2.splay(v);
    res = lct2.sum[v];
}
inline void link(int u, int v) {
    int x = find(u), y = find(v);
    if (x == y) {
        lct.makeRoot(u);
        lct.access(v);
        lct.splay(v);
        lct.pushTag(v);
        getPoint(u, v);
        if (res > 2) {
            ++cnt;
            lct2.makeRoot(u);
            lct2.access(v);
            lct2.splay(v);
            lct2.num = 0;
            lct2.cpy(v);
            for (int i = 1; i < lct2.num; ++i)
                lct2.cut(lct2.stk[i], lct2.stk[i+1]);
            for (int i = 1; i <= lct2.num; ++i)
                lct2.link(lct2.stk[i], cnt);
        }
    } else {
        ++tot;
        fa[y] = x;
        lct.val[tot] = 1;
        lct.link(u, tot);
        lct.link(tot, v);
        lct2.link(u, v);
    }
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n >> q;
    tot = cnt = n;
    for (int i = 1; i <= n; ++i)
        fa[i] = i, lct2.val[i] = 1;
    while (q--) {
        cin >> opt >> u >> v;
        u ^= last, v ^= last;
        if (opt == 1)
            link(u, v);
        else if (opt == 2) {
            getEdge(u, v);
            if (res != -1) 
                last = res;
            cout << res << "\n";
        }
        else if (opt == 3) {
            getPoint(u, v);
            if (res != -1) 
                last = res;
            cout << res << "\n";
        }
    }
    return 0;
}
```

截止写完题解的时间 2023-07-10 10:18，仍然是最优解（我也没卡常啊）。
