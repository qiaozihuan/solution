## 简要题意

给出 $n$ 个模式串 $s_i$ 和一个长度为 $n$ 的序列 $v$。有 $m$ 次询问，每次询问给出一个文本串 $S$ 和一个整数 $k$，定义模式串 $s_i$ 的价值为 $\text{cnt}_i\cdot v_i$，其中 $\text{cnt}_i$ 表示 $s_i$ 在 $S$ 的出现次数。求所有模式串中，第 $k$ 大的价值。

$1\leq n,m\leq 10^5,1\leq v_i\leq 10^3,1\leq \sum |s_i|,\sum |S|\leq 5\times 10^5$。

## 思路

一眼丁真，鉴定为超级无敌原神各种模板互相嵌套的题目。

首先套路地，建出 AC 自动机，对于每次询问，将每个前缀在 AC 自动机上的表示记作一个可重集合 $T$，那么模式串 $s_i$ 的出现次数，就是 AC 自动机上 $s_i$ 的表示 $u_i$，在 fail 树上以 $u_i$ 为根的子树中，$T$ 中的点的数量。那么自然想到对 $T$ 中的所有点建虚树，然后考虑如何回答询问。

kth 是很难做的问题，不妨二分转成求 rank，那么转换为求有多少个 $i$ 满足 $v_i \mathrm{cnt}_i>x$，也就是 $v_i>\lfloor\frac{x}{\text{cnt}_i}\rfloor$，由于虚树上一条树边所代表的原 fail 树上的点，$\text{cnt}_i$ 都相同，因此可以转换为树上链大于一个 $x'$ 的数有多少个的问题，直接树上差分，用可持久化线段树维护即可。

时间复杂度单次询问 $O(|S|\log \text{ans}\log L)$。

## 代码

```cpp
#include <bits/stdc++.h>
using std::cin;

namespace solution {
    using bi = std::basic_string<int>;
    const int L = 5e5 + 5, V = 1000;
    int n, m, root[L], siz[L];
    bi tree[L], vals[L];
    struct ACAM {
        int trie[L][4], fail[L], tot;
        ACAM() : tot(1) { fail[1] = 1; }
        void insert(const std::string& s, int v){
            int p = 1;
            for(char c : s){
                if(!trie[p][c - 'a']) fail[trie[p][c - 'a'] = ++tot] = 1;
                p = trie[p][c - 'a'];
            }
            vals[p] += v;
        }
        void build(){
            std::queue<int> q;
            for(int i=0;i<4;i++) if(trie[1][i]) q.push(trie[1][i]);
            while(!q.empty()){
                int u = q.front(); q.pop();
                for(int i=0;i<4;i++){
                    if(trie[u][i]){
                        fail[trie[u][i]] = trie[fail[u]][i], q.push(trie[u][i]);
                    }
                    else trie[u][i] = trie[fail[u]][i];
                }
            }
            for(int i=2;i<=tot;i++) tree[fail[i]] += i;
        }
    } acam;
    struct FastLCA {
        int dfn[L], dep[L], father[L], lg[L];
        std::pair<int, int> st[25][L];
        void dfs(int u){
            st[0][dfn[u] = ++dfn[0]] = {dep[u], father[u]};
            for(int v : tree[u]) dep[v] = dep[u] + 1, father[v] = u, dfs(v);
        }
        void build(){
            dfs(1); for(int i=2;i<=dfn[0];i++) lg[i] = lg[i >> 1] + 1;
            for(int i=1;i<20;i++) for(int j=1;j<=dfn[0];j++){
                st[i][j] = std::min(st[i - 1][j], st[i - 1][j + (1 << (i - 1))]);
            }
        }
        int operator()(int l, int r){
            if(l == r) return l;
            l = dfn[l], r = dfn[r]; if(l > r) std::swap(l, r);
            l++; int k = lg[r - l + 1];
            return std::min(st[k][l], st[k][r - (1 << k) + 1]).second;
        }
    } lca;
    struct PersistentSGT {
        struct node {
            int l, r, v;
        } t[L * 25]; int tot;
        void update(int p, int v, int& i, int l=1, int r=V){
            t[++tot] = t[i], i = tot, t[i].v += v; if(l == r) return;
            int mid = (l + r) >> 1;
            if(p <= mid) update(p, v, t[i].l, l, mid);
            else update(p, v, t[i].r, mid + 1, r);
        }
        int query(int ql, int qr, int i, int l=1, int r=V){
            if(!i) return 0;
            if(ql <= l && r <= qr) return t[i].v;
            int mid = (l + r) >> 1, res = 0;
            if(ql <= mid) res += query(ql, qr, t[i].l, l, mid);
            if(qr > mid) res += query(ql, qr, t[i].r, mid + 1, r);
            return res;
        }
        int qry(int i, int ql, int qr){
            ql = std::max(ql, 1), qr = std::min(qr, V);
            return ql <= qr ? query(ql, qr, i) : 0;
        }
    } sgt;
    struct VirtualTree {
        bi e[L], nds;
        void build(bi a){
            std::sort(a.begin(), a.end(), [&](int x, int y){ return lca.dfn[x] < lca.dfn[y]; });
            auto b = a;
            for(std::size_t i=1;i<a.size();i++) b += lca(a[i - 1], a[i]);
            std::sort(b.begin(), b.end(), [&](int x, int y){ return lca.dfn[x] < lca.dfn[y]; });
            b.erase(std::unique(b.begin(), b.end()), b.end()), nds = b;
            for(std::size_t i=1;i<b.size();i++){
                int lcat = lca(b[i - 1], b[i]);
                e[lcat] += b[i], nds += lcat;
            }
        }
        void reset(){ for(int i : nds) e[i].clear(); nds.clear(); }
        bi& operator[](int i){ return e[i]; }
    } vit;
    void dfs(int u, int fa){
        root[u] = root[fa];
        for(int v : vals[u])  sgt.update(v, 1, root[u]);
        for(int v : tree[u]) dfs(v, u);
    }
    void dfs1(int u){ for(int v : vit[u]) dfs1(v), siz[u] += siz[v]; }
    void dfs2(int u, int fa, int k, int& ret){
        if(fa && siz[u]){
            int bd = k / siz[u] + 1;
            ret += sgt.qry(root[u], bd, V) - sgt.qry(root[fa], bd, V);
        }
        for(int v : vit[u]) dfs2(v, u, k, ret);
    }
    int check(int k){ int cnt = 0; dfs2(1, 0, k, cnt); return cnt; }
    void solve(){
        cin >> n >> m; std::string s;
        for(int i=1,v;i<=n;i++) cin >> s >> v, acam.insert(s, v);
        acam.build(), lca.build(), dfs(1, 0);
        while(m--){
            int k, cur = 1; cin >> s >> k;
            bi nd = {1};
            for(char ch : s) cur = acam.trie[cur][ch - 'a'], siz[cur]++, nd += cur;
            vit.reset(), vit.build(nd), dfs1(1);
            int L = -1, R = 1e9;
            while(L < R){
                int mid = (L + R + 1) >> 1;
                check(mid) < k ? R = mid - 1 : L = mid;
            }
            std::cout << L + 1 << '\n';
            for(int v : vit.nds) siz[v] = 0;
        }
    }
}

signed main(){
    std::ios::sync_with_stdio(false), cin.tie(nullptr);
    solution::solve();
    return 0;
}

// [P8147.cpp] Think twice, code once.
// Written by xiezheyuan
```
