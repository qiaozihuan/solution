## 思路

不是，真的没人写树上启发式合并吗？

考虑建一个类似“重构树”的东西，对于每一次合并，我们将合并得到的点，向被合并的两点各连一条边。这样子我们可以得到一棵树（准确来说，是二叉树）。

然后考虑题面中这个“合并”的性质，容易发现交换合并顺序不会影响图案以及总代价和。于是可以考虑一些比较一般的做法，比如树上启发式合并。

考虑到树上启发式合并的性质，使得我们只会将一个图案和纯黑矩形合并，所以假如我们维护矩形从中心到外围每一圈为黑色或白色，则可以看成是前缀取反，我们需要维护黑色面积，稍加转换可以看成前缀求和，这个都是可以用线段树维护的。

还需要考虑到我们无法一次性精确求得一次合并的贡献，只能求出若干次合并的和，不过由于交换不会改变总代价和，所以可以用父节点的和减去子节点的和来求出父节点的答案。

清空的话，只需要再取反一次即可。

复杂度稍劣，为 $O(n\log n\log a_i)$。不过可以通过本题。

## 代码

```cpp
#include <bits/stdc++.h>
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
using namespace std;

const int N = 2e5 + 5, V = 1e6 + 5;
int n, a[N];
vector<int> g[N];

struct node{
    long long val, sum;
    bool tag;
} t[V << 2];

void pushdown(int i){
    if(t[i].tag){
        t[ls].tag ^= 1;
        t[rs].tag ^= 1;
        t[ls].val = t[ls].sum - t[ls].val;
        t[rs].val = t[rs].sum - t[rs].val;
        t[i].tag = 0;
    }
}

void pushup(int i){
    t[i].val = t[ls].val + t[rs].val;
    t[i].sum = t[ls].sum + t[rs].sum;
}

void build(int i, int l, int r){
    if(l == r){
        t[i].sum = 1ll * l * l - 1ll * (l - 1) * (l - 1);
        return;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
    pushup(i);
}

void update(int ql, int qr, int i, int l, int r){
    if(ql <= l && r <= qr){
        t[i].tag ^= 1;
        t[i].val = t[i].sum - t[i].val;
        return;
    }
    pushdown(i);
    if(ql <= mid) update(ql, qr, ls, l, mid);
    if(mid < qr) update(ql, qr, rs, mid + 1, r);
    pushup(i);
}

long long query(int ql, int qr, int i, int l, int r){
    if(ql <= l && r <= qr) return t[i].val;
    pushdown(i);
    long long ans = 0;
    if(ql <= mid) ans += query(ql, qr, ls, l, mid);
    if(mid < qr) ans += query(ql, qr, rs, mid + 1, r);
    return ans;
}

int siz[N], son[N], dfn[N], rev[N];
long long ans[N];

void dfs(int u){
    siz[u] = 1;
    dfn[u] = ++dfn[0]; rev[dfn[u]] = u;
    for(int v : g[u]){
        dfs(v);
        siz[u] += siz[v];
        if(siz[v] > siz[son[u]]) son[u] =v;
    }
}

long long solve(int u, bool keep = false){
    // cerr << "IN " << u << '\n';
    long long ytxy = 0, yzy = 0;
    for(int v : g[u]){
        if(v != son[u]) yzy += solve(v);
    }
    if(son[u]) ytxy = solve(son[u], true);
    yzy += ytxy;
    // cerr << "ADD " << u << '\n';
    for(int v : g[u]){
        if(v == son[u]) continue;
        for(int i=0;i<siz[v];i++){
            int j = rev[dfn[v] + i];
            if(siz[j] != 1) continue;
            ytxy += query(1, a[j], 1, 1, (int)(1e6));
            update(1, a[j], 1, 1, (int)(1e6));
        }
    }
    if(siz[u] == 1){
        ytxy += query(1, a[u], 1, 1, (int)(1e6));
        update(1, a[u], 1, 1, (int)(1e6));
    }
    ans[u] = ytxy - yzy;
    if(!keep){
        for(int v : g[u]){
            for(int i=0;i<siz[v];i++){
                int j = rev[dfn[v] + i];
                if(siz[j] != 1) continue;
                update(1, a[j], 1, 1, (int)(1e6));
            }
        }
        if(siz[u] == 1){
            update(1, a[u], 1, 1, (int)(1e6));
        }
    }
    // cerr << "OUT " << u << '\n';
    return ytxy;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n;
    for(int i=1;i<=n;i++) cin >> a[i];
    build(1, 1, (int)(1e6));
    for(int i=1,x,y;i<n;i++){
        cin >> x >> y;
        g[n + i].push_back(x);
        g[n + i].push_back(y);
    }
    dfs((n << 1) - 1);
    solve((n << 1) - 1);
    for(int i=n+1;i<(n << 1);i++) cout << ans[i] << '\n';
    return 0;
}

// Written by xiezheyuan

```
