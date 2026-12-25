这个题如果用最暴力的思想，就是使用 bitset 维护可达性。但是首先注意到区间是连续的，也就是说对于每个点只用记录能到达的最左最右端点；然后再注意到求步数可以倍增，于是这个题就只剩下怎样维护倍增了。

考虑一个点的一次转移，要用当前区间扩展到一个不小于它的区间。由于有对于上车位置的限制，这个区间的每一个点都应该被考虑，而不应只用端点更新。这就涉及到区间查询，要使用数据结构实现。

这里用到的线段树里有两种不下传的标记：一种是记录子树中任何一个点能到达的最大最小值，一种记录所有点共同能到达的最大最小值。询问时，对在区间里的树点统计前者，对祖先统计后者。

求解答案时，使用求树上最近公共祖先的思想，求一个最大临界值，再加上一即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 200010;
typedef pair < int, int > PII;
int n, k, m, q;
struct subway {int a, b;} s[N];
struct SGT
{
	int rt, idx;
	struct SGTnode
	{
		int ls, rs, lsum, rsum, lval, rval;
		#define ls(x) tree[x].ls
		#define rs(x) tree[x].rs
		#define lsum(x) tree[x].lsum
		#define rsum(x) tree[x].rsum
		#define lval(x) tree[x].lval
		#define rval(x) tree[x].rval
	}tree[N];
	inline void pushup(int now)
	{
		lsum(now) = 1e9, rsum(now) = -1e9;
		if(ls(now)) lval(now) = min(lval(now), lval(ls(now))), rval(now) = max(rval(now), rval(ls(now)));
		if(rs(now)) lval(now) = min(lval(now), lval(rs(now))), rval(now) = max(rval(now), rval(rs(now)));
	}
	inline void build(int &now, int l, int r)
	{
		if(!now) now = ++idx;
		lsum(now) = l, rsum(now) = r;
		lval(now) = 1e9, rval(now) = -1e9;
		if(l == r) {lsum(now) = rsum(now) = lval(now) = rval(now) = l; return ;}
		int mid = l + r >> 1;
		if(l <= mid) build(ls(now), l, mid);
		if(mid < r) build(rs(now), mid + 1, r);
	}
	inline void insert(int now, int l, int r, int L, int R, int ln, int rn)
	{
//		cout << l << " " << r << " " << L << " " << R << endl;
		lsum(now) = min(lsum(now), ln);
		rsum(now) = max(rsum(now), rn);
		if(L > R) return ;
		if(L <= l && r <= R) {lval(now) = min(lval(now), ln); rval(now) = max(rval(now), rn); return ;}
		int mid = l + r >> 1;
		if(L <= mid) insert(ls(now), l, mid, L, R, ln, rn);
		if(mid < R) insert(rs(now), mid + 1, r, L, R, ln, rn);
	}
	inline PII ask(int now, int l, int r, int L, int R)
	{
//		cout << now << " " << l << " " << r << " " << L << " " << R << " " << lsum(now) << " " << rsum(now) << endl;
		if(L > R) return {1e9, -1e9};
		if(L <= l && r <= R) return {lsum(now), rsum(now)};
		int mid = l + r >> 1, lans = 1e9, rans = -1e9;
		if(L <= mid)
		{
			PII cur = ask(ls(now), l, mid, L, R);
			lans = min(lans, cur.first);
			rans = max(rans, cur.second);
		}
		if(mid < R)
		{
			PII cur = ask(rs(now), mid + 1, r, L, R);
			lans = min(lans, cur.first);
			rans = max(rans, cur.second);
		}
//		cout << l << " " << r << " " << lans << " " << rans << endl;
		return {min(lval(now), lans), max(rval(now), rans)};
	}
};
SGT T[30];
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> k >> m;
	for(int i = 0; i <= 25; ++i) T[i].build(T[i].rt, 1, n);
	for(int i = 1; i <= m; ++i)
	{
		cin >> s[i].a >> s[i].b;
		if(s[i].a <= s[i].b) T[0].insert(T[0].rt, 1, n, s[i].a, min(s[i].a + k - 1, s[i].b - 1), 1e9, s[i].b);
		else T[0].insert(T[0].rt, 1, n, max(s[i].b + 1, s[i].a - k + 1), s[i].a, s[i].b, -1e9);
	}
//	for(int j = 1; j <= n; ++j)
//		cout << T[0].ask(T[0].rt, 1, n, j, j).first << " " << T[0].ask(T[0].rt, 1, n, j, j).second << endl;
//	system("pause");
	for(int i = 1; i <= 25; ++i)
	{
		for(int j = 1; j <= n; ++j)
		{
			PII now, res;
			now = T[i - 1].ask(T[i - 1].rt, 1, n, j, j);
//			cout << "A " << now.first << " " << now.second << endl;
			res = T[i - 1].ask(T[i - 1].rt, 1, n, now.first, now.second);
//			cout << "B " << res.first << " " << res.second << endl;
			T[i].insert(T[i].rt, 1, n, j, j, res.first, res.second);
		}
	}
	cin >> q;
	for(int i = 1; i <= q; ++i)
	{
		int s, t; cin >> s >> t;
		PII now = T[25].ask(T[25].rt, 1, n, s, s);
		if(!(now.first <= t && t <= now.second))
		{
			cout << -1 << '\n';
			continue;
		}
		int head = s, tail = s, ans = 0;
		for(int i = 25; i >= 0; --i)
		{
			PII cur = T[i].ask(T[i].rt, 1, n, head, tail);
			if(!(cur.first <= t && t <= cur.second))
				head = cur.first, tail = cur.second, ans += (1 << i);
		}
		assert(!(head <= t && t <= tail));
		cout << ans + 1 << '\n';
	}
	return 0;
}
```
