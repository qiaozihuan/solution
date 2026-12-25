先看 $l=1,r=n$ 怎么做，建出一个二分图，每个左点 $i$ 向 $B_i\leq A_j$ 的右点 $j'$ 连边，并且 $i$ 不能连 $i'$。`Yes` 的条件即为存在完美匹配。

这个图有一个很强的性质：若 $A_j>A_i$ 则必然存在 $i\to j'$。

（这里暂时把序列按 $A$ 排序）

使用哈儿定理 $\forall S,|N(S)|\geq |S|$。由于上述性质的存在，考虑钦定 $S$ 中 $A$ 的最小值取到了 $A_i$，那么 $j>i$ 的共 $n-i$ 个 $j'$ 一定会存在于 $N(S)$ 内。那么可以默认 $i+1\sim n$ 都存在于 $S$ 中。

判定条件变为：$\forall i$，$B_i\leq A_{i-1}$（能往前匹配）或 $\exist j>i,B_j\leq A_i$（能被匹配）。即可 $O(n)$ 解决。

回到原问题。考虑对于每个点 $i$（这里不排序了），求出 $L_i$ 表示最大的 $j=L_i\leq i$ 能满足上述判定条件，$R_i$ 同理。

可以用一个区间修改区间 $\max/\min$ 的线段树求出。

那么一个询问不合法当且仅当存在 $L_i<l\leq i\leq r<R_i$，二维数点即可。

复杂度 $O(n\log n)$。

```cpp

#define N 1000010
int n, m, a[N], b[N], l_[N], r_[N], L[N], R[N];
std::function <int(int, int)> F; int epsil;
struct Tree
{
	int lazy, mx;
	void push(int z) { lazy = z; mx = lazy; }
}tr[N << 2];
#define lson k << 1
#define rson k << 1 | 1
#define ls lson, l, mid
#define rs rson, mid + 1, r
#define root 1, 1, n + n
void pushup(int k) { tr[k].mx = F(tr[lson].mx, tr[rson].mx); }

void pushdown(int k) { if(tr[k].lazy) { tr[lson].push(tr[k].lazy), tr[rson].push(tr[k].lazy), tr[k].lazy = 0; } }
void build(int k, int l, int r)
{
	tr[k].lazy = 0; tr[k].mx = epsil;
	if(l == r) return;
	int mid = (l + r) >> 1; build(ls); build(rs);
}
void change(int k, int l, int r, int ql, int qr, int z)
{
	if(ql <= l && r <= qr) return tr[k].push(z);
	int mid = (l + r) >> 1; pushdown(k);
	if(ql <= mid) change(ls, ql, qr, z);
	if(mid < qr)  change(rs, ql, qr, z);
	pushup(k);
}

int query(int k, int l, int r, int ql, int qr)
{
	if(ql <= l && r <= qr) return tr[k].mx;
	int mid = (l + r) >> 1, res = epsil; pushdown(k);
	if(ql <= mid) res = F(res, query(ls, ql, qr));
	if(mid < qr)  res = F(res, query(rs, ql, qr));
	return res;
}

namespace BIT
{
	int tr[N];
	void ins(int x, int z) { for(; x <= n; x += x & (-x)) tr[x] += z; }
	int query(int x) { int res = 0; for(; x; x -= x & (-x)) res += tr[x]; return res; }
} // namespace BIT

std::vector <pii> nvec[N], qvec[N];
int ans[N];

void solve()
{
	n = read();
	for(int i = 1; i <= n; i++) a[i] = read();
	for(int i = 1; i <= n; i++) b[i] = read();
	m = read();
	for(int i = 1; i <= m; i++) l_[i] = read(), r_[i] = read();
	F = [&](int x, int y) -> int { return x < y ? x : y; };
	epsil = n + 1; build(root);
	for(int i = n; i >= 1; i--)
	{
		R[i] = query(root, b[i], a[i]);
		change(root, b[i], a[i], i);
	}
	F = [&](int x, int y) -> int { return x > y ? x : y; };
	epsil = 0; build(root);
	for(int i = 1; i <= n; i++)
	{
		L[i] = query(root, b[i], a[i]);
		change(root, b[i], a[i], i);
	}
	for(int i = 1; i <= n; i++)
	{
		nvec[L[i] + 1].push_back(mkp(i, 1));
		nvec[L[i] + 1].push_back(mkp(R[i], -1));
		nvec[i + 1].push_back(mkp(i, -1));
		nvec[i + 1].push_back(mkp(R[i], 1));
	}
	for(int i = 1; i <= m; i++) qvec[l_[i]].push_back(mkp(r_[i], i));
	for(int i = 1; i <= n; i++)
	{
		for(pii t : nvec[i]) BIT::ins(t.fi, t.se);
		for(pii t : qvec[i])
			ans[t.se] = !BIT::query(t.fi);
	}
	for(int i = 1; i <= m; i++) 
	{
		if(ans[i]) printf("Yes\n");
		else printf("No\n");
	}
}
```
