这个题可以做到 $O(n\sqrt n)$，但是我还是想分享一下 $O(n\sqrt {n\log n})$ 做法，感觉常数挺大，调了块长才过。

就是考虑根号分治，对于小长度的串，可以直接暴力跑，对于 $l\le B$，设 $f_i$ 表示 $i$ 开头长度为 $l$ 的串最多有多少不交的，这个可以跑 SA 之后每次找到 height 数组 $\ge l$ 的一段分成一类，每次找一类的最大值即可，复杂度 $O(nB)$。

剩下的部分在 SAM 上考虑，考虑一个点 $u$ 的 endpos 集合，对于一个长度 $l$，每次肯定取 $len_u\ge l$ 的最上面的节点，这个节点的 endpos 数量才尽可能多。因此，考虑从大到小枚举 $l$，用线段树合并维护 endpos 节点，每次新合并一个节点就暴力用线段树查下一个点。更新的时候考虑设 $q_i$ 表示 $i$ 是第几段，势能为 $\Phi=\sum q_i$，由于 $q_i\le O(\frac{n}{B})$，因此总势能是不超过 $O(\frac{n^2}B)$ 的。用 priority_queue 维护势能变化的时候 $l$ 的位置，每次枚举到的时候把一个点认为其可以更新下一个点即可。这部分复杂度是 $O(\frac{n^2\log n}B)$ 的。

