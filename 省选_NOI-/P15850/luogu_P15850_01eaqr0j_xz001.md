栈 + 哈希，考虑 $lst_i$ 表示 $i$ 往前匹配的第一个，则从 $r$ 开始，如果 $lst_r<l-1$ 则 $r\longleftarrow r-1$，并贡献加一，否则 $r=lst_r$，发现可以离线，按照 $lst_i$ 加入，则变成从 $r$ 到 $l-1$ 的路径和，但由于 $i$ 会现指向 $i-1$，扫描线过程中改成 $lst_i$，所以用 LCT 维护即可，不卡常，非常好。

```cpp
#include <bits/stdc++.h>

#define int long long
#define ls(x) t[x].son[0]
#define rs(x) t[x].son[1]
#define fa(x) t[x].fa

using namespace std;

const int N = 1e6 + 5, base = 1e9 + 7;

int n, q, c[N], lst[N];

unsigned long long h[N], C[N];

struct LCT {
	struct node {
		int son[2], fa, v, sum, f;
	};
	
	node t[N];
	
	bool no_rt (int x) {
		return ls(fa(x)) == x || rs(fa(x)) == x; 
	}
	
	void push_up (int p) {
		t[p].sum = t[ls(p)].sum + t[rs(p)].sum + t[p].v;
		return;
	}
	
	void fz (int p) {
		if (!p) return;
		swap(ls(p), rs(p));
		t[p].f ^= 1;
		return;
	}
	
	void push_down (int p) {
		if (t[p].f) {
			fz(ls(p)), fz(rs(p));
			t[p].f = 0;
		}
		return;
	}
	
	void down (int p) {
		if (no_rt(p)) down(fa(p));
		push_down(p);
		return;
	}
	
	void rotate (int x) {
		int f1 = fa(x);
		int f2 = fa(f1);
		bool is = rs(f1) == x;
		int w = t[x].son[!is];
		if (no_rt(f1)) {
			t[f2].son[rs(f2) == f1] = x;
		}
		t[x].son[!is] = f1;
		t[f1].son[is] = w;
		fa(x) = f2;
		fa(f1) = x;
		if (w) fa(w) = f1;
		push_up(f1);
		push_up(x);
		return;
	}
	
	void splay (int x) {
		down(x);
		while (no_rt(x)) {
			int f1 = fa(x);
			int f2 = fa(f1);
			if (no_rt(f1)) {
				if ((rs(f2) == f1) == (rs(f1) == x)) rotate(f1);
				else rotate(x);
			}
			rotate(x);
		}
		return;
	}
	
	void access (int x) {
		int lst = 0;
		while (x) {
			splay(x);
			rs(x) = lst;
			push_up(x);
			lst = x;
			x = fa(x);
		}
		return;
	}
	
	void updrt (int x) {
		access(x);
		splay(x);
		fz(x);
		return;
	}
	
	void split (int x, int y) {
		updrt(x);
		access(y);
		splay(y);
		return;
	}
	
	void link (int x, int y) {
		updrt(x);
		splay(x);
		fa(x) = y;
		return;
	}
	
	void cut (int x, int y) {
		split(x, y);
		fa(x) = ls(y) = 0;
		push_up(y);
		return;
	}
	
} T; 

struct que {
	int l, r;
}; 

que Q[N];

int res[N];

vector <int> g[N], G[N];

signed main() {
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i ) cin >> c[i];
	stack <int> s;
	C[0] = 1;
	for (int i = 1; i <= n; ++ i ) C[i] = C[i - 1] * base;
	for (int i = 1; i <= n; ++ i ) {
		if (s.size() && s.top() == c[i]) {
			h[i] = h[i - 1] - C[s.size()] * c[i];
			s.pop();
		} else {
			s.push(c[i]);
			h[i] = h[i - 1] + C[s.size()] * c[i];
		}
	}
	unordered_map <unsigned long long, int> at;
	at[0] = 0;
	for (int i = 1; i <= n; ++ i ) {
		if (at.count(h[i])) lst[i] = at[h[i]];
		else lst[i] = -1;
		at[h[i]] = i;
	}
	for (int i = n; i >= 0; -- i ) lst[i + 1] = lst[i] + 1;
	for (int i = 1; i <= q; ++ i ) {
		int l, r;
		cin >> l >> r;
		++ l, ++ r;
		Q[i] = {l, r};
		g[l - 1].push_back(i);
	}
	for (int i = 2; i <= n + 1; ++ i ) G[lst[i]].push_back(i);
	T.t[1].v = T.t[1].sum = 1;
	for (int i = 2; i <= n + 1; ++ i ) {
		T.link(i - 1, i);
		T.splay(i);
		T.t[i].v = 1;
		T.push_up(i);  
	}
	for (int i = n + 1; i >= 1; -- i ) {
		for (int j : G[i]) {
			T.cut(j - 1, j);
			T.link(lst[j], j);//cout << "K" << lst[j] << ' ' << j << endl;
			T.splay(j);
			T.t[j].v = 0;
			T.push_up(j);  
		}
		for (int id : g[i]) {
			int r = Q[id].r;
			T.split(i, r);
			res[id] = T.t[r].sum - 1;
		} 
	}
	for (int i = 1; i <= q; ++ i ) cout << res[i] << '\n';
	
	return 0;
} 
```
