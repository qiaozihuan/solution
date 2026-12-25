**注意**：本篇题解为 FHQ-LCT

**前置知识 LCT**

不会的转 [P3690 【模板】动态树（LCT）](https://www.luogu.com.cn/problem/P3690)

# 思路
1. 对于无向图的限制 ：“对于任意节点连出去的边中，相同颜色的边不超过两条”，显然可以想到 LCT 。
2. 对于数据范围 $c \le 10$ 显然可以建 10 棵 LCT 维护各个颜色，时间复杂度 $O(N C \log N)$ 可过

### 操作0
将每棵 LCT 中的 $x$ 值全部改为 $y$ 即可
```
if (op == 0) {
	int x, val; cin >> x >> val;
	rep (j, 1, c) T[j].change(x, val);
}
```

### 操作1
1. 判断 $u$ 到 $v$ 的边存在：当连边时，使用 map 直接存储其颜色，可实现直接查询
2. 判断“对于任意节点连出去的边中，相同颜色的边不超过两条”：在连边和切边时加减入度，判断是否 $\ge2$
3. 判断“图中不存在同色的环，同色的环指相同颜色的边构成的环”：即判断 $u$ 与 $v$ 原来是否连通
4. 若可以修改，则切断原来颜色的边，连接当前颜色的边
5. **注意**：若原来边的颜色与当前颜色一致，直接输出 "Success."

```
if (op == 1) {
	int u, v, w; cin >> u >> v >> w;
	w++;
	if (!mp.count(mp(min(u, v), max(u, v)))) cout << "No such edge.\n";
	else if (mp[mp(min(u, v), max(u, v))] == w) cout << "Success.\n";
	else if (T[w].d[u] >= 2 || T[w].d[v] >= 2) cout << "Error 1.\n";
	else {
		if (T[w].root(u) == T[w].root(v)) cout << "Error 2.\n";
		else {
			T[mp[mp(min(u, v), max(u, v))]].cut(u, v);
			mp[mp(min(u, v), max(u, v))] = w;
			T[w].link(u, v);
			cout << "Success.\n";
		}
	}
}
```

### 操作2
简单，不说了

# 代码（FHQ-LCT)
```
#include<bits/stdc++.h>
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define lop(i, a, b) for (int i = (a); i < (b); i++)
#define dwn(i, a, b) for (int i = (a); i >= (b); i--)
#define pr pair<int, int>
#define mp(a, b) make_pair(a, b)
#define pb push_back
#define iosfst ios::sync_with_stdio(false); cin.tie(0), cout.tie(0)
#define File(x) freopen(x".in", "r", stdin), freopen(x".out", "w", stdout)
using namespace std;
namespace An{
const int N = 1e5 + 10;
int n, m, c, k;
map<pr, int> mp;
struct LCT{
	bool fx[N];
	int n, m, top, d[N];
	struct FHQ_Treap{
		int lsn, rsn, sum, pri, tag, fa, key, uni;
	} tr[N];
	void updateroot(int p) {
		tr[p].sum = max(tr[tr[p].lsn].sum, max(tr[tr[p].rsn].sum, tr[p].key));
		if (tr[p].lsn) tr[tr[p].lsn].fa = p;
		if (tr[p].rsn) tr[tr[p].rsn].fa = p;
		return;
	}
	bool isroot(int p) { return (tr[tr[p].fa].lsn != p && tr[tr[p].fa].rsn != p) || !tr[p].fa; }
	void reverse(int p) {
		swap(tr[p].lsn, tr[p].rsn);
		tr[p].tag ^= 1;
		return;
	}
	void pushdown(int p) {
		if (!tr[p].tag) return;
		swap(tr[p].lsn, tr[p].rsn);
		tr[tr[p].lsn].tag ^= 1, tr[tr[p].rsn].tag ^= 1;
		tr[p].tag = 0;
		return; 
	}
	int merge(int L, int R) {
		if (L == 0 || R == 0) return L + R;
		if (tr[L].pri < tr[R].pri) {
			pushdown(L);
			tr[L].rsn = merge(tr[L].rsn, R);
			updateroot(L);
			return L;
		}
		else {
			pushdown(R);
			tr[R].lsn = merge(L, tr[R].lsn);
			updateroot(R);
			return R;
		}
	}
	void split(int p, int &L, int &R){
		if(!top) return pushdown(p), L = p, R = tr[p].rsn, tr[p].rsn = 0, updateroot(p), void();
		bool d = fx[top--];
		d ^= tr[p].tag, pushdown(p);
		if(d) R = p, split(tr[p].lsn, L, tr[p].lsn);
		else L = p,split(tr[p].rsn, tr[p].rsn, R);
		updateroot(p);
		return;
	}
	int findroot(int p) {
		top = 0;
		while (!isroot(p)) fx[++top] = (tr[tr[p].fa].lsn == p), p = tr[p].fa;
		return p;
	}
	int findminn(int p) {
		p = findroot(p), pushdown(p);
		while(tr[p].lsn) p = tr[p].lsn, pushdown(p);
		return p;
	}
	int access(int p) {
		int lst = 0;
		while(p) {
			int L, R;
			split(findroot(p), L, R);
			tr[findminn(lst)].uni = 0;
			lst = merge(L, lst);
			tr[findminn(R)].uni = p;
			p = tr[findminn(lst)].uni;
		}
		return lst;
	}
	int root(int p) { return findminn(access(p)); }
	void changeroot(int p) { tr[access(p)].tag ^= 1; }
	void link(int x, int y) { d[x]++, d[y]++, changeroot(x), tr[x].uni = y; }
	void cut(int x,int y) { d[x]--, d[y]--, changeroot(x), access(y), access(x), tr[y].uni = 0; }
	int query(int x,int y) { return changeroot(x), access(y), tr[findroot(y)].sum; }
	void change(int p, int val) {
		changeroot(p);
		int L, R;
		split(findroot(p), L, R);
		tr[p].key = val, merge(L, R);
		return;
	}
} T[12];
void dream() {
	cin >> n >> m >> c >> k;
	rep (i, 1, n) {
		int x; cin >> x;
		rep (j, 1, c) T[j].tr[i].key = T[j].tr[i].sum = x, T[j].tr[i].pri = rand();
	}
	rep (i, 1, m) {
		int u, v, w; cin >> u >> v >> w;
		w++;
		T[w].link(u, v);
		mp[mp(min(u, v), max(u, v))] = w;
	}
	rep (i, 1, k) {
		int op; cin >> op;
		if (op == 0) {
			int x, val; cin >> x >> val;
			rep (j, 1, c) T[j].change(x, val);
		}
		if (op == 1) {
			int u, v, w; cin >> u >> v >> w;
			w++;
			if (!mp.count(mp(min(u, v), max(u, v)))) cout << "No such edge.\n";
			else if (mp[mp(min(u, v), max(u, v))] == w) cout << "Success.\n";
			else if (T[w].d[u] >= 2 || T[w].d[v] >= 2) cout << "Error 1.\n";
			else {
				if (T[w].root(u) == T[w].root(v)) cout << "Error 2.\n";
				else {
					T[mp[mp(min(u, v), max(u, v))]].cut(u, v);
					mp[mp(min(u, v), max(u, v))] = w;
					T[w].link(u, v);
					cout << "Success.\n";
				}
			}
		}
		if (op == 2) {
			int cc, u, v; cin >> cc >> u >> v;
			cc++;
			if (T[cc].root(u) != T[cc].root(v)) cout << "-1\n";
			else cout << T[cc].query(u, v) << '\n';
		}
	}
	return;
}
}
signed main() {
	srand(time(0));
	iosfst;
    An::dream();
	return 0;
}

```
