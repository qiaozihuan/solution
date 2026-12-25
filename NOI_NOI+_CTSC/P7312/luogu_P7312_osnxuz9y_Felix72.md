题目可以转化为求被挡住的矩形的编号，剩下的就是变成黄色的矩形。

考虑到前面加入的只会被后面的覆盖，我们先套上 cdq 模板，用一只 log 解决时间先后问题。我们要解决的就是求一个矩形的集合被另一个矩形的集合覆盖的问题。

先想想如果是线段怎么做。两根相交的线段，其左右端点有四种可能的相对位置情况，我们做四次排序，每次排序完维护坐标最值即可。那么既然多了一维，我们可以使用支持区间修改区间查询的数据结构维护最值，比如线段树。对于清空操作，使用懒标记就可以了。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 200010;
int n, tot, signx, signy;
bool is[N];
struct node {int osx, osy, otx, oty, sx, sy, tx, ty, id;} s[N];
struct lsh {int id, opt, num;} org[N];
inline bool cmp(lsh x, lsh y) {return x.num < y.num;}
inline bool cmp2(node x, node y) {return x.sx > y.sx;}
inline bool cmp3(node x, node y) {return x.tx < y.tx;}
inline bool cmp4(node x, node y) {return x.sx < y.sx;}
inline bool cmp5(node x, node y) {return x.tx > y.tx;}
int rt, idx;
struct SGT
{
	int ls, rs;
	int maxni, maxno, minni, minno, tag;
	#define ls(x) tree[x].ls
	#define rs(x) tree[x].rs
	#define maxni(x) tree[x].maxni
	#define maxno(x) tree[x].maxno
	#define minni(x) tree[x].minni
	#define minno(x) tree[x].minno
	#define tag(x) tree[x].tag
}tree[N * 4];
inline void pushdown(int now)
{
	if(tag(now))
	{
		if(ls(now)) tag(ls(now)) = 1, maxni(ls(now)) = maxno(ls(now)) = -2e9, minni(ls(now)) = minno(ls(now)) = 2e9;
		if(rs(now)) tag(rs(now)) = 1, maxni(rs(now)) = maxno(rs(now)) = -2e9, minni(rs(now)) = minno(rs(now)) = 2e9;
		tag(now) = 0;
	}
}
inline void build(int &now, int l, int r)
{
	if(!now) now = ++idx, maxni(now) = maxno(now) = -2e9, minni(now) = minno(now) = 2e9;
	if(l == r) return ;
	int mid = (l + r) >> 1;
	if(l <= mid) build(ls(now), l, mid);
	if(mid < r) build(rs(now), mid + 1, r);
}
inline void insertmax(int now, int l, int r, int L, int R, int num)
{
	maxno(now) = max(maxno(now), num);
	if(L <= l && r <= R) {maxni(now) = max(maxni(now), num); return ;}
	pushdown(now); int mid = (l + r) >> 1;
	if(L <= mid) insertmax(ls(now), l, mid, L, R, num);
	if(mid < R) insertmax(rs(now), mid + 1, r, L, R, num); 
}
inline void insertmin(int now, int l, int r, int L, int R, int num)
{
	minno(now) = min(minno(now), num);
	if(L <= l && r <= R) {minni(now) = min(minni(now), num); return ;}
	pushdown(now); int mid = (l + r) >> 1;
	if(L <= mid) insertmin(ls(now), l, mid, L, R, num);
	if(mid < R) insertmin(rs(now), mid + 1, r, L, R, num);
}
inline int askmax(int now, int l, int r, int L, int R)
{
	if(L <= l && r <= R) return max(maxni(now), maxno(now));
	pushdown(now); int mid = (l + r) >> 1, ans = maxni(now);
	if(L <= mid) ans = max(ans, askmax(ls(now), l, mid, L, R));
	if(mid < R) ans = max(ans, askmax(rs(now), mid + 1, r, L, R));
	return ans;
}
inline int askmin(int now, int l, int r, int L, int R)
{
	if(L <= l && r <= R) return min(minni(now), minno(now));
	pushdown(now); int mid = (l + r) >> 1, ans = minni(now);
	if(L <= mid) ans = min(ans, askmin(ls(now), l, mid, L, R));
	if(mid < R) ans = min(ans, askmin(rs(now), mid + 1, r, L, R));
	return ans;
}
inline void refresh()
{
	tag(rt) = 1;
	maxni(rt) = maxno(rt) = -2e9;
	minni(rt) = minno(rt) = 2e9;
}
inline void solve(int l, int r)
{
	if(l == r) return ;
	int mid = (l + r) >> 1;
	if(l <= mid) solve(l, mid), solve(mid + 1, r);
	
	int p1 = l, p2 = mid + 1;
	sort(s + l, s + mid + 1, cmp2);
	sort(s + mid + 1, s + r + 1, cmp2);
	refresh();
	for(int i = l; i <= r; ++i)
	{
		if(p1 == mid + 1 || (p2 <= r && s[p2].sx >= s[p1].sx))
		{
			insertmin(rt, 1, signy - 1, s[p2].sy, s[p2].ty - 1, s[p2].sx);
			++p2;
		}
		else
		{
			int cur = askmin(rt, 1, signy - 1, s[p1].sy, s[p1].ty - 1);
			if(cur < s[p1].tx) is[s[p1].id] = true;
			++p1;
		}
	}
	
	p1 = l, p2 = mid + 1;
	sort(s + l, s + mid + 1, cmp3);
	sort(s + mid + 1, s + r + 1, cmp3);
	refresh();
	for(int i = l; i <= r; ++i)
	{
		if(p1 == mid + 1 || (p2 <= r && s[p2].tx <= s[p1].tx))
		{
			insertmax(rt, 1, signy - 1, s[p2].sy, s[p2].ty - 1, s[p2].tx);
			++p2;
		}
		else
		{
			int cur = askmax(rt, 1, signy - 1, s[p1].sy, s[p1].ty - 1);
			if(cur > s[p1].sx) is[s[p1].id] = true;
			++p1;
		}
	}
	
	p1 = l, p2 = mid + 1;
	sort(s + l, s + mid + 1, cmp4);
	sort(s + mid + 1, s + r + 1, cmp4);
	refresh();
	for(int i = l; i <= r; ++i)
	{
		if(p1 == mid + 1 || (p2 <= r && s[p2].sx <= s[p1].sx))
		{
			insertmax(rt, 1, signy - 1, s[p2].sy, s[p2].ty - 1, s[p2].tx);
			++p2;
		}
		else
		{
			int cur = askmax(rt, 1, signy - 1, s[p1].sy, s[p1].ty - 1);
			if(cur > s[p1].sx) is[s[p1].id] = true;
			++p1;
		}
	}
	
	p1 = l, p2 = mid + 1;
	sort(s + l, s + mid + 1, cmp5);
	sort(s + mid + 1, s + r + 1, cmp5);
	refresh();
	for(int i = l; i <= r; ++i)
	{
		if(p1 == mid + 1 || (p2 <= r && s[p2].tx >= s[p1].tx))
		{
			insertmin(rt, 1, signy - 1, s[p2].sy, s[p2].ty - 1, s[p2].sx);
			++p2;
		}
		else
		{
			int cur = askmin(rt, 1, signy - 1, s[p1].sy, s[p1].ty - 1);
			if(cur < s[p1].tx) is[s[p1].id] = true;
			++p1;
		}
	}
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i)
	{
		cin >> s[i].osx >> s[i].osy >> s[i].otx >> s[i].oty, s[i].id = i;
		s[i].otx += s[i].osx, s[i].oty += s[i].osy;
	}
	
	for(int i = 1; i <= n; ++i)
	{
		org[++tot].id = i, org[tot].opt = 0, org[tot].num = s[i].osx;
		org[++tot].id = i, org[tot].opt = 1, org[tot].num = s[i].otx;
	}
	sort(org + 1, org + tot + 1, cmp);
	for(int i = 1; i <= tot; ++i)
	{
		if(i == 1 || org[i].num > org[i - 1].num) ++signx;
		if(org[i].opt == 0) s[org[i].id].sx = signx;
		else s[org[i].id].tx = signx;
	}
	
	tot = 0;
	for(int i = 1; i <= n; ++i)
	{
		org[++tot].id = i, org[tot].opt = 0, org[tot].num = s[i].osy;
		org[++tot].id = i, org[tot].opt = 1, org[tot].num = s[i].oty;
	}
	sort(org + 1, org + tot + 1, cmp);
	for(int i = 1; i <= tot; ++i)
	{
		if(i == 1 || org[i].num > org[i - 1].num) ++signy;
		if(org[i].opt == 0) s[org[i].id].sy = signy;
		else s[org[i].id].ty = signy;
	}
	
	build(rt, 1, signy - 1);
	solve(1, n);
	
	for(int i = 1; i <= n; ++i)
	{
		if(is[i]) cout << "NE" << '\n';
		else cout << "DA" << '\n';
	}
	return 0;
}
```
