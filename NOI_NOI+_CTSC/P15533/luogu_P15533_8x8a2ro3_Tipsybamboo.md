首先我们看到题面可以想到，对于询问 $u, v$，似乎只有路径上的点有用，下面小小证明一下（可能也不严谨？）。

![](https://cdn.luogu.com.cn/upload/image_hosting/lqjbc8ks.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

考虑如果想要用到 $5$，那么必须通过连边连出去，如果连边的原因是 $1,2$ 为 $E$ 或者 $2,3$ 为 $E$，那么可以直接连接 $1,3$，于是白搞。

否则 $2,5$ 是 $E$，若 $1,3$ 也有一个 $E$，同上。否则可以连接 $(5,3)$ 和 $(5,1)$ 两条边，但是容易观察到无法连接其他边了，并且走 $1 \rightarrow 5 \rightarrow 3$ 和 $1 \rightarrow 2 \rightarrow 3$ 是一样的，得出结论 $5$ 是废的。

于是我们考虑将路径变成一个 $01$ 序列，$E\rightarrow 1$，$I\rightarrow 0$，观察序列变化方式。每次有用的连边相当于删去一个字符，但是可以观察到 $0$ 是不能被删除的，因为根据题意，合法删除方式是 $110,110,111$ 当中删掉中间那个字符。于是我们考虑用 $0$ 将整个序列断开，每一小段都是连续 $1$ 序列。

现在我们考虑如何动态查询一条路径的答案，树链剖分可能性（也可能不行？），我采用的是倍增，我保存 $ans[i][j]$ 表示点 $i$ 以及其最近 $2^j - 1$ 个祖先的情况，现在面临两个问题：
1. 如何保存所谓的“情况”？
2. 如何拼接两个序列？

对于第一个问题，显然我们需要保存从第一天开始每一天会缩短多少，但是 $T\le 10^5$，直接存是 $nT$ 级别的。我们注意到对于任何一段连续的 $1$ 每一天都会到达原来一半的量级，所以存在删边的天数是 $\log n$，即实际上有用的天数只有这么多，就变成 $n \log n$ 级别的了。

拼接两个序列的时候，容易想到直接把两端头尾原来的贡献减掉，再把头尾合并后的新贡献加入即可，于是我们还需要维护每个序列头尾各有多少个连续的 $1$。

下面是一些实现细节：

1. 对于询问是 $lca = u$ 或 $v$ 还是都不等于可能需要小小分讨一下。
2. 可以写一个函数计算连续 $1$ 的长度为 $n$ 的序列的贡献是多少，这部分要尤其注意的是，对于一段这样的序列，以 $n=3$ 距离，序列的两边是 $1110$，$01110$，还是 $111$（即两边是空的还是 $0$）答案是不同的。
3. 在 $lca \neq u, v$ 时统计另外一边的时候可能需要调转头尾。

## 代码如下
```cpp
#include<bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; ++i)
#define irep(i, r, l) for (int i = r; i >= l; --i)
using namespace std;


const int N = 1e5 + 5, M = 17;

struct Info {
    int hd, ta, len, red[M];
};

vector <int> road[N];
int a[N], dep[N], f[N][M];
Info ans[N][M];

void clear (Info &inx) {
    inx.hd = inx.ta = inx.len = 0;
    rep (i, 0, 16) inx.red[i] = 0; 
}

void init (Info &inx, int u) {
    inx.hd = inx.ta = a[u], inx.len = 1;
}

void calc (Info &tar, int inx, int tp, int dep, int sym) {
    if ((tp == 0 && inx <= 2) || (tp >= 1 && inx <= 1)) return;
    if (tp == 2) tar.red[dep] += ((inx + 1) >> 1) * sym, calc (tar, inx - ((inx + 1) >> 1), tp, dep + 1, sym);
    else if (tp == 1) tar.red[dep] += (inx >> 1) * sym, calc (tar, inx - (inx >> 1), tp, dep + 1, sym);
    else tar.red[dep] += ((inx - 1) >> 1) * sym, calc (tar, inx - ((inx - 1) >> 1), tp, dep + 1, sym);
}

void merge (Info &tar, Info inx, Info iny) {
    tar.hd = inx.hd, tar.ta = iny.ta, tar.len = inx.len + iny.len;
    rep (i, 0, 16) tar.red[i] = inx.red[i] + iny.red[i];
    if (tar.hd == inx.len) tar.hd = inx.len + iny.hd;
    if (tar.ta == iny.len) tar.ta = iny.len + inx.ta;
    calc (tar, inx.ta, (inx.ta != inx.len), 0, -1), calc (tar, iny.hd, (iny.hd != iny.len), 0, -1);
    if (inx.ta != inx.len && iny.hd != iny.len) calc (tar, inx.ta + iny.hd, 2, 0, 1);
    else calc (tar, inx.ta + iny.hd, (inx.ta != inx.len || iny.hd != iny.len), 0, 1);
}

void cpy (Info &inx, Info iny) {
    inx = iny, inx.hd = iny.ta, inx.ta = iny.hd;
}

void dfs (int u, int fa) {
    dep[u] = dep[fa] + 1, f[u][0] = fa;
    rep (j, 1, 16) f[u][j] = f[f[u][j - 1]][j - 1];
    init (ans[u][0], u);
    rep (j, 1, 16) {
        if (f[u][j] == -1) continue;
        merge (ans[u][j], ans[u][j - 1], ans[f[u][j - 1]][j - 1]);
    }
    for (int i : road[u]) {
        if (i == fa) continue;
        rep (j, 1, 16) f[i][j] = f[f[i][j - 1]][j - 1];
        dfs (i, u);
    }
}

int getlca (int inx, int iny) {
    int diff = abs (dep[inx] - dep[iny]);
    if (dep[inx] < dep[iny]) swap (inx, iny);
    rep (i, 0, 16) if ((diff >> i) & 1) inx = f[inx][i];
    if (inx == iny) return inx;
    irep (i, 16, 0) if (f[inx][i] != f[iny][i]) inx = f[inx][i], iny = f[iny][i];
    return f[inx][0];
}

void getans (Info &ret, int u, int v, int lca) {
    bool flag = false;
    int diff = dep[u] - dep[lca] + 1;
    stack <pair <int, int> > wat;
    Info tmp;
    rep (i, 0, 16) {
        if ((diff >> i) & 1) {
            if (!flag) ret = ans[u][i], u = f[u][i], flag = true;
            else merge (ret, ret, ans[u][i]), u = f[u][i];
        }
    }
    if (v == lca) return ;
    diff = dep[v] - dep[lca];
    rep (i, 0, 16) if ((diff >> i) & 1) wat.push ({v, i}), v = f[v][i];
    while (!wat.empty ()) cpy (tmp, ans[wat.top ().first][wat.top ().second]), merge (ret, ret, tmp), wat.pop ();
}

int main () {
    #ifdef LOCAL
    freopen ("test.in", "r", stdin);
    freopen ("test.out", "w", stdout);
    #endif
    int n, q, inu, inv, intt, lca, fans;
    char ch;
    Info tmp;
    cin >> n >> q;
    rep (i, 1, n) cin >> ch, a[i] = (ch == 'E' ? 1 : 0);
    rep (i, 1, n - 1) cin >> inu >> inv, road[inu].push_back (inv), road[inv].push_back (inu);
    rep (i, 1, 16) f[0][0] = -1;
    dfs (1, 0);
    rep (i, 1, q) {
        cin >> inu >> inv >> intt, intt = min (intt, 17), lca = getlca (inu, inv);
        clear (tmp), getans (tmp, inu, inv, lca), fans = INT_MAX;
        // rep (j, 0, 15) cout << tmp.red[j] << " ";
        // cout << endl;
        rep (j, 1, intt) tmp.len -= tmp.red[j - 1], fans = min (fans, tmp.len + j - 1);
        cout << fans << endl;
    }
    return 0;
}
```

如果有错误或者没看懂的欢迎私信，感谢阅读！
