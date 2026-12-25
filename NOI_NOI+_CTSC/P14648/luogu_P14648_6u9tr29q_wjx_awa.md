有点牛逼的题目，来一个符合空间的做法。

我们对于这种前缀可以 TAB 以及往后加字符不难建出来 Trie，我们在这上面考虑 DP。

首先我们不难观察到操作序列一定在 DFS 序来（即到了点 $u$ 一定先走完 $u$ 的子树）。考虑后效性，我们令 $f_u(L)$ 为点 $u$ 的子树内，走完后的点深度为 $L$，其中最小代价。

对于点 $u$（深度为 $D$），假设我们有若干个子树 $v_1,v_2,\dots,v_k$，我们从分支一（以长度 $L_1$ 结尾）到分支二（以字符串 $s$ 开头）的代价为 $|s| + \min(0,1 + L_1 - 2D)$。

所以对于一个分支 $i$，不管它排在哪种位置，只要它不是最后被访问的，就必须要跳出，代价为
$$
b_i = \min_{L \in v_i} (f_i(L) + \min(0,1 + L - 2D))
$$

如果共 $k$ 个分支，我们任选一 $m$ 作为最后访问，那么代价为所有子树内部代价加上除它的跳出代价和。

我们只需要记录所有子树代价总和即可，然后用线段树合并维护。

$$f_{u}(L) = f_{m}(L) + (S - b_m)$$

然后只需要统一二叉 merge 一遍即可。

