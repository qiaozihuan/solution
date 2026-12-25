偷了官解的图。

我们先考虑进攻方必胜的充要条件。随机选一个度数 $\ge 3$ 的点作为根，方便讨论。
最难守的点当然是叶子，因为必须要在其本身或其父亲上设防。但是如果在叶子上设防就不太优，因为只能管到自己和父亲。我们考虑进攻一个点的防守过程：将一个相邻点挪过来，然后这个相邻点就失去了防守，我们又要从这个相邻点的相邻点中找一个来补上（否则下一回合直接进攻这个点，下下回合再进攻挪过来防守的点，最终进攻方可以强制防守方这么做），以此类推，相当于把一条链向这个被进攻的点挪了一下。

考察非叶节点个数，若 $k <$ 非叶节点个数，叶子设防的情况显然不优，那么由于叶子的父亲必须设防，肯定存在一个非叶子没有设防，进攻这个点，就会有一条链过来，链的尾部点不被设防，下一次进攻这个尾部的儿子即可。若 $k >$ 非叶节点个数，我们覆盖所有非叶子，然后再随便覆盖一个叶子，如下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/7xnc0oip.png)
然后考虑进攻一个叶子：
![](https://cdn.luogu.com.cn/upload/image_hosting/i0foj7uz.png)
那么把有防守那个叶子和进攻点的父亲这条链挪一格：
![](https://cdn.luogu.com.cn/upload/image_hosting/f5tjk0bc.png)
然后还是“所有非叶子都有防守，有一个叶子有防守的情况”，于是无法攻破。

然后考虑 $k =$ 非叶子数量的情况：
根据前面的结论，显然一定要全部防守非叶子。
先随便攻击一个叶子：
![](https://cdn.luogu.com.cn/upload/image_hosting/b0juhw0m.png)
那么挪动的链的一段一定是根，否则就倒闭了：
![](https://cdn.luogu.com.cn/upload/image_hosting/vtu2anko.png)
那么我们发现，下面红色的这一棵子树防守的节点数已经大于非叶子数了，无法被进攻。
![](https://cdn.luogu.com.cn/upload/image_hosting/8nuxg27y.png)
但是此时，蓝色的子树防守数仍为非叶子树
![](https://cdn.luogu.com.cn/upload/image_hosting/9325agby.png)
继续进攻一个叶子：
![](https://cdn.luogu.com.cn/upload/image_hosting/67coamvm.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/1jqfd8zm.png)
最后产生了下图红色子树的结构，显然进攻两个叶子即可。
![](https://cdn.luogu.com.cn/upload/image_hosting/1aayy6tx.png)
总进攻次数不超过 $2n$ 次，所以肯定可以攻破。
当然我是进攻方，我不跟你玩脑筋，我直接把所有叶子先进攻一遍再进攻一遍就好了。
```cpp
namespace Loop1st {
int n, m, rt, cnt, fa[N], dep[N], deg[N], b[N];
vector<int>e[N], leaf;
void dfs(int u) {
    for (int v : e[u]) if (v != fa[u]) {    
        fa[v] = u;
        dep[v] = dep[u] + 1;
        dfs(v);
    }
}
void check() {
    for (int u = 1; u <= n; u++) {
        bool fl = !b[u];
        for (int v : e[u]) fl &= !b[v];
        if (fl) {
            cout << u - 1 << endl;
            exit(0);
        }
    }
}
int lca(int u, int v) {
    if (dep[u] < dep[v]) swap(u, v);
    while (dep[u] > dep[v]) u = fa[u];
    while (u != v) u = fa[u], v = fa[v];
    return u;
}
void attack() {
    cout << "ATTACK" << endl;
    for (int i = 0, u; i < m; i++) cin >> u, u++, b[u] = 1;
    int cur = leaf.size();
    for (int i = 0; i < cur; i++) leaf.push_back(leaf[i]);
    check();
    for (int x : leaf) if (!b[x]) {
        cout << x - 1 << endl;
        int k;
        if (!(cin >> k)) return ;
        while (k--) { int u, v; cin >> u >> v; u++; v++; b[u]--; b[v]++; }
        check();
    } 
}
void defend() {
    cout << "DEFEND" << endl;
    for (int i = 1; i <= n; i++) if (deg[i] >= 3) cout << i - 1 << ' ', b[i] = 1;
    for (int i = 0; i < m - cnt; i++) cout << leaf[i] - 1 << ' ', b[leaf[i]] = 1;
    cout << endl;
    int u, p = leaf[0];
    while (true) {
        cin >> u; u++;
        if (!u) return ;
        if (b[u]) { cout << 0 << endl; continue; }
        int d = lca(u, p), x = p;
        vector<pii>res;
        while (x != d) res.push_back({x, fa[x]}), x = fa[x];
        x = u;
        while (x != d) res.push_back({fa[x], x}), x = fa[x];
        cout << (int)res.size() << ' ';
        for (auto [x, y] : res) cout << x - 1 << ' ' << y - 1 << ' ';
        cout << endl;
        b[p] = 0; b[u] = 1;
        p = u;
    }
}
void Main(int tc) {
    cin >> n >> m;
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        u++; v++;
        e[u].push_back(v);
        e[v].push_back(u);
        deg[u]++; deg[v]++;
    }
    for (int i = 1; i <= n; i++) {
        if (deg[i] >= 3) cnt++, rt = i;
        else leaf.push_back(i);
    }
    dfs(rt);
    if (m > cnt) defend();
    else attack();
}

}
```
