[SF 刺过法参考](https://i0.hdslb.com/bfs/article/7798904b28427576efce9c2ccae78104f167374d.gif@394w_390h.avif)，即纵横和珠峰各跳跃一次。注意这个 $\text{SF}$ 刺型和题目要求中的不一致（镜像了一下）。

考虑对 $\text{Y}$ 轴扫描线，用线段树维护一段数轴，内有扫描线上方的 $\text{L}$ 刺和扫描线下方的 $\text{U}$ 刺。先不考虑 $\text{kid}$ 碰撞体积 $d$ 的限制，则如果这个数轴上有一个 $\text{L}$ 刺在一个 $\text{U}$ 刺的左边，则产生 $1$ 的贡献。

我们的线段树下标对应 $\text{X}$ 轴，因此可以想到在线段树节点内部维护这些东西：

- $cnt_l$ 表示 $\text{L}$ 刺的个数；
- $cnt_u$ 表示 $\text{U}$ 刺的个数；
- $sum$ 表示内部的贡献和。

$\text{pushup}$ 时，$sum[u] = sum[ls] + sum[rs] + cnt_l[ls] \times cnt_u[rs]$。这样我们在没有限制 $d$ 的情况下做完了这道题。

现在考虑 $d$ 的限制，我们可以对每一个 $\text{R}$ 刺 $(x, y)$ 分别询问 $(x, x + d]$ 和 $(x + d, \infin)$ 的 $(cnt_l, cnt_u, sum)$ 三元组，统计时，先加上 $(x, x + d]$ 的 $sum$，再加上 $(x, x + d]$ 的 $cnt_l$ 乘以 $(x + d, \infin)$ 的 $cnt_u$ 就可以了。

```cpp
/* K_crane x N_cat */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 1200010;
int T, Type, n, m, v; long long res;
struct Disc
{
	int num[N], cnt;
	inline void clear() {cnt = 0;}
	inline void insert(int x) {num[++cnt] = x;}
	inline int init()
	{
		sort(num + 1, num + cnt + 1);
		cnt = unique(num + 1, num + cnt + 1) - num - 1;
		return cnt;
	}
	inline int id_to_val(int x) {return num[x];}
	inline int val_to_id(int x)
	{
		int l = 1, r = cnt, ps = 0;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			if(num[mid] <= x) ps = mid, l = mid + 1;
			else r = mid - 1;
		}
		return ps;
	}
}; Disc disc;

struct Data {long long left, up, sum;};
Data operator + (Data u, Data v) {return {u.left + v.left, u.up + v.up, u.sum + v.sum + u.left * v.up};}
int rt, idx;
struct SGT
{
	int ls, rs; Data data;
	#define ls(x) tree[x].ls
	#define rs(x) tree[x].rs
	#define data(x) tree[x].data
} tree[N * 2];
inline void pushup(int now) {data(now) = data(ls(now)) + data(rs(now));}
inline void build(int &now, int l, int r)
{
	now = ++idx; ls(now) = rs(now) = 0; data(now) = {0, 0, 0};
	if(l == r) return ; int mid = (l + r) >> 1;
	build(ls(now), l, mid), build(rs(now), mid + 1, r);
}
inline void update(int now, int l, int r, int pos, int _left, int _up)
{
	if(l == r)
	{
		data(now).left += _left; data(now).up += _up;
		data(now).sum = data(now).left * data(now).up;
		return ;
	}
	int mid = (l + r) >> 1;
	if(pos <= mid) update(ls(now), l, mid, pos, _left, _up);
	else update(rs(now), mid + 1, r, pos, _left, _up);
	pushup(now);
}
inline Data query(int now, int l, int r, int L, int R)
{
	if(L > R) return {0, 0, 0};
	if(L <= l && r <= R) return data(now);
	int mid = (l + r) >> 1;
	if(R <= mid) return query(ls(now), l, mid, L, R);
	else if(mid < L) return query(rs(now), mid + 1, r, L, R);
	else return query(ls(now), l, mid, L, R) + query(rs(now), mid + 1, r, L, R);
}

struct Point {int x, y; char c;} p[N];
inline bool cmp_y(Point u, Point v) {return u.y < v.y;}
inline void sol()
{
	cin >> n >> m;
	disc.clear(); res = 0;
	for(int i = 1; i <= n; ++i)
	{
		cin >> p[i].x >> p[i].y >> p[i].c;
		disc.insert(p[i].x), disc.insert(p[i].x + m);
	}
	v = disc.init();
	sort(p + 1, p + n + 1, cmp_y);
	rt = idx = 0; build(rt, 1, v);
	for(int i = 1; i <= n; ++i) if(p[i].c == 'L') update(rt, 1, v, disc.val_to_id(p[i].x), 1, 0);
	for(int l = 1; l <= n; ++l)
	{
		int r = l; while(r < n && p[r + 1].y == p[r].y) ++r;
		for(int i = l; i <= r; ++i) if(p[i].c == 'L') update(rt, 1, v, disc.val_to_id(p[i].x), -1, 0);
		for(int i = l; i <= r; ++i)
		{
			if(p[i].c == 'R')
			{
				Data dt = query(rt, 1, v, disc.val_to_id(p[i].x) + 1, disc.val_to_id(p[i].x + m));
				Data ex = query(rt, 1, v, disc.val_to_id(p[i].x + m) + 1, v);
				res += dt.sum + dt.left * ex.up;
			}
		}
		for(int i = l; i <= r; ++i) if(p[i].c == 'U') update(rt, 1, v, disc.val_to_id(p[i].x), 0, 1);
		l = r;
	}
	cout << res << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T >> Type;
	while(T--) sol();
	return 0;
}
/*

*/
```