平衡复杂度得到 $O(n\sqrt{n\log n})$。

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define ls tr[p].lc
#define rs tr[p].rc
#define mid (l + r >> 1)
#define pii pair<int, int>
using namespace std;
bool f1;
const int N = 4e5 + 5, Sigma = 26, P = 20090723, mod1 = 1e9 + 7, mod2 = 1e9 + 9;
int n, k, ps[N], ans, dp[N];
pii hsh[N], qp[N];
char str[N];
struct SAM {
    int fa[N], len[N], nxt[N][26], idx = 0;
    inline int ins(int c, int lst) {
        int p = lst;
        while(p && !nxt[p][c]) p = fa[p];
        if(!nxt[p][c]) {
            idx++, len[idx] = len[lst] + 1;
        }
        else if(len[nxt[p][c]] == len[p] + 1) {
            idx++, len[idx] = len[lst] + 1, fa[idx] = nxt[p][c];
        }
        else {
            idx++, len[idx] = len[p] + 1, fa[idx] = fa[nxt[p][c]], fa[nxt[p][c]] = idx;
            for(int i = 0; i < Sigma; i++) nxt[idx][i] = nxt[nxt[p][c]][i];
            int q = nxt[p][c];
            for(int i = p; nxt[i][c] == q; i = fa[i]) nxt[i][c] = idx;
            idx++, len[idx] = len[lst] + 1, fa[idx] = nxt[p][c];
        }
        for(int i = lst; !nxt[i][c]; i = fa[i]) nxt[i][c] = idx;
        return idx;
    }
    inline void print() {
        for(int i = 0; i <= idx; i++) {
            printf("x = %d, fa = %d, len = %d, nxt : ", i, fa[i], len[i]);
            for(int j = 0; j < 26; j++) if(nxt[i][j]){
                printf("[%d] = %d ", j, nxt[i][j]);
            }
            puts("");
        }
        for(int i = 0; i <= idx; i++) {
            for(int j = 0; j < 26; j++) if(nxt[i][j]){
                printf("%d %d %c\n", i, nxt[i][j], j + 'a');
            }
        }
    }
}sam;
inline void chkmax(int &x, int y) {
    if(x < y) x = y;
}
int B;
vector<int> vec[N];
struct node {
    ull key; int val;
};
struct Unordered_Map {
    int fir[P], nxt[N], del[N], tl, idx;
    node e[N];
    inline int& operator [] (ull key) {
        int u = key % P;
        for(int i = fir[u]; i ; i = nxt[i]) if(e[i].key == key) {
            return e[i].val;
        }
        if(!fir[u]) del[++tl] = u;
        idx++, e[idx].val = 0, e[idx].key = key, nxt[idx] = fir[u], fir[u] = idx;
        return e[idx].val;
    }
    inline void clear() {
        for(int i = 1; i <= tl; i++) fir[del[i]] = 0;
        tl = idx = 0;
    }
}mp;
struct Node {
    int lc, rc;
}tr[N << 5];
bool vis[N];
int nxt[N], rpos[N], idx, rt[N], bl[N], Id[N];
priority_queue<pii> pq;
vector<int> id[N], G[N];
int sa[N], hgt[N];
namespace SA {
int rk[N], rk1[N], rk2[N], sum[N];
bool vis[N];
vector<int> vc[N];
inline bool SA(int stp) {
    for(int i = 0; i <= n; i++) {
        sum[i] = 0;
        vis[i] = false;
        vc[i].clear();
    }
    bool flg = true;
    for(int i = 1; i <= n; i++) {
        flg &= !vis[rk[i]], vis[rk[i]] = true;
        rk1[i] = rk[i], rk2[i] = i + stp <= n ? rk[i + stp] : 0;
        sum[rk1[i]]++, vc[rk2[i]].emplace_back(i);
    }
    if(flg) return false;
    for(int i = 1; i <= n; i++) sum[i] += sum[i - 1];
    for(int i = n; ~i; i--) {
        for(int p : vc[i]) {
            rk[p] = sum[rk1[p]];
        }
        for(int p : vc[i]) sum[rk1[p]]--;
    }
    return true;
}
inline void init() {
    for(int i = 1; i <= n; i++) sum[str[i]]++;
    for(int i = 1; i <= 128; i++) sum[i] += sum[i - 1];
    for(int i = 1; i <= n; i++) rk[i] = sum[str[i]];
    int j = 1;while(SA(j)) j <<= 1;
    for(int i = 1; i <= n; i++) sa[rk[i]] = i;
    for(int i = 1, k = 0; i < n; i++) {
        k = max(k - 1, 0);
        while(i + k <= n && sa[rk[i] - 1] + k <= n && str[i + k] == str[sa[rk[i]- 1] + k]) k++;
        hgt[rk[i]] = k;
    }
}
}
bool f2;
inline void upd(int &p, int l, int r, int x) {
    if(!p) p = ++idx;
    if(l == r) return ;
    if(mid >= x) upd(ls, l, mid, x);
    else upd(rs, mid + 1, r, x);
}
inline int find_nxt(int p, int l, int r, int x) {
    if(!p || r < x) return -1;
    if(l == r) return l;
    int ret = find_nxt(ls, l, mid, x);
    return ~ret ? ret : find_nxt(rs, mid + 1, r, x);
}
inline int find_prv(int p, int l, int r, int x) {
    if(!p || l > x) return -1;
    if(l == r) return l;
    int ret = find_prv(rs, mid + 1, r, x);
    return ~ret ? ret : find_nxt(ls, l, mid, x);
}
inline int Merge(int x, int y) {
    if(!x || !y) return x | y;
    tr[x].lc = Merge(tr[x].lc, tr[y].lc);
    tr[x].rc = Merge(tr[x].rc, tr[y].rc);
    return x;
}
int solve(int K, string S) {
    k = K;
    n = S.size();
    for(int i = 1; i <= n; i++) str[i] = S[i - 1];
    for(int i = 1; i <= n; i++) {
        ps[i] = sam.ins(str[i] - 'a', ps[i - 1]);
    }
    for(int i = 1; i <= sam.idx; i++) G[sam.fa[i]].emplace_back(i);
    for(int i = 1; i <= n; i++) {
        ps[i] = sam.nxt[ps[i - 1]][str[i] - 'a'];
    }
    B = min(k, (int)sqrt(n * 12));
    SA::init();
    for(int i = 1; i <= sam.idx; i++) vec[sam.len[i]].emplace_back(i);
    if(k == 1) {
        return n;
    }
    for(int i = 1; i <= B; i++) {
        static int idx, bel[N], val[N];idx = 0;
        for(int j = 1; j <= n; j++) {
            if(hgt[j] < i) bel[sa[j]] = ++idx, val[idx] = 0;
            else bel[sa[j]] = bel[sa[j - 1]];
        }
        for(int j = 1; j <= n - i + 1; j++) {
            if(j >= i) val[bel[j - i]] = dp[j - i];
            dp[j] = val[bel[j]] + 1;
            chkmax(ans, dp[j] * (i - 1));
        }
    }
    cerr << 1000.0 * clock() / CLOCKS_PER_SEC << "ms\n";
    for(int i = 1; i <= n; i++) rpos[ps[i]] = i;
    int ct = 0;
    for(int i = n; i > B; i--) {
        for(int o : vec[i]) {
            vis[o] = true;
            if(rpos[o]) {
                upd(rt[o], 1, n, rpos[o]);
            }
            for(int oo : G[o]) {
                vis[oo] = false;
                rt[o] = Merge(rt[o], rt[oo]);
                for(int p : id[oo]) bl[p] = 0, Id[p] = 0;
                id[oo].clear();
            }
            for(int j = find_nxt(rt[o], 1, n, 1), jj; j != -1; j = find_nxt(rt[o], 1, n, j + i)) {
                bl[j] = 0, Id[j] = id[o].size(), id[o].emplace_back(j);
            }
            int siz = id[o].size();
            for(int j = 0, jj; j < siz - 1; j++) {
                jj = find_prv(rt[o], 1, n, id[o][j + 1] - 1);
                if(jj > id[o][j]) pq.emplace(jj - id[o][j], id[o][j]);
            }
            chkmax(ct, siz);
        }
        function<void(int, int, int, int)> ext = [&](int u, int j, int x, int y) {
            if(j == id[u].size()) {
                id[u].emplace_back(y), bl[y] = u, Id[y] = (int)id[u].size() - 1, ct = max(ct, (int)id[u].size());
                int jj = find_nxt(rt[u], 1, n, y + i);
                if(~jj) ext(u, j + 1, -1, jj);
                return ;
            }
            bl[x] = Id[x] = 0, bl[y] = u, Id[y] = j, id[u][j] = y;
            int jj = find_nxt(rt[u], 1, n, y + i);
            if(~jj) {
                if(j == id[u].size()) ext(u, j + 1, -1, jj);
                else if(id[u][j + 1] > jj) ext(u, j + 1, id[u][j + 1], jj);
            }
        };
        while(!pq.empty() && pq.top().first == i) {
            auto [v, j] = pq.top(); pq.pop();
            if(!bl[j]) continue ;
            int u = bl[j], x = Id[j];
            if(id[u][x + 1] - id[u][x] <= v) continue ;
            int nw = find_nxt(rt[u], 1, n, j + i);
            if(nw < id[u][x + 1]) {
                ext(u, x + 1, id[u][x + 1], nw);
            }
        }
        if(i <= k) chkmax(ans, (i - 1) * ct);
    }
    cerr << 1000.0 * clock() / CLOCKS_PER_SEC << "ms\n";
    return n - ans;
}
```

这个做法常数太大了容易被卡，我还是说下 $O(n\sqrt n)$ 做法吧。

考虑 $l\le B$ 的时候暴力，是 $O(nB)$ 的。$l\gt B$ 的时候答案不超过 $\frac nB$ 并且单调不增，考虑每次找中点，如果两个端点答案是一样的整段答案就是一样的。这样复杂度就是这个二叉树的节点数量，是 $O(n\cdot \frac nB)$ 的。平衡之后是 $O(n\sqrt n)$。
