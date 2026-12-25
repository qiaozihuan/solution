发现题解区没有在线做法，这里给出一种简单的在线做法。

令当前在 $t$ 时刻，限制为 $c$，第 $i$ 个人的危险值为 $s_i$。

则需要满足：

$$
\begin{aligned}
t-s_i>c\\
-s_i>c-t\\
s_i<t-c\\
\end{aligned}
$$

然后就是树链剖分，然后维护链信息即可。

需要支持维护单点修改，区间查小于某值的的数个数。这个可以用分块搞。当然可以块内排序，但是也可以用树状数组维护。

对于每个块，维护一个权值树状数组，然后对于整块直接查询，零散块暴力即可。

注意空间，块长为 $1000$ 较为合适。

修改复杂度 $O(\log n)$，查询复杂度 $O(\sqrt n\log^2 n)$，但是数据比较水，就可以过去。

总复杂度 $O(n\sqrt n \log^2 n)$。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define MAXN 200001
#define MAXM 210

int n, q, opt, u, v, c, cnt, now;
int id[MAXN];
int dep[MAXN], top[MAXN], son[MAXN], fa[MAXN], siz[MAXN];
vector<int> e[MAXN];

void dfs1(int x){
    siz[x] = 1;
    dep[x] = dep[fa[x]] + 1;
    for (auto i: e[x]){
        if (i ^ fa[x]){
            dfs1(i);
            siz[x] += siz[i];
            if (siz[son[x]] < siz[i]) son[x] = i;
        }
    }
}

void dfs2(int x, int tp){
    top[x] = tp;
    id[x] = ++cnt;
    if (son[x]) dfs2(son[x], tp);
    for (auto i: e[x]){
        if (i != fa[x] && i != son[x]) dfs2(i, i);
    }
}

struct BIT{
#define lowbit(x) (x & -x)
    int c[MAXN];
    void add(int x){
        while (x <= q){
            ++c[x];
            x += lowbit(x);
        }
    }

    int query(int x){
        int res(0);
        while (x){
            res += c[x];
            x -= lowbit(x);
        }
        return res;
    }
};

struct Block{
    int len;
    int a[MAXN], bl[MAXN];
    int L[MAXM], R[MAXM];
    BIT tr[MAXM];
    void init(){
        len = 1000;
        int tot((n-1)/len+1);
        for (int i(1); i<=tot; ++i){
            L[i] = R[i-1] + 1;
            R[i] = i * len;
        }
        R[tot] = n;
        for (int i(1); i<=n; ++i) a[i] = INT_MAX;
        for (int i(1); i<=tot; ++i){
            for (int j(L[i]); j<=R[i]; ++j) bl[j] = i;
        }
    }

    void modify(int x, int k){
        tr[bl[x]].add(k);
        a[x] = k;
    }

    int query(int l, int r, int k){
        if (k <= 0) return 0;
        int p(bl[l]), q(bl[r]), ans(0);
        if (p == q){
            for (int i(l); i<=r; ++i) ans += a[i] < k;
            return ans;
        }

        for (int i(l); i<=R[p]; ++i) ans += a[i] < k;
        for (int i(p+1); i<q; ++i) ans += tr[i].query(k-1);
        for (int i(L[q]); i<=r; ++i) ans += a[i] < k;
        return ans;
    }
}fk;

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    cin >> n;
    for (int i(1); i<=n; ++i){
        cin >> fa[i];
        if (fa[i]) e[fa[i]].push_back(i);
    }
    dfs1(1);
    dfs2(1, 1);
    fk.init();

	cin >> q;
    for (int i(1); i<=q; ++i){
        cin >> opt;
        if (opt == 1){
            cin >> u >> v >> c;
            c = i-c;
            int res(0), res2(0);
            while (top[u] ^ top[v]){
                if (dep[top[u]] < dep[top[v]]) swap(u, v);
                res += fk.query(id[top[u]], id[u], c);
                res2 += id[u]-id[top[u]]+1;
                u = fa[top[u]];
            }
            if (dep[u] > dep[v]) swap(u, v);
            cout << res2 + (id[v]-id[u]+1) << ' ' << res + fk.query(id[u], id[v], c) << '\n';
        }else{
            cin >> u;
            fk.modify(id[u], i);
        }
    }

    return 0;
}

```
