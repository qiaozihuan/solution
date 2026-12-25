简单题。

你发现他每次操作完之后直接进行推平，不难想到用珂朵莉树维护。他这个贡献方式就是偏序问题，我们直接考虑把他树剖一下放到 DFS 序上，然后维护树状数组直接做就好了。

从一个点到根最多有 $O(\log n)$ 个重链，然后 ODT 均摊一下就能发现时间复杂度 $O(n \log^2 n)$ 了。

注意悬垂引用以及迭代器失效的问题。

```cpp
const int N = 1e5 + 20;
int n, a[N], tmp[N], u[N], v[N]; 
vector<int> G[N];
int top[N], dfn[N], fa[N], dep[N], cnt, siz[N], son[N], idfn[N];
inline void dfs1(int u, int f){
    fa[u] = f; 
    dep[u] = dep[f] + 1;
    siz[u] = 1;
    for(auto v : G[u]){
        if(v != f){
            dfs1(v, u); 
            siz[u] += siz[v];
            if(siz[v] > siz[son[u]]) son[u] = v;
        }
    }
}
inline void dfs2(int u, int tp){
    top[u] = tp, dfn[u] = ++cnt, idfn[cnt] = u;
    if(son[u]) dfs2(son[u], tp);
    for(auto v : G[u]) if(v != fa[u] && v != son[u]) dfs2(v, v);
}
// Chtholly
struct node{
    int l, r; 
    mutable int v;
    node(const int &il, const int &ir, const int &iv) : l(il), r(ir), v(iv) {}
    bool operator < (const node &o) const { return l < o.l;}
};
set<node> odt;
auto split(int x){
    auto it = odt.lower_bound(node(x, 0, 0));
    if (it != odt.end() && it->l == x) return it;
    --it;
    int l = it->l, r = it->r, v = it->v;
    odt.erase(it);
    odt.insert(node(l, x - 1, v));
    return odt.insert(node(x, r, v)).first;
}
void assign(int l, int r, int v){
    auto itr = split(r + 1), itl = split(l);
    odt.erase(itl, itr);
    odt.insert(node(l, r, v));
}
// lowbit_tree
int c[N];
#define lowbit(x) (x & (-x))
void add(int x, int y){ for(; x < N; x += lowbit(x)) c[x] += y;}
int qry(int x){ int res = 0; for(; x; x -= lowbit(x)) res += c[x]; return res;}
void reset(int x){ for(; x < N; x += lowbit(x)) c[x] = 0;}
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("data.in","r",stdin);
        freopen("data.out","w",stdout);
    #endif
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n; for(int i = 1; i <= n; ++i) cin >> a[i], tmp[i] = a[i];
    sort(tmp + 1, tmp + 1 + n); int len = unique(tmp + 1, tmp + 1 + n) - tmp - 1;
    for(int i = 1; i <= n; ++i) a[i] = lower_bound(tmp + 1, tmp + 1 + len, a[i]) - tmp; 
    for(int i = 1; i <= n - 1; ++i) cin >> u[i] >> v[i], G[u[i]].push_back(v[i]), G[v[i]].push_back(u[i]);
    dfs1(1, 0), dfs2(1, 1);
    for(int i = 1; i <= n; ++i) odt.insert(node(dfn[i], dfn[i], a[idfn[dfn[i]]]));
    vector<int> sta; 
    for(int i = 1; i <= n - 1; ++i){
        sta.clear();
        int U = u[i], V = v[i], ans = 0;
        while(1){
            auto gunmu = split(dfn[top[U]]);
            auto ed = split(dfn[U] + 1);
            auto bg = odt.lower_bound(node(dfn[top[U]], 0, 0));
            vector<pii> vec; 
            for(auto it = bg; it != ed; it++){
                vec.push_back(mp(it->v, (it->r - it->l + 1)));
                sta.push_back(it->v);
                if(it->r - it->l + 1 <= 0){
                    cerr << "!!! " << it->l << ' ' << it->r << '\n' ;                   
                    exit(0);
                } 
            }
            for(int i = vec.size() - 1; i >= 0; --i){
                ans += qry(vec[i].first - 1) * vec[i].second; 
                add(vec[i].first, vec[i].second);
            }
            assign(dfn[top[U]], dfn[U], a[V]);
            vec.clear();
            if(top[U] == 1) break;
            U = fa[top[U]];       
        }
        for(auto col : sta) reset(col);
        cout << ans << '\n';
    }

    return 0;
}
```
