Cool Jazz。

可爱糖糖 Ynoi 简单题。带修本质不同逆序对个数，既然要求本质不同那么不考虑在原序列上维护而是维护值域，用 `set` 可以简单维护出 $i$ 在当前序列中首次出现的位置 $f_i$ 以及最后一次出现的位置 $g_i$。那么两个值 $(x,y)$ 组成一个逆序对仅当 $x<y$ 并且 $f_y < g_x$。每次修改相当于改变 $\mathcal O(1)$ 个 $f_i,g_i$，答案的增量是求出 $f,g$ 的某个前缀或后缀中大于或小于某个数的个数，可以直接树套树，但是本题卡空间所以离线下来做 CDQ 分治即可。

具体地，每次修改维护一个五元组 $(x,y,0/1,t,\pm 1)$ 表示本次把 $x$ 的 $f$ 值或 $g$ 值修改为 $y$，操作时刻是 $t$，并且是删除或加入这个操作的贡献。
- 一个五元组 $(x_0,y_0,0,t_0,k_0)$ 的贡献是 $\displaystyle k_0 \sum_{(x,y,1,t,k)}k[x < x_0 \wedge y > y_0 \wedge t_0 \le t]$；
- 一个五元组 $(x_0,y_0,1,t_0,k_0)$ 的贡献是 $\displaystyle k_0 \sum_{(x,y,0,t,k)}k[x > x_0 \wedge y < y_0 \wedge t_0 \le t]$。

这两个贡献可以用树状数组简单维护，然后做完了。时间复杂度双 $\log$，空间线性。不卡常好耶。

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 1e5 + 10;
int n, Q, A[N], fst[N], lst[N]; set<int> s[N];
LL Ans[N];

struct Info { int x, y; bool tp; int k, t; } opt[N * 8]; int tot;
void upd(int u, int t) {
	int a, b;
	if (s[u].empty()) a = n + 1, b = 0;
	else a = *s[u].begin(), b = *s[u].rbegin();
	if (a != fst[u]) opt[++ tot] = {u, fst[u], 0, -1, t}, opt[++ tot] = {u, fst[u] = a, 0, 1, t};
	if (b != lst[u]) opt[++ tot] = {u, lst[u], 1, -1, t}, opt[++ tot] = {u, lst[u] = b, 1, 1, t};
}

int tr[N], stk[N * 8], tp;
void add(int u, int k) { 
	if (!u) return ;
	stk[++ tp] = u; for (int i = u; i <= n; i += i & -i) tr[i] += k; 
}
int query(int u) { int r = 0; for (int i = u; i > 0; i ^= i & -i) { r += tr[i]; } return r; }
int query(int l, int r) { return query(r) - query(l - 1); }
void clear() {
	for (int i = 1; i <= tp; i ++) for (int j = stk[i]; j <= n; j += j & -j) tr[j] = 0;
	tp = 0; return ;
}
void CDQ(int L, int R) {
	if (L >= R) return ;
	int mid = (L + R) >> 1; CDQ(L, mid); CDQ(mid + 1, R);
	sort(opt + L, opt + mid + 1, [](Info a, Info b) { return a.x < b.x; });
	sort(opt + mid + 1, opt + R + 1, [](Info a, Info b) { return a.x < b.x; });
	for (int i = R, j = mid; i >= mid + 1; i --) if (opt[i].tp) {
		while (j >= L && opt[j].x > opt[i].x) {
			if (!opt[j].tp) add(opt[j].y, opt[j].k);
			j --;
		} Ans[opt[i].t] += opt[i].k * query(1, opt[i].y);
	} clear();
	for (int i = mid + 1, j = L; i <= R; i ++) if (!opt[i].tp) {
		while (j <= mid && opt[j].x < opt[i].x) {
			if (opt[j].tp) add(opt[j].y, opt[j].k);
			j ++;
		} Ans[opt[i].t] += opt[i].k * query(opt[i].y, n);
	} clear();
	return ;
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout); 
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i ++) cin >> A[i], s[A[i]].insert(i);
	for (int i = 1; i <= n; i ++) {
		if (s[i].empty()) fst[i] = n + 1, lst[i] = 0;
		else fst[i] = *s[i].begin(), lst[i] = *s[i].rbegin();
		opt[++ tot] = {i, fst[i], 0, 1, 0}; opt[++ tot] = {i, lst[i], 1, 1, 0};
	}
	cin >> Q;
	for (int i = 1, x, y; i <= Q; i ++) {
		cin >> x >> y; if (A[x] == y) continue;
		s[A[x]].erase(x); upd(A[x], i); s[A[x] = y].insert(x); upd(A[x], i);
	} 
	CDQ(1, tot); cout << Ans[0] << "\n";
	for (int i = 1; i <= Q; i ++) cout << (Ans[i] += Ans[i - 1]) << "\n";
	return 0;
}
```
