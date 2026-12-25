初始 $[1, n]$ 上 Alice 在 Bob 的左边，Alice 可以任意向右走，Bob 可以任意向左走。给定 $m$ 个“通道” $(x, y)$ 表示可以直接从 $x$ 跳到 $y$。要求任意时刻 Alice 都在 Bob 的左边。

$q$ 次查询，每次给定 $a, b, c, d$，问 Alice 从 $a$ 开始最终走到 $c$，Bob 从 $b$ 开始最终走到 $d$，是否可行。

---

称一个区间 $[l, r]$ 不合法，当且仅当 Alice 在 $l$、Bob 在 $r$ 时，无法走出这个区间。因此一个不合法的区间一定有 $l \lt r$。

若存在 $L \in [c + 1, a], R \in [b, n]$ 使得 $[L, R]$ 不合法，那么 Alice 一定走不到终点；同理，若存在 $L \in [1, a], R \in [b, d - 1]$ 使得 $[L, R]$ 不合法，那么 Bob 一定走不到终点；排除掉前面的两种情况后，因为能不断从 $[a, b]$ 向外扩展区间，一定可以走到 $[c, d]$。

两种情况是本质相同的，所以这里只讨论 Alice 的情况。

对于每一对 $(x, y)$，都会产生一些合法区间：

- $x \gt y$，向左跳。此时 $l \in [y + 1, x], r \in [x + 1, n]$ 的区间是合法的。注意 $r$ 不能取到 $x$ ，因为如果 Bob 站在 $x$，Alice 就无法到达 $x$ 从而跳到 $y$。
- $x \lt y$，向右跳。此时 $l \in [1, x - 1], r \in [x, y - 1]$ 的区间是合法的。

那么对于每个 $l$，我们需要求到最大非法 $r$（设为 $mx_r$），而其不合法区间就是没被上述覆盖到的 $r$，用扫描线+线段树实现即可。

对于每个询问，如果 $\max_{r = c + 1}^a mx_r \ge b$ 说明存在不合法区间，输出 `NO`。这个求区间最值的过程可以用 ST 表实现。

时间复杂度 $\mathcal{O}(n \log n + q)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T> inline void read(T &x){
	T s = 0; int st = 1; char c = getchar();
	while(c < '0' || c > '9') (c == '-') && (st = -1), c = getchar();
	while(c >= '0' && c <= '9') s = (s << 3) + (s << 1) + (c ^ 48), c = getchar();
	x = s * st;
}
template<typename T, typename... Args> inline void read(T &x, Args &...args){
	read(x), read(args...);
}
template<typename T> inline void write(T x){
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
#define PII pair<int, int> 
const int N = 2e5 + 5;
int tree[N << 2], lz[N << 2];
vector<PII> add[N], del[N];
int n, X[N], Y[N];
int mn[19][N], mx[19][N];
inline void Pushdown(int rt){
	if(lz[rt]){
		tree[rt << 1] += lz[rt];
		tree[rt << 1 | 1] += lz[rt];
		lz[rt << 1] += lz[rt];
		lz[rt << 1 | 1] += lz[rt];
		lz[rt] = 0;
	}
}
void Update(int L, int R, int C, int rt, int l, int r){
	if(L > R) return;
	if(L <= l && r <= R){
		tree[rt] += C;
		lz[rt] += C;
		return;
	}
	Pushdown(rt);
	int mid = l + r >> 1;
	if(L <= mid) Update(L, R, C, rt << 1, l, mid);
	if(mid < R) Update(L, R, C, rt << 1 | 1, mid + 1, r);
	tree[rt] = min(tree[rt << 1], tree[rt << 1 | 1]);
}
int Qmax(int L, int R, int rt, int l, int r){
	if(tree[rt] > 0) return 0;
	if(l == r) return l;
	Pushdown(rt);
	int mid = l + r >> 1, Ans = 0;
	if(mid < R) Ans = Qmax(L, R, rt << 1 | 1, mid + 1, r);
	if(Ans == 0 && L <= mid) Ans = Qmax(L, R, rt << 1, l, mid);
	return Ans;
}
int Qmin(int L, int R, int rt, int l, int r){
	if(tree[rt] > 0) return n + 1;
	if(l == r) return l;
	Pushdown(rt);
	int mid = l + r >> 1, Ans = n + 1;
	if(L <= mid) Ans = Qmin(L, R, rt << 1, l, mid);
	if(Ans == n + 1 && mid < R) Ans = Qmin(L, R, rt << 1 | 1, mid + 1, r);
	return Ans;
}
inline int qmin(int l, int r){
	if(l > r) return n + 1;
	int k = __lg(r - l + 1);
	return min(mn[k][l], mn[k][r - (1 << k) + 1]);
}
inline int qmax(int l, int r){
	if(l > r) return 0;
	int k = __lg(r - l + 1);
	return max(mx[k][l], mx[k][r - (1 << k) + 1]);
}
int main(){
//	freopen("acrobatics.in", "r", stdin);
//	freopen("acrobatics.out", "w", stdout);
//	freopen("100.in", "r", stdin);
//	freopen("mine.out", "w", stdout);
	int m, Q;
	read(n, m);
	for(int i = 1; i <= m; ++i){
		int x, y;
		read(x, y);
		if(x < y) add[1].emplace_back(x, y - 1), del[x].emplace_back(x, y - 1); 
		else add[y + 1].emplace_back(x + 1, n), del[x + 1].emplace_back(x + 1, n);
		X[i] = x, Y[i] = y;
	} 
	for(int i = 1; i <= n + 1; ++i){
		for(auto j : del[i]) Update(j.first, j.second, -1, 1, 1, n);
		for(auto j : add[i]) Update(j.first, j.second, 1, 1, 1, n);
		mx[0][i] = Qmax(i, n, 1, 1, n); //每个l的最大非法r 
	}
	for(int i = 1; i <= n; ++i) add[i].clear(), del[i].clear();
	for(int i = 1; i <= m; ++i){
		int x = X[i], y = Y[i];
		if(x < y) add[x].emplace_back(1, x - 1), del[y].emplace_back(1, x - 1);
		else add[x + 1].emplace_back(y + 1, x);
	}
	for(int i = 1; i <= n; ++i){
		for(auto j : del[i]) Update(j.first, j.second, -1, 1, 1, n);
		for(auto j : add[i]) Update(j.first, j.second, 1, 1, 1, n);
		mn[0][i] = Qmin(1, i, 1, 1, n); //每个r的最小非法l
	}
	for(int i = 1; i <= 18; ++i){
		for(int j = 1; j + (1 << i) - 1 <= n; ++j){
			mx[i][j] = max(mx[i - 1][j], mx[i - 1][j + (1 << i - 1)]);
			mn[i][j] = min(mn[i - 1][j], mn[i - 1][j + (1 << i - 1)]);
		}
	}
	read(Q);
	while(Q--){
		int a, b, c, d;
		read(a, b, c, d);
		if(qmax(c + 1, a) >= b || qmin(b, d - 1) <= a) puts("NO");
		else puts("YES"); 
	}
	return 0;
}
```
::::
