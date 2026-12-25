## Sol

按心路历程编写，有心的读者务必看完。

---

由于对称轴两侧的节点数起码是要相同的，而重心又有相关性质，所以不难猜到重心要在对称轴上。小证一下，假设某个重心 $z$ 不在对称轴上，那么它就是在左 / 右的某一侧，而根据重心的性质，其至少会带走一半多的点，这就导致两侧点数绝对无法平衡，因此重心必须在对称轴上。

也就是说，在看待一个对称树时，给其定根重心才是有道理的。

之后就是考虑定根后判断对称。

显然，两个子树对称时，这两个子树必须同构，那么不难想到对定根后的整个数做一次树上的哈希。

分层考虑。显然，如果（以）每一层的（节点为根的）所有子树都能在同层配对同构树，那么说明可以对称；否则，如果每一层有 $\le 1$ 个树无法配对，也是可能对称的，这种情况下对称显然要求每一层无法配对的树都得套到更上一层的无法配对的树里，这样才能把这些没法配对的点放在对称轴上（对此，可以打标记、记父亲，在对每层考虑完后跳父亲）。

特别地，根下面的一层可以允许最多两个无法配对的子树，因为其中一个子树可以举到根的顶上，例如样例三 $1,9,10$ 组成的子树：

![](https://cdn.luogu.com.cn/upload/image_hosting/9yzlvp9q.png)

此时，举到脑袋顶上的这个树，在统计时可以算作根结点的若干更高层，好处是每一层的限制又化归到了“每层仅有 $\le 1$ 个子树可以不匹配”的状况。

时间复杂度 $O(n\log n)$，这里带个 $\log$ 是因为对每层节点为根的子树考虑时，把哈希值、节点编号组成的有序二元组排序了，实际实现时有好的规避手段。

---

但是上面这个做法在双重心时不大行，因为之前的论断“至少带走一半多的点”可能退至恰好一半，这就导致中心可以直接穿过两重心连边中点，即两个重心分别在图两侧。

对于这种情况的处理也简单，不思考了，干脆大力出奇迹，对定根一号重心、二号重心、两重心连边中点的三种情况都做一次，就可以了。

不过是三倍常数而已，理论上还是 $O(n\log n)$。

---

树的重心要是有两个的话，我就是不想要检查三次，懒。考虑能不能省省。

树的重心在存在两个时有个显然的性质，即这两个点之间的连边断开后，树会分成两个相同点数的连通块。

此时，任选一个重心为根，则以另一个重心为根的子树就独占了目前根的下层的 $n-1$ 个点中的一半**多一个**，这就导致子树间不可能对称。

所以，此时必须选择两重心连边中点做。

可以在两个重心之间塞个中间点，然后就化归到重心一个的情况了。

---

写代码的时候想到了一个问题。

具体地，上面做法在同层选同哈希值的子树根是任意的，这就导致每一层的不匹配点也不一致，万一这种选法导致上下层的不匹配点对不上（而实际是可以对上的），该怎么办？

这确实是一个大问题（大雾）。

思考这个问题的本质原因是什么。显然，如果下层不匹配点的父亲节点的子树与上层的某个不匹配点为根的子树可以同构，那么重新标号也就解决了这个问题；而这个问题不能被解决时，即说明上层不匹配点的子树哈希对应不了下层不匹配点的父亲节点的子树哈希。

下决上会产生诸多差异，而上决下就解决了这个问题。所以不妨先看看最上层，因为上决下，下层的所有不对应点都是从上层出发的。

次上层，也就是根的儿子们，允许两个不匹配点，其他的沿着虚拟的对称轴对称排开，于是顺便可以发现“匹配上的不用处理”这一好事，代码量显然简化不少。

剩下的至多两个不匹配点为根形成的子树，都得轴对称，这就成了一个子问题，不过这个子问题内部对于每一层的要求是绝对的 $\le1$ 个不匹配点。在这个子问题内，可以从上到下决定对称轴上点，也就是不匹配点，这只需要个 DFS 就可以解决（也就是说，每次走向唯一指定的不匹配点）。由于从上到下选择时，任意选其他的同构子树作为不匹配子树，也可以通过重新标号、利用同构去互换等办法对应到其他的选法上，所以此时从上到下的决断任意就没有任何问题了。

最坏的时间复杂度不变，但是平均表现会快很多。

---

:::success[Code]{open}

```cpp line-numbers
#include <bits/stdc++.h>
#define sfr return cerr << "safe\n", 0;
#define sf_void return cerr << "safe\n", void();
using namespace std;
using ull = unsigned long long;
using ll = long long;
using i128 = __int128;
using pr = pair<int, int>;
using prt = tuple<int, int>;
using tpt = tuple<int, int, int>;
const int N = 10010;

mt19937_64 rd{random_device{}()};
int T, n, siz[N], fa[N]; ull msk;
int col[N]; ull colw[26];
int zxid1, zxid2, zxcnt;
vector<int> E[N];
ull h[N];

auto f(ull hs) { hs ^= msk, hs ^= hs << 7, hs ^= hs >> 8, hs ^= hs << 9, hs ^= hs >> 1, hs ^= hs << 13, hs ^= msk; return hs; }

auto dfs1(int u, int fa) -> void {
    siz[u] = 1;
    bool flg = 1;
    for (auto &v : E[u]) {
        if (v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        flg &= (siz[v] <= n / 2);
    }
    flg &= (n - siz[u] <= n / 2);
    if (flg) {
        ++zxcnt;
        if (zxcnt == 1) zxid1 = u;
        else zxid2 = u;
    }
}

auto dfs2(int u, int fa) -> void {
    ::fa[u] = fa;
    siz[u] = 1;
    h[u] = colw[col[u]];
    for (auto &v : E[u]) {
        if (v == fa) continue;
        dfs2(v, u);
        h[u] += f(h[v]);
        siz[u] += siz[v];
    }
}

auto dfs3(int u) -> bool {
    vector<pair<ull, int> > tmp;
    for (auto &v : E[u]) if (v != fa[u]) {
        tmp.emplace_back(h[v], v);
    }
    sort(tmp.begin(), tmp.end());
    queue<int> fku;
    for (int i = 0, ss = tmp.size(); i < ss; ) {
        if (i + 1 < ss && tmp[i].first == tmp[i + 1].first) i += 2;
        else fku.emplace(tmp[i].second), ++i;
    }
    if (fku.size() > 1) return 0;
    if (fku.empty()) return 1;
    return dfs3(fku.front());
}

auto sol() {
    cin >> n, msk = rd();
    char ch;
    for (int i = 1; i <= n; ++i) cin >> ch, col[i] = ch - 'A';
    for (int i = 0; i < 26; ++i) colw[i] = rd();
    for (int i = 1, u, v; i < n; ++i) {
        cin >> u >> v, E[u].emplace_back(v), E[v].emplace_back(u);
    }
    // sf_void
    dfs1(1, 0);
    int rt;
    // sf_void
    if (zxcnt == 2) {
        vector<int>::iterator fk1, fk2;
        for (auto v = E[zxid1].begin(); v != E[zxid1].end(); v = next(v)) {
            if (*v == zxid2) fk1 = v; // E[zxid1].erase(v);
        }
        for (auto v = E[zxid2].begin(); v != E[zxid2].end(); v = next(v)) {
            if (*v == zxid1) fk2 = v;
        }
        E[zxid1].erase(fk1), E[zxid2].erase(fk2);
        ++n;
        E[n].emplace_back(zxid1), E[n].emplace_back(zxid2);
        E[zxid1].emplace_back(n), E[zxid2].emplace_back(n);
        rt = n;
    } else rt = zxid1;
    dfs2(rt, 0);
    vector<pair<ull, int> > tmp;
    for (auto &v : E[rt]) {
        tmp.emplace_back(h[v], v);
    }
    sort(tmp.begin(), tmp.end());
    queue<int> fku;
    for (int i = 0, ss = tmp.size(); i < ss; ) {
        if (i + 1 < ss && tmp[i].first == tmp[i + 1].first) i += 2;
        else fku.emplace(tmp[i].second), ++i;
    }
    bool ans = 1;
    ans &= (fku.size() <= 2);
    while (!fku.empty()) {
        auto st = fku.front(); fku.pop();
        ans &= (dfs3(st));
    }
    cout << (ans ? "SYMMETRIC" : "NOT SYMMETRIC") << "\n";
    for (int i = 1; i <= n; ++i) E[i].clear();
    zxcnt = 0;
}

auto main() -> signed {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    cin >> T;
    for (int i = 1; i <= T; ++i) cout << "Case #" << i << ": ", sol();
}
```

:::
