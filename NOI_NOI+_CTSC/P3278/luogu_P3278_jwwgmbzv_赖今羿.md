对于这道题，它有四种操作：
- 区间乘
- 区间加
- 区间右移一位，重叠部分系数相加
- 查询（不超过 10 次）

容易发现对于查询，我们暴力遍历一遍就行了，而对前两个操作，可以直接用标记维护。

而对于第三个操作，可以看成在 $l$ 前面插入一个 $0$，再把 $r$ 位置的数加到 $r+1$ 位置，再把 $r$ 位置的数删去。

于是变成了我们平衡树的裸题啦！

代码里用的是超短的 FHQ。

Code(数组写法)：
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 10, p = 20130426;
int n, cnt, rt, b[N], sz[N], ch[N][2];
ll rs, a[N], d[N], m[N];
mt19937 rnd(251);
int New(ll x) { return a[++cnt] = x % p, b[cnt] = rnd(), sz[cnt] = 1, m[cnt] = 1, cnt; }
void up(int u) { sz[u] = sz[ch[u][0]] + sz[ch[u][1]] + 1; }
void Mul(int u, ll x) { (d[u] *= x) %= p, (m[u] *= x) %= p, (a[u] *= x) %= p; }
void Add(int u, ll x) { (d[u] += x) %= p, a[u] += x; }
void down(int u) {
	if (m[u] != 1) Mul(ch[u][0], m[u]), Mul(ch[u][1], m[u]), m[u] = 1;
	if (d[u]) Add(ch[u][0], d[u]), Add(ch[u][1], d[u]), d[u] = 0;
}
void spl(int u, int k, int &x, int &y) {
	if (!u) return x = y = 0, void();
	down(u);
	if (k <= sz[ch[u][0]]) y = u, spl(ch[u][0], k, x, ch[u][0]);
	else x = u, spl(ch[u][1], k - sz[ch[u][0]] - 1, ch[u][1], y);
	up(u);
}
int mer(int x, int y) {
	if (!x || !y) return x | y;
	down(x), down(y);
	if (b[x] < b[y]) return ch[x][1] = mer(ch[x][1], y), up(x), x;
	else return ch[y][0] = mer(x, ch[y][0]), up(y), y;
}
ll q;
void dfs(int u, ll x) {
	if (!u) return;
	down(u), dfs(ch[u][0], x), (rs += a[u] * q % p) %= p, q = q * x % p, dfs(ch[u][1], x);
}
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n + 1; ++i) rt = mer(rt, New(0));
	while (n--) {
		char s[10];
		int l, r, u, v, w, y, z;
		ll x;
		scanf("%s", s);
		if (strlen(s) == 3) scanf("%d%d%lld", &l, &r, &x), ++l, ++r, spl(rt, r, v, w), spl(v, l - 1, u, v), (s[0] == 'm') ? Mul(v, x) : Add(v, x), rt = mer(mer(u, v), w);
		else if (s[0] == 'm') scanf("%d%d", &l, &r), ++l, ++r, spl(rt, r + 1, y, z), spl(y, r, w, y), spl(w, r - 1, v, w), spl(v, l - 1, u, v), a[y] += a[w], rt = mer(mer(mer(mer(u, New(0)), v), y), z);
		else scanf("%lld", &x), rs = 0, q = 1, dfs(rt, x), printf("%lld\n", rs);
	}
}
```

(指针写法)：
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int p = 20130426;
#define M(x, y) (x *= y) %= p
#define A(x, y) (x += y) %= p
mt19937 rnd(251);
struct Node {
	Node *ls, *rs;
	ll a, d, m;
	int sz, b;
	void mul(ll x) { M(d, x), M(m, x), M(a, x); }
	void add(ll x) { A(d, x), A(a, x); }
	void down() {
		if (m != 1) ls->mul(m), rs->mul(m), m = 1;
		if (d) ls->add(d), rs->add(d), d = 0;
	}
	void up() { sz = ls->sz + rs->sz + 1; }
} *null, *rt, *U, *V, *W, *Y, *Z;
Node *New(ll x) { return new Node {null, null, x, 0, 1, 1, (int)rnd()}; }
void spl(Node *p, int k, Node *&x, Node *&y) {
	if (p == null) return x = y = null, void();
	p->down();
	if (k <= p->ls->sz) y = p, spl(p->ls, k, x, p->ls);
	else x = p, spl(p->rs, k - p->ls->sz - 1, p->rs, y);
	p->up();
}
Node *mer(Node *x, Node *y) {
	if (x == null) return y;
	if (y == null) return x;
	if (x->b < y->b) return x->down(), x->rs = mer(x->rs, y), x->up(), x;
	else return y->down(), y->ls = mer(x, y->ls), y->up(), y;
}
ll q, x, rs;
int n, l, r;
char s[10];
void dfs(Node *u) {
	if (u == null) return;
	u->down(), dfs(u->ls), A(rs, u->a * q % p), M(q, x), dfs(u->rs);
}
int main() {
	scanf("%d", &n), null = new Node{null, null, 0, 0, 1, 0, 0}, rt = null;
	for (int i = 1; i <= n + 1; ++i) rt = mer(rt, New(0));
	while (n--) {
		scanf("%s", s);
		if (strlen(s) == 3) scanf("%d%d%lld", &l, &r, &x), ++l, ++r, spl(rt, r, V, W), spl(V, l - 1, U, V), (s[0] == 'm') ? V->mul(x) : V->add(x), rt = mer(mer(U, V), W);
		else if (s[0] == 'm') scanf("%d%d", &l, &r), ++l, ++r, spl(rt, r + 1, Y, Z), spl(Y, r, W, Y), spl(W, r - 1, V, W), spl(V, l - 1, U, V), Y->a += W->a, delete W, rt = mer(mer(mer(mer(U, New(0)), V), Y), Z);
		else scanf("%lld", &x), rs = 0, q = 1, dfs(rt), printf("%lld\n", rs);
	}
}
```
