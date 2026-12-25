![](https://cdn.luogu.com.cn/upload/image_hosting/7mm9ehlr.png)

建立静态 top tree，对于每个 cluster，我们维护如下信息：

- 两个端点之间的带权距离（距离不含上端点）$\text{dist}$；
- 上端点的颜色；
- 若 cluster 中只有一个点还需维护这个点的权值。

同时维护三种标记：

- 上端点颜色是否翻转 $\text{rev}$；
- cluster 中与上端点距离为 $0 / 1$（距离不含上端点）的点的权值的加法标记 $\text{addu}_{0 / 1}$；
- cluster 中打标记时上端点颜色为 $0 / 1$，与下端点距离为 $0 / 1$ 的点的权值的加法标记 $\text{addv}_{0 / 1. 0 / 1}$。

记左儿子为 $l$，右儿子为 $r$，对于 push up：

- 对于一个 rake node：我们用 $\text{dist}(l)$ 来更新当前点的 $\text{dist}$，用左儿子的上端点颜色来更新当前点的上端点的颜色；
- 对于一个 compress node：我们用 $\text{dist}(l) + \text{dist}(r)$ 来更新当前点的 $\text{dist}$，用左儿子的上端点颜色来更新当前点的上端点颜色。

对于 push down：

- 对于一个 rake node：$\text{rev}$ 标记和 $\text{addu}$ 标记可以直接打到两个儿子上；$\text{addv}$ 标记可以直接打到左儿子上，右儿子需要将原本的标记 $\text{addv}_{x, y}$ 变成 $\text{addv}_{x, y - x - \text{dist}(l)}$ 后再打上去；
- 对于一个 compress node：$\text{rev}$ 标记可以直接打到左儿子上；$\text{addu}$ 标记可以直接打到左儿子上，右儿子则需要将标记中的距离减少 $\text{dist}(l)$ 后再打上去；$\text{addv}$ 标记需要先将打标记时上端点颜色修改为右儿子上端点颜色再打到右儿子上去，左儿子需要将标记中的距离减少 $\text{dist}(r)$ 后再打上去。

操作 1 就是先把 top tree 上 $u$ 所在的 cluster 的根链从上到下 push down 一遍，然后将根链中上端点为 $u$ 的儿子打上 $\text{rev}$ 标记。

操作 2 就是先把 top tree 上 $u$ 所在的 cluster 的根链从上到下 push down 一遍，然后从下往上跳，同时维护 $\text{dist}_{0 / 1}$ 表示 $u$ 到当前 cluster 上端点（不含）以及下端点的距离，并打上对应的标记。

操作 3 就是把根链 push down 之后查询一下维护的权值即可。

时间复杂度 $O(n \log n)$。

```cpp
#include <bits/stdc++.h>

using u32 = unsigned;
using i64 = long long;
using u64 = unsigned long long;
using i128 = __int128;
using u128 = unsigned __int128;

namespace fastIO {
  constexpr int LEN = 1 << 20;
  char in[LEN + 1], out[LEN + 1];
  char *pin = in, *pout = out, *ein = in, *eout = out + LEN;

  char gc() { return pin == ein && (ein = (pin = in) + fread(in, 1, LEN, stdin), ein == in) ? EOF : *pin ++; }
  void pc(char c) { pout == eout && (fwrite(out, 1, LEN, stdout), pout = out); (*pout ++) = c; return; }
  struct Flush { ~Flush() { fwrite(out, 1, pout - out, stdout); pout = out; return; } } _flush;

  template<typename T> T read() {
    T x = 0; int f = 1; char ch = gc();
    while (ch < '0' || ch > '9') f = (ch == '-' ? (~f + 1) : f), ch = gc();
    while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
    return x * f;
  }
  void read(char *s) {
    char ch = gc();
    while (ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t') ch = gc();
    while ((ch != EOF) && !(ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t')) *s = ch, s ++, ch = gc();
    *s = '\0'; return;
  }
  void read(std::string& s) {
    char ch = gc();
    while (ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t') ch = gc();
    while ((ch != EOF) && !(ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t')) s.push_back(ch), ch = gc();
		return;
  }
  template<typename T> void read(T &x) { x = read<T>(); return; }
  template<typename T, typename ...Args>
  void read(T &x, Args &...args) { read(x), read(args...); return; }
  template<typename T> void write(T x) {
    static char stk[40]; int tp = 0;
    if (x < 0) pc('-'), x = ~x + 1;
    do stk[tp++] = x % 10 + 48, x /= 10; while (x);
    while (tp --) pc(stk[tp]);
    return;
  }
  void write(char ch) { pc(ch); return; }
  void write(const char *s) {
    while (*s != '\0') pc(*s), s ++;
    return;
  }
  void puts(const char *s) {
    write(s), pc('\n'); return;
  }
  template<typename T, typename ...Args>
  void write(T x, Args ...args) { write(x), write(args...); return; }
} using namespace fastIO;

constexpr int N = 1E6 + 5;

struct node {
	node* fa;
	node* son[2];
	short typ; // 0: rake
	           // 1: compress
	int u, v;
	int siz;
	int dist, au, ans;
	int tu, addu[2], addv[2][2];
} pool[N << 1], *cur = pool, *rot;
int a[N];

node* newNode() {
	cur->fa = nullptr;
	cur->son[0] = cur->son[1] = nullptr;
	cur->typ = -1;
	cur->u = cur->v = -1;
	cur->siz = 1;
	cur->dist = 0;
	cur->au = 0;
	cur->ans = 0;
	cur->addu[0] = cur->addu[1] = 0;
	cur->addv[0][0] = cur->addv[0][1] = cur->addv[1][0] = cur->addv[1][1] = 0;
	return cur ++;
}

void pull(node* u) {
	const auto l = u->son[0];
	const auto r = u->son[1];
	if (u->typ) {
		u->dist = l->dist + r->dist;
		u->au = l->au;
	} else {
		u->dist = l->dist;
		u->au = l->au;
	}
}
void push_tag_tu(node* u, int t) {
	u->tu ^= t;
	u->au ^= t;
}
void push_tag_addu(node* u, int x, int v) {
	u->addu[x] += v;
	if (x == u->dist) {
		u->ans += v;
	}
}
void push_tag_addv(node* u, int o, int x, int v) {
	u->addv[o][x] += v;
	if (x == u->dist) {
		u->ans += v;
	}
}
void push(node* u) {
	const auto l = u->son[0];
	const auto r = u->son[1];
	if (u->typ) {
		push_tag_tu(l, u->tu);
		push_tag_addu(l, 0, u->addu[0]);
		if (l->dist <= 0) {
			push_tag_addu(r, 0 - l->dist, u->addu[0]);
		}
		push_tag_addu(l, 1, u->addu[1]);
		if (l->dist <= 1) {
			push_tag_addu(r, 1 - l->dist, u->addu[1]);
		}
		push_tag_addv(r, r->au, 0, u->addv[0][0] + u->addv[1][0]);
		if (r->dist <= 0) {
			push_tag_addv(l, 0, 0 - r->dist, u->addv[0][0]);
			push_tag_addv(l, 1, 0 - r->dist, u->addv[1][0]);
		}
		push_tag_addv(r, r->au, 1, u->addv[0][1] + u->addv[1][1]);
		if (r->dist <= 1) {
			push_tag_addv(l, 0, 1 - r->dist, u->addv[0][1]);
			push_tag_addv(l, 1, 1 - r->dist, u->addv[1][1]);
		}
		u->tu = 0;
		u->addu[0] = u->addu[1] = 0;
		u->addv[0][0] = u->addv[0][1] = u->addv[1][0] = u->addv[1][1] = 0;
	} else {
		push_tag_tu(l, u->tu);
		push_tag_tu(r, u->tu);
		push_tag_addu(l, 0, u->addu[0]);
		push_tag_addu(r, 0, u->addu[0]);
		push_tag_addu(l, 1, u->addu[1]);
		push_tag_addu(r, 1, u->addu[1]);
		push_tag_addv(l, 0, 0, u->addv[0][0]);
		if (l->dist + 0 <= 0) {
			push_tag_addu(r, 0 - l->dist - 0, u->addv[0][0]);
		}
		push_tag_addv(l, 0, 1, u->addv[0][1]);
		if (l->dist + 0 <= 1) {
			push_tag_addu(r, 1 - l->dist - 0, u->addv[0][1]);
		}
		push_tag_addv(l, 1, 0, u->addv[1][0]);
		if (l->dist + 1 <= 0) {
			push_tag_addu(r, 0 - l->dist - 1, u->addv[1][0]);
		}
		push_tag_addv(l, 1, 1, u->addv[1][1]);
		if (l->dist + 1 <= 1) {
			push_tag_addu(r, 1 - l->dist - 1, u->addv[1][1]);
		}
		u->tu = 0;
		u->addu[0] = u->addu[1] = 0;
		u->addv[0][0] = u->addv[0][1] = u->addv[1][0] = u->addv[1][1] = 0;
	}
}

node* build(int l, int r, int typ, const std::vector<node*>& vs) {
	if (r - l < 1) {
		return nullptr;
	}
	if (r - l == 1) {
		assert(vs[l]);
		return vs[l];
	}
	
	int siz = 0;
	for (int i = l; i < r; i ++) {
		siz += vs[i]->siz;
	}
	int mid = l, s = 0;
	while (mid + 1 < r && s * 2 <= siz) {
		s += vs[mid ++]->siz;
	}
	
	const auto ls = build(l, mid, typ, vs);
	const auto rs = build(mid, r, typ, vs);
	auto u = newNode();
	ls->fa = rs->fa = u;
	u->son[0] = ls;
	u->son[1] = rs;
	u->typ = typ;
	u->siz = ls->siz + rs->siz;
	u->u = ls->u;
	u->v = typ ? rs->v : ls->v;
	pull(u);
	return u;
}

int main() {
#ifdef LOCAL
	freopen("!in.in", "r", stdin);
	freopen("!out.out", "w", stdout);
#endif

	int n, q;
	read(n, q);
	
	std::string s;
	s.reserve(n);
	read(s);
	for (int i = 0; i < n; i ++) {
		a[i] = (s[i] == 'P');
	}
	
	std::vector<int> par(n, -1);
	std::vector<std::vector<int>> adj(n);
	for (int u = 1; u < n; u ++) {
		read(par[u]);
		-- par[u];
		
		adj[par[u]].push_back(u);
	}
	
	std::vector<int> sz(n), son(n, -1);
	std::vector<node*> rt(n), t(n);
	auto dfs0 = [&](auto&& self, int u) -> void {
		sz[u] = 1;
		t[u] = newNode();
		t[u]->u = par[u];
		t[u]->v = u;
		t[u]->au = (par[u] == -1 ? 0 : a[par[u]]);
		t[u]->dist = a[u];
		for (auto v : adj[u]) {
			self(self, v);
			sz[u] += sz[v];
			if (son[u] == -1 || sz[v] > sz[son[u]]) {
				son[u] = v;
			}
		}
	};
	auto dfs1 = [&](auto&& self, int u, int top) -> void {
		if (son[u] != -1) {
			self(self, son[u], u);
		}
		for (auto v : adj[u]) {
			if (v != son[u]) {
				self(self, v, v);
			}
		}
		if (top == u) {
			std::vector<node*> vs;
			vs.push_back(t[u]);
			for (int v = son[u]; v != -1; v = son[v]) {
				std::vector<node*> sons{t[v]};
				sons.reserve(adj[par[v]].size());
				for (auto z : adj[par[v]]) {
					if (z != v) {
						sons.push_back(rt[z]);
					}
				}
				vs.push_back(build(0, sons.size(), 0, sons));
			}
			rt[u] = build(0, vs.size(), 1, vs);
		}
	};
	
	dfs0(dfs0, 0);
	dfs1(dfs1, 0, 0);
	rot = rt[0];
	
	auto push_all = [&](int u) {
		static std::vector<node*> path;
		path.clear();
		node* v = t[u];
		path.clear();
		while (v->fa) {
			path.push_back(v = v->fa);
		}
		for (int i = (int)path.size() - 1; i >= 0; i --) {
			push(path[i]);
		}
	};
	
	while (q --) {
		int opt;
		read(opt);
		
		if (opt == 1) {
			int u;
			read(u);
			-- u;
			
			push_all(u);
			t[u]->dist ^= 1;
			a[u] ^= 1;
			
			node* v = t[u];
			node* z = v->fa;
			while (z) {
				pull(z);
				const auto l = z->son[0];
				const auto r = z->son[1];
				if (l == v && r->u == u) {
					push_tag_tu(r, 1);
				}
				if (r == v && l->u == u) {
					push_tag_tu(l, 1);
				}
				v = z;
				z = z->fa;
			}
		} else if (opt == 2) {
			int u, x;
			read(u, x);
			-- u;
			
			push_all(u);
			node* v = t[u];
			node* z = v->fa;
			
			std::array<int, 2> dist{};
			dist[0] = v->dist;
			dist[1] = v->dist;
			push_tag_addu(v, 1, x);
			while (z && (dist[0] <= 1 || dist[1] <= 1)) {
				if (z->typ) {
					const auto l = z->son[0];
					const auto r = z->son[1];
					if (l == v) {
						if (dist[1] <= 1) {
							push_tag_addu(r, 1 - dist[1], x);
						}
						dist[1] += r->dist;
					}
					if (r == v) {
						if (dist[0] <= 1) {
							push_tag_addv(l, l->au, 1 - dist[0], x);
						}
						dist[0] += l->dist;
					}
				} else {
					const auto l = z->son[0];
					const auto r = z->son[1];
					const int d = (l->u == -1 ? 0 : z->au);
					if (l == v) {
						if (dist[0] + d <= 1) {
							push_tag_addu(r, 1 - dist[0] - d, x);
						}
					}
					if (r == v) {
						if (dist[0] + d <= 1) {
							push_tag_addu(l, 1 - dist[0] - d, x);
						}
						dist[1] = l->dist + d + dist[0];
					}
				}
				v = z;
				z = z->fa;
			}
		} else {
			int u;
			read(u);
			-- u;
			
			push_all(u);
			write(t[u]->ans, '\n');
		}
	}

	return 0;
}
```
