# Preface

几年前的题看下来确实是简单了。

#  Solution 

哥太过套路了导致这个题。

我们称 $s_i$ 为小串，$S$ 为大串。

考虑建出关于 $s_i$ 的 ACAM 的 fail 树。 

我们考虑将 $S$ 和 ACAM 进行匹配得到 $|S|$ 个节点，我们对其建出虚树方便我们计算答案。

注意到 kth 问题的常见解法是二分答案，所以我们先二分答案 $T$。

我们利用虚树上面的节点 $x$ 计算答案。每次我们只考虑 $fa_x \to x$ 这一段祖先-后代链上的字符串 $s_i$ 的答案，注意到我们当前节点会对这些节点的 $v_i$ 产生 $\times sz_x$ 的贡献，所以只需要查询 $v_i \geq \lceil \frac{T}{cnt_x}\rceil$, 如果要精细地实现，这等价于入栈序上在线二维数点，使用主席树即可。

复杂度大概是 $O(\sum |S| \log V \log ans )$。

代码如下：


```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)

using namespace std;

typedef long long ll;
const int _ = 5e5 + 5, V = 1e3;
int read() {
    int x = 0, f = 1;
    char ch = getchar();

    while (ch < '0' || ch > '9') {
        if (ch == '-')
            f = -1;

        ch = getchar();
    }

    while (ch >= '0' && ch <= '9') {
        x = x * 10 + ch - 48;
        ch = getchar();
    }

    return x * f;
}


int n, q, dfc;
int cnt = 1, ch[_][26], fail[_];
int dfn[_], pa[_][20], sz[_], dep[_];
int val[_];

vector <int> e[_], mark[_];

void insert(string T, int id) {
    int x = 1;
    rep(i, 0, T.size() - 1) {
        int idx = T[i] - 'a';

        if (!ch[x][idx])
            ch[x][idx] = ++ cnt;

        x = ch[x][idx];
    }
    mark[x].push_back(id);
}
void BFS() {
    queue <int> q;
    rep(i, 0, 25) ch[0][i] = 1;
    q.push(1);

    while (! q.empty()) {
        int u = q.front();
        q.pop();
        rep(i, 0, 25) {
            if (ch[u][i])
                q.push(ch[u][i]), fail[ch[u][i]] = ch[fail[u]][i];
            else
                ch[u][i] = ch[fail[u]][i];
        }
        e[fail[u]].push_back(u);
    }
}

int tot, rt[_], t[_ * 15], lc[_ * 15], rc[_ * 15];
void insert(int &x, int y, int l, int r, int p, int v) {
    x = ++ tot;
    t[x] = t[y] + v, lc[x] = lc[y], rc[x] = rc[y];

    if (l == r)
        return ;

    int mid = (l + r) >> 1;
    p <= mid ? insert(lc[x], lc[y], l, mid, p, v) : insert(rc[x], rc[y], mid + 1, r, p, v);
}
int query(int x, int y, int l, int r, int ql, int qr) {
    if (ql > qr)
        return 0;

    if (ql <= l && r <= qr)
        return t[x] - t[y];

    int mid = (l + r) >> 1, ret = 0;

    if (ql <= mid)
        ret = query(lc[x], lc[y], l, mid, ql, qr);

    if (qr > mid)
        ret += query(rc[x], rc[y], mid + 1, r, ql, qr);

    return ret;
}
void dfs(int x) {
    dfn[x] = ++ dfc,
             pa[x][0] = fail[x], dep[x] = dep[fail[x]] + 1;

    if (mark[x].size()) {
        rt[x] = rt[fail[x]];

        for (int y : mark[x]) {
            insert(rt[x], rt[x], 1, V, val[y], 1);
        }
    } else
        rt[x] = rt[fail[x]];

    rep(i, 1, 19) pa[x][i] = pa[pa[x][i - 1]][i - 1];

    for (int y : e[x])
        dfs(y);
}

int stp, st[_];
vector <int> G[_], Node;
bool cmp(int x, int y) {
    return dfn[x] < dfn[y];
}
int LCA(int x, int y) {
    if (dep[x] < dep[y])
        swap(x, y);

    int d = dep[x] - dep[y];
    rep(i, 0, 19)

    if (d & (1 << i))
        x = pa[x][i];

    if (x == y)
        return x;

    per(i, 19, 0)

    if (pa[x][i] != pa[y][i])
        x = pa[x][i], y = pa[y][i];

    return pa[x][0];
}
void ins(int x) {
    if (stp == 1) {
        st[++ stp] = x;
        return;
    }

    int ance = LCA(x, st[stp]);

    while (stp > 1 && dep[ance] < dep[st[stp - 1]])
        G[st[stp - 1]].push_back(st[stp]), stp --;

    if (dep[ance] < dep[st[stp]])
        G[ance].push_back(st[stp --]);

    if (!stp || st[stp] != ance)
        st[++ stp] = ance;

    st[++ stp] = x;
}
void buildVT() {
    st[stp = 1] = 1;


    set <int> s(Node.begin(), Node.end());
    Node.assign(s.begin(), s.end());
    sort(Node.begin(), Node.end(), cmp);

    for (int j = 0; j < Node.size(); j ++)
        ins(Node[j]);

    while (stp)
        G[st[stp - 1]].push_back(st[stp]), stp --;

    Node.clear();
}
void getsz(int x) {
    for (int y : G[x])
        getsz(y), sz[x] += sz[y];
}
int check(int x, int fa, int v) {
    int cnt = 0;

    for (int y : G[x])
        cnt += check(y, x, v);

    int ra = v / sz[x];

    if (ra * sz[x] < v)
        ra ++;

    int T = query(rt[x], rt[fa], 1, V, ra, V);
    cnt += query(rt[x], rt[fa], 1, V, ra, V);
    return cnt;
}
void clr(int x) {
    sz[x] = 0;

    for (int y : G[x])
        clr(y);

    G[x].clear();
}

int main() {
    n = read(), q = read();
    rep(i, 1, n) {
        string S;
        cin >> S, insert(S, i);
        val[i] = read();
    }
    BFS();
    dfs(1);

    while (q --) {
        string S;
        cin >> S;
        int x = 1, k = read();
        rep(i, 0, S.size() - 1)
        x = ch[x][S[i] - 'a'], Node.push_back(x), sz[x] ++;
        buildVT();
        getsz(1);
        int l = 1, r = 1000 * 500000, ret = 0;

        while (l <= r) {
            int mid = (l + r) >> 1;

            if (check(1, 0, mid) >= k)
                l = mid + 1,
                ret = mid;
            else
                r = mid - 1;
        }

        printf("%d\n", ret);
        clr(1);
    }

    return 0;
}
```
