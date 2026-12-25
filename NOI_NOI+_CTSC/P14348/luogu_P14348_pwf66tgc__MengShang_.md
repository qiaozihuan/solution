~~瞪了半天发现这不是树而是链。~~

考虑每次从 $A$ 到 $C$ 的最优策略，显然是直接从 $A$ 向 $C$ 走，如果走不了就等待或者用技能直到能走，不会走回头路。

特判 $A=C$。

不妨先令 $A<C$，那么令每条道路的 $l_i\leftarrow l_i-i,r_i\leftarrow r_i-(i+1)$，并相应地改变询问，那么约束就变为一条道路只能在时间 $[l_i,r_i]$ 经过，且经过不需要花费。

一个显然的性质是如果一段区间 $\max\{l_i\}>\min\{r_i\}$，那么使这条路消耗最小的走法是固定的。

对于每个区间，记录一个四元组 $(o,l,r,w)$，$o$ 记录路径是否唯一，如果唯一，那么从时间 $l$ 进入，时间 $r$ 出来的最小代价是 $w$，且对给定的进入时间 $L$ 和离开时间 $R$，最小的消耗必然是先把 $L$ 转成 $l$，$R$ 转成 $r$ 的代价 $+w$；否则只要从时间 $[l,r]$ 进入道路就无代价消耗，其中 $l=\max\{l_i\},r=\min\{r_i\}$。

推一推两个路径的合并，发现有结合律，直接线段树维护。修改是容易的。

注意特判 $n=1$ 的情况，否则在线段树建树的 build 中会陷入死循环。


:::info[Code]
```cpp
const int maxn = 3e5 + 5; const ll inf = 1e18;
int n, q; ll al[maxn], ar[maxn]; 
inline bool chk(ll xl, ll xr, ll yl, ll yr) { return max(xl, yl) <= min(xr, yr); }
inline ll calc(ll x, ll y) { return x > y ? x - y : 0; }
struct Node{ int o; ll il, ir, w; };
inline Node operator + (const Node& x, const Node& y)
{
	Node z;
	if (x.o && y.o) z = {1, x.il, y.ir, x.w + y.w + calc(x.ir, y.il)};
	else if (x.o) 
	{
		if (chk(x.ir, x.ir, y.il, y.ir)) z = {1, x.il, x.ir, x.w};
		else if (x.ir < y.il) z = {1, x.il, y.il, x.w}; 
		else z = {1, x.il, y.ir, x.w + (x.ir - y.ir)};
	}
	else if (y.o)
	{
		if (chk(x.il, x.ir, y.il, y.il)) z = {1, y.il, y.ir, y.w};
		else if (x.ir < y.il) z = {1, x.ir, y.ir, y.w};
		else z = {1, x.il, y.ir, y.w + (x.il - y.il)};
	}
	else 
	{
		if (chk(x.il, x.ir, y.il, y.ir)) z = {0, max(x.il, y.il), min(x.ir, y.ir), 0};
		else if (x.ir < y.il) z = {1, x.ir, y.il, 0};
		else z = {1, x.il, y.ir, (x.il - y.ir)};
	}
	return z;
}

namespace Case1 // A < C, i->i+1
{
#define ls (p << 1)
#define rs (ls | 1)
Node t[maxn << 2];
inline void update(int p) { t[p] = t[ls] + t[rs]; }
inline void build(int p, int l, int r) { if (l == r) return t[p] = {0, al[l] - l, ar[l] - l - 1, 0}, void(); int mid = l + r >> 1; build(ls, l, mid); build(rs, mid + 1, r); update(p); }
inline void modify(int p, int l, int r, int x, ll dl, ll dr) 
{ 
	if (l == r) return t[p] = {0, dl, dr, 0}, void();
	int mid = l + r >> 1; if (mid >= x) modify(ls, l, mid, x, dl, dr); else modify(rs, mid + 1, r, x, dl, dr); update(p);
}
inline Node query(int p, int l, int r, int L, int R)
{
	if (l > R || r < L) return {0, -inf, inf, 0ll}; if (l >= L && r <= R) return t[p]; 
	int mid = l + r >> 1; return query(ls, l, mid, L, R) + query(rs, mid + 1, r, L, R);  
}
void init() { build(1, 1, n - 1); } 
}
namespace Case2 // A > C, i+1->i
{
#define ls (p << 1)
#define rs (ls | 1)
Node t[maxn << 2];
inline void update(int p) { t[p] = t[rs] + t[ls]; }
inline void build(int p, int l, int r) { if (l == r) return t[p] = {0, al[l] - (n - l - 1), ar[l] - (n - l), 0}, void(); int mid = l + r >> 1; build(ls, l, mid); build(rs, mid + 1, r); update(p); }
inline void modify(int p, int l, int r, int x, ll dl, ll dr) 
{ 
	if (l == r) return t[p] = {0, dl, dr, 0}, void();
	int mid = l + r >> 1; if (mid >= x) modify(ls, l, mid, x, dl, dr); else modify(rs, mid + 1, r, x, dl, dr); update(p);
}
inline Node query(int p, int l, int r, int L, int R)
{
	if (l > R || r < L) return {0, -inf, inf, 0ll}; if (l >= L && r <= R) return t[p]; 
	int mid = l + r >> 1; return query(rs, mid + 1, r, L, R) + query(ls, l, mid, L, R);  
}
void init() { build(1, 1, n - 1); }
}

inline ll merge(const ll &x, const Node& y, const ll& z)
{
	if (y.o == 0)
	{
		if (x > y.ir && z > y.ir) return x - y.ir;
		if (x < y.il && z < y.il) return y.il - z;
		return calc(x, z);
	}
	else
	{
		return y.w + calc(x, y.il) + calc(y.ir, z);
	}
}

int main()
{
	read(n, q); rep(i, 1, n - 1) read(al[i], ar[i]);
	if (n > 1) Case1::init(), Case2::init(); 
	rep(i, 1, q)
	{
		int opt; read(opt); 
		if (opt == 1) 
		{ 
			int x; ll y, z; read(x, y, z); 
			Case1::modify(1, 1, n - 1, x, y - x, z - x - 1); 
			Case2::modify(1, 1, n - 1, x, y - (n - x - 1), z - (n - x)); 
		}
		else 
		{
			int a, c; ll b, d; read(a, b, c, d);
			if (a == c) { write(b > d ? b - d : 0); pc(0xa); }
			else if (a < c)
			{
				b = b - a; d = d - c; Node tmp = Case1::query(1, 1, n - 1, a, c - 1);
				ll res = merge(b, tmp, d); write(res); pc(0xa); 
			}
			else 
			{
				b = b - (n - a); d = d - (n - c); Node tmp = Case2::query(1, 1, n - 1, c, a - 1);
				ll res = merge(b, tmp, d); write(res); pc(0xa); 
			}
		}
	}
	return 0; 
}
```
