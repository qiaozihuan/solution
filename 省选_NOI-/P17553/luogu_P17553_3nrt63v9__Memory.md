给一个 $O(n \log^2 n)$ 的树剖线段树做法。

因为很多题解已经告知了大体思路，所以这里就不赘述，带过一下：在第二棵树里 $u$ 到 $v$ 的路径找一个第一个不在第一棵树中 $v$ 的子树中的点，然后我就无端联想到线段树了。

但是因为第一棵树要处理的是一个 dfs 序问题，而第二棵却是树剖状物，如何把它们正确染色并联系起来？

因为，在一个重链上，会有一个时间戳区间，而可以把第一棵树的入序顺序 $in_u$ 在这个重链上出现的最早和最晚的时刻记录下来，这就可以用到线段树了。

```cpp
void build(int k, int l, int r){
    if(l == r){
        int u = id[l];
        t[k].mn = t[k].mx = in[u];
        return; 
    }
    int mid = (l + r) >> 1;
    build(k * 2, l, mid);
    build(k * 2 + 1, mid + 1, r);
    pushup(k);
}
```

接下来，在 $u$ 跳到 $lca$ 的路径上 $dfn_x$ 从大到小，另一边反之，为了防止乱跳导致取到一条边的两个端点与 $u$ 全部异色的情况，我们尽可能往 $dfn$ 大的查，如下：
```cpp
int askr(int k, int l, int r, int l1, int r1, int L, int R){
    if(l1 > r || r1 < l) return -1;
    if(l1 <= l && r1 >= r){
        if(t[k].mx <= R && t[k].mn >= L) return -1; 
    }
    if(l == r) return l;
    int mid = (l + r) >> 1;
    int res = askr(k * 2 + 1, mid + 1, r, l1, r1, L, R);
    if(res != -1) return res;
    else return askr(k * 2, l, mid, l1, r1, L, R);
}
```

这里有一个问题，就是在跳重链的时候，可能是从一个轻边跳上来的，那么跳到链头的父亲且其与起点异色，如果直接查找 $id_{top + 1}$ 就是直接默认了是从重儿子跳下来的，与实际不符，需要特地去记录当前的重链头。从 $lca$ 到 $v$ 的路径与上述是差不多的，就不再说一遍了。总共的时间复杂度就是 $O(n \log^2 n)$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pii pair<int, int>
const int N = 5e5 + 5;
const ll INF = 0x3f3f3f3f3f3f3f3f;

int n, m, T, k;
int in[N], out[N], dfn[N], num1, num2;
int son[N], fa[N], fb[N], top[N], dep[N], siz[N], id[N];

vector<int> g[N], g2[N];
int ans[N], e[N];
int uu[N], vv[N], xx[N], yy[N], c[N];

void dfs0(int u, int f){
    fa[u] = f;
    in[u] = ++num1;
    for(auto v : g[u]){
        if(v == f) continue;
        dfs0(v, u);
    }
    out[u] = num1;
}

void dfs1(int u, int f){
    fb[u] = f;
    dep[u] = dep[f] + 1;
    siz[u] = 1;
    for(auto v : g2[u]){
        if(v == f) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(!son[u] || siz[v] > siz[son[u]]) son[u] = v;
    }
}
void dfs2(int u, int tops){
    dfn[u] = ++num2;
    id[num2] = u;
    top[u] = tops;
    if(!son[u]) return;
    dfs2(son[u], tops);
    for(auto v : g2[u]){
        if(v != son[u] && v != fb[u]) dfs2(v, v);
    }
}
int lca(int x, int y){
    while(top[x] != top[y]){
        if(dep[top[x]] < dep[top[y]]) swap(x, y);
        x = fb[top[x]];
    }
    return dep[x] < dep[y] ? x : y;
}

struct node{
    int mn, mx;
}t[N * 4];

void pushup(int k){
    t[k].mn = min(t[k * 2].mn, t[k * 2 + 1].mn);
    t[k].mx = max(t[k * 2].mx, t[k * 2 + 1].mx);
}
void build(int k, int l, int r){
    if(l == r){
        int u = id[l];
        t[k].mn = t[k].mx = in[u];
        return; 
    }
    int mid = (l + r) >> 1;
    build(k * 2, l, mid);
    build(k * 2 + 1, mid + 1, r);
    pushup(k);
}
int askl(int k, int l, int r, int l1, int r1, int L, int R){
    if(l1 > r || r1 < l) return -1;
    if(l1 <= l && r1 >= r){
        if(t[k].mx <= R && t[k].mn >= L) return -1; 
    }
    if(l == r) return l;
    int mid = (l + r) >> 1;
    int res = askl(k * 2, l, mid, l1, r1, L, R);
    if(res != -1) return res;
    else return askl(k * 2 + 1, mid + 1, r, l1, r1, L, R);
}
int askr(int k, int l, int r, int l1, int r1, int L, int R){
    if(l1 > r || r1 < l) return -1;
    if(l1 <= l && r1 >= r){
        if(t[k].mx <= R && t[k].mn >= L) return -1; 
    }
    if(l == r) return l;
    int mid = (l + r) >> 1;
    int res = askr(k * 2 + 1, mid + 1, r, l1, r1, L, R);
    if(res != -1) return res;
    else return askr(k * 2, l, mid, l1, r1, L, R);
}

int getu(int u, int z, int L, int R){
    while(top[u] != top[z]){
        int t = top[u];
        int res = askr(1, 1, n, dfn[t], dfn[u], L, R);
        if(res != -1) return e[id[res + 1]];

        int p = fb[t];
        if(in[p] < L || in[p] > R) return e[t];
        u = p;
    }
    int res = askr(1, 1, n, dfn[z], dfn[u], L, R);
    if(res != -1) return e[id[res + 1]];
    return -1;
}

int getv(int v, int z, int L, int R){
    vector<pii> ord;
    while(top[v] != top[z]){
        int l1 = dfn[top[v]], r1 = dfn[v];
        ord.push_back({l1, r1});
        v = fb[top[v]];
    }
    if(v != z){
        int l1 = dfn[z] + 1, r1 = dfn[v];
        ord.push_back({l1, r1});
    }
    for(int i = ord.size() - 1; i >= 0; i--){
        int l1 = ord[i].first, r1 = ord[i].second;
        int res = askl(1, 1, n, l1, r1, L, R);
        if(res != -1){
            int pos = e[id[res]];
            return pos;
        }
    }
    return -1;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
                 
    cin >> n;
    for(int i = 1; i < n; i++){
        int u, v;
        cin >> u >> v;
        uu[i] = u, vv[i] = v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs0(1, 0);
    for(int i = 1; i < n; i++){
        if(fa[uu[i]] == vv[i]) c[i] = uu[i];
        else c[i] = vv[i];
    }

    for(int i = 1; i < n; i++){
        int x, y;
        cin >> x >> y;
        xx[i] = x, yy[i] = y;
        g2[x].push_back(y);
        g2[y].push_back(x);
    }
    dfs1(1, 0);
    dfs2(1, 1);
    for(int i = 1; i < n; i++){
        if(fb[xx[i]] == yy[i]) e[xx[i]] = i;
        else e[yy[i]] = i;
    }

    build(1, 1, n);

    for(int i = 1; i < n; i++){
        int u = c[i], v = fa[u];
        int L = in[u], R = out[u];
        int z = lca(u, v);
       // cout << z << endl;
        
        int res = getu(u, z, L, R);
        if(res == -1){
            res = getv(v, z, L, R);
        }
        cout << res << endl;
    }
    return 0;
}
```
::::
