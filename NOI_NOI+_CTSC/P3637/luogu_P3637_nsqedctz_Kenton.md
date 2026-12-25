做这道题，应该都会基本的 LCT 了吧。

正常的 LCT 围绕点权开展，但是这道题是边权。

先另开一个东西维护边权，例如用进制压起来扔到 unordered_map 里面。（下文记作 $ dis(x, y) $）

一条路径被拆成两段，边权和就是左段的边权和 + 衔接两段的边权 + 右段的边权和。

pushup 计算边权和，就只需要计算左右子树的边权和，加上当前节点与左右侧的衔接边权即可。

具体地，维护 $ Lnode_u, Rnode_u $ 表示 $ u $ 在 Splay 上的左右两端；$ sum_u $ 为 $ u $ 在 Splay 上的边权和；$ lch_u, rch_u $ 为 $ u $ 在 Splay 上的子树。

若没有左实链，$ Lnode_u \gets u $；否则，$ Lnode_u \gets Lnode_{lch_u} $。

若没有右实链，$ Rnode_u \gets u $；否则，$ Rnode_u \gets Rnode_{rch_u} $。

然后 $ sum_u \gets sum_{lch_u} + dis(Rnode_{lch_u}, u) + dis(u, Lnode_{rch_u}) + sum_{rch_u} $。

注意翻转操作时权值取反，$ Lnode_u, Rnode_u $ 交换。

代码：

```cpp
#include <bits/stdc++.h>
#define ehash(u, v) ((u) * n + (v))
#define int long long
using namespace std;
int n, m, k, q;
int fa[300010], lch[300010], rch[300010], ll[300010], rr[300010], sum[300010], lz_rvs[300010];
unordered_map <int, int> d;

int dis(int u, int v) {
	return d[ehash(u, v)];
}
void set_dis(int u, int v, int w) {
	d[ehash(u, v)] = w;
}

bool is_root(int u) {
    return lch[fa[u]] != u && rch[fa[u]] != u; 
}
void push_up(int u) {
    ll[u] = lch[u] ? ll[lch[u]] : u;
    rr[u] = rch[u] ? rr[rch[u]] : u;
    
    sum[u] = 0;
    if (lch[u]) sum[u] += sum[lch[u]] + dis(rr[lch[u]], u);
    if (rch[u]) sum[u] += sum[rch[u]] + dis(u, ll[rch[u]]); 
}
void reverse(int u) {
    swap(lch[u], rch[u]);
    swap(ll[u], rr[u]);
    sum[u] = -sum[u]; 
    lz_rvs[u] ^= 1;
}
void push_down(int u) {
    if (lz_rvs[u]) {
        if (lch[u]) reverse(lch[u]);
        if (rch[u]) reverse(rch[u]);
        lz_rvs[u] = 0;
    }
}
void rotate(int u) {
    int x = fa[u], y = fa[x], k = rch[x] == u, w = (k ? lch : rch)[u];
    if (!is_root(x)) (rch[y] == x ? rch : lch)[y] = u;
    (k ? lch : rch)[u] = x;
    (k ? rch : lch)[x] = w;
    if (w) fa[w] = x;
    fa[x] = u, fa[u] = y;
    push_up(x);
}
void splay(int u) {
    int x = u;
    stack <int> st;
    st.push(x);
    while (!is_root(x)) st.push(x = fa[x]);
    while (st.size()) {
        push_down(st.top());
        st.pop();
    }
    while (!is_root(u)) {
        x = fa[u];
        int y = fa[x];
        if (!is_root(x)) rotate(((lch[x] == u) ^ (lch[y] == x)) ? u : x);
        rotate(u);
    }
    push_up(u);
}
void access(int u) {
    for (int x = 0; u; u = fa[x = u]) {
        splay(u);
        rch[u] = x;
        push_up(u);
    }
}
void make_root(int u) {
    access(u);
    splay(u);
    reverse(u);
}
int find_root(int u) {
    access(u);
    splay(u);
    while (lch[u]) {
        push_down(u);
        u = lch[u];
    }
    splay(u);
    return u;
}
void split(int u, int v) {
    make_root(u);
    access(v);
    splay(v);
}
void link(int u, int v, int w) {
	set_dis(u, v, w);
	set_dis(v, u, -w);
    make_root(u);
    if (find_root(v) != u) fa[u] = v;
}
void cut(int u, int v) {
    make_root(u);
    if (find_root(v) == u && fa[v] == u && !lch[v]) {
    	set_dis(u, v, 0);
		set_dis(v, u, 0);
        fa[v] = rch[u] = 0;
        push_up(u);
    }
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n >> m >> k >> q;
    while (m--) {
    	int u, v, w;
    	cin >> u >> v >> w;
    	link(v, u, w); // v + w = u
	}
	while (q--) {
		int t;
		cin >> t;
		if (t == 1) {
			int u, v, w;
			cin >> u >> v >> w;
			link(v, u, w); // v + w = u
		} else if (t == 2) {
			int u, v;
			cin >> u >> v;
			cut(u, v);
		} else {
			int u, v, c;
			cin >> u >> v >> c;
			if (find_root(u) != find_root(v)) {
				cout << "-1\n";
				continue;
			}
			split(u, v);
			cout << ((sum[v] + c) % k + k) % k << '\n';
		}
	}
    return 0;
}
```