:::success[]
```cpp
#include<iostream>
#include<string>
#include<algorithm>
#define ll long long
using namespace std;

const int S = 1000005; const ll inf = 1e16;
int head[S],nxt[S],dep[S],ed[S],lf[S],trid,dfn[S],outer[S],DFN;
char e[S]; void predfs(int now){ dfn[now] = ++DFN; for (int v = head[now];v;v = nxt[v]) predfs(v); outer[now] = DFN; }

int n,mxid;
string s[S];
int lvals[S],lcnt;

struct TreeNode{ int ls,rs; ll mnc,pls,tag; int id,pid; } tree[2000005];

int segcnt,stk[2000005],top;
int newnode(){ int u = top ? stk[top--] : ++segcnt; tree[u] = {0,0,inf,inf,0,0,0}; return u; }
void delnode(int u){ stk[++top] = u; }

void addtag(int u, ll v){ if (u){ tree[u].mnc += v; tree[u].pls += v; tree[u].tag += v; } }
void pushdown(int u){ if (tree[u].tag){ addtag(tree[u].ls, tree[u].tag); addtag(tree[u].rs, tree[u].tag); tree[u].tag = 0; } }
void pushup(int u){
    tree[u].mnc = tree[u].pls = inf;
    if (tree[u].ls){
        tree[u].mnc = tree[tree[u].ls].mnc; tree[u].id = tree[tree[u].ls].id;
        tree[u].pls = tree[tree[u].ls].pls; tree[u].pid = tree[tree[u].ls].pid;
    }
    if (tree[u].rs){
        if (tree[tree[u].rs].mnc < tree[u].mnc) tree[u].mnc = tree[tree[u].rs].mnc, tree[u].id = tree[tree[u].rs].id;
        if (tree[tree[u].rs].pls < tree[u].pls) tree[u].pls = tree[tree[u].rs].pls, tree[u].pid = tree[tree[u].rs].pid;
    }
}

int build(int l, int r, int p, int sid, ll inc){
    int u = newnode();
    if (l == r){ tree[u].mnc = inc; tree[u].id = sid; tree[u].pls = inc + lvals[p]; tree[u].pid = sid; return u; }
    int mid = (l + r) >> 1;
    if (p <= mid) tree[u].ls = build(l, mid, p, sid, inc); else tree[u].rs = build(mid + 1, r, p, sid, inc);
    pushup(u); return u;
}

int merge(int u, int v, int l, int r){
    if (!u || !v) return u ? u : v;
    if (l == r){
        if (tree[v].mnc < tree[u].mnc){
            tree[u].mnc = tree[v].mnc; tree[u].id = tree[v].id;
            tree[u].pls = tree[v].pls; tree[u].pid = tree[v].pid;
        }
        delnode(v); return u;
    }
    pushdown(u); pushdown(v); int mid = (l + r) >> 1;
    tree[u].ls = merge(tree[u].ls, tree[v].ls, l, mid);
    tree[u].rs = merge(tree[u].rs, tree[v].rs, mid + 1, r);
    pushup(u); delnode(v); return u;
}

pair<ll,int> qmnc(int u, int l, int r, int ql, int qr){
    if (!u || ql > r || qr < l) return {inf, -1};
    if (ql <= l && r <= qr) return {tree[u].mnc, tree[u].id};
    pushdown(u); int mid = (l + r) >> 1;
    auto L = qmnc(tree[u].ls, l, mid, ql, qr), R = qmnc(tree[u].rs, mid + 1, r, ql, qr);
    return L.first < R.first ? L : R;
}

pair<ll,int> qpls(int u, int l, int r, int ql, int qr){
    if (!u || ql > r || qr < l) return {inf, -1};
    if (ql <= l && r <= qr) return {tree[u].pls, tree[u].pid};
    pushdown(u); int mid = (l + r) >> 1;
    auto L = qpls(tree[u].ls, l, mid, ql, qr), R = qpls(tree[u].rs, mid + 1, r, ql, qr);
    return L.first < R.first ? L : R;
}

int br_head[S],br_nxt[S * 2],br_val[S * 2],bmap[S * 2],br_tot;
inline void add_br(int u, int v){ br_val[++br_tot] = v; br_nxt[br_tot] = br_head[u]; br_head[u] = br_tot; }

int dfs_dp(int now){
    if (ed[now]) add_br(now, -1);
    for (int v = head[now];v;v = nxt[v]) add_br(now, v);
    if (!br_head[now]) return 0;
    
    int rts[30],rcnt = 0;
    for (int i = br_head[now];i;i = br_nxt[i]){
        int v = br_val[i];
        if (v == -1){
            int p = lower_bound(lvals + 1, lvals + 1 + lcnt, dep[now]) - lvals;
            rts[++rcnt] = build(1, mxid, p, ed[now], dep[now]);
        } else rts[++rcnt] = dfs_dp(v);
    }
    if (rcnt == 1) return rts[1];
    ll S_sum = 0,B_fst[30]; int B_snd[30];
    int ridx = upper_bound(lvals + 1, lvals + 1 + lcnt, 2 * dep[now] - 1) - lvals - 1;
    for (int i = 1;i <= rcnt;++i){
        ll b1_fst = inf,b2_fst = inf; int b1_snd = -1,b2_snd = -1;
        if (ridx >= 1){ pair<ll,int> res = qpls(rts[i], 1, mxid, 1, ridx); b1_fst = res.first + 1 - 2 * dep[now]; b1_snd = res.second; }
        if (ridx < mxid){ pair<ll,int> res = qmnc(rts[i], 1, mxid, ridx + 1, mxid); b2_fst = res.first; b2_snd = res.second; }
        if (b1_fst < b2_fst){ B_fst[i] = b1_fst; B_snd[i] = b1_snd; }
        else { B_fst[i] = b2_fst; B_snd[i] = b2_snd; }
        S_sum += B_fst[i];
    }
    
    int rt = 0,idx = 1;
    for (int i = br_head[now];i;i = br_nxt[i],++idx){
        bmap[i] = B_snd[idx];
        addtag(rts[idx], S_sum - B_fst[idx]);
        rt = merge(rt, rts[idx], 1, mxid);
    }
    return rt;
}

int ord[S],ord_cnt;
void get_order(int now, int tid){
    if (now == -1){ ord[++ord_cnt] = tid; return; }
    if (!br_head[now]) return;
    if (!br_nxt[br_head[now]]){ get_order(br_val[br_head[now]], tid); return; }
    
    int m_edge = 0,leaf = lf[tid];
    for (int i = br_head[now];i;i = br_nxt[i]){
        int v = br_val[i];
        if (v == -1){ if (leaf == now) m_edge = i; }
        else if (dfn[v] <= dfn[leaf] && outer[leaf] <= outer[v]) m_edge = i;
    }
    for (int i = br_head[now];i;i = br_nxt[i]) if (i != m_edge) get_order(br_val[i], bmap[i]);
    get_order(br_val[m_edge], tid);
}

signed main(){
	cin.tie(0) -> ios::sync_with_stdio(0);
    cin >> n; trid = 1;
    for (int i = 1;i <= n;++i){ cin >> s[i]; lvals[++lcnt] = s[i].length(); }
    sort(lvals + 1, lvals + 1 + lcnt);
    lcnt = unique(lvals + 1, lvals + 1 + lcnt) - (lvals + 1);
    mxid = lcnt;
    for (int i = 1;i <= n;++i){
        int u = 1;
        for (int j = 0;j < s[i].size();++j){
            char c = s[i][j];
            int v = head[u],pre = 0;
            while (v && e[v] != c){ pre = v; v = nxt[v]; }
            if (!v){
                v = ++trid; e[v] = c; dep[v] = dep[u] + 1;
                if (pre) nxt[pre] = v; else head[u] = v;
            }
            u = v;
        }
        ed[u] = i; lf[i] = u;
    }
    predfs(1);
    int frt = dfs_dp(1);
    int best_tid = qmnc(frt, 1, mxid, 1, mxid).second;
    get_order(1, best_tid);
    string ans = "";
    for (int i = 1;i <= n;++i){
        if (i == 1) ans += s[ord[i]];
        else {
            string &p = s[ord[i-1]], &c = s[ord[i]];
            int lca = 0; while (lca < p.size() && lca < c.size() && p[lca] == c[lca]) ++lca;
            if (1 + (p.size() - lca) + (c.size() - lca) < c.size()){
                ans += 'T';
                for (int j = 1;j <= p.size() - lca;++j) ans += 'B';
                for (int j = lca;j < c.size();++j) ans += c[j];
            } else ans += c;
        }
        ans += 'E';
    }
    cout << ans.length() << "\n" << ans << "\n";
    return 0;
}
```
:::
