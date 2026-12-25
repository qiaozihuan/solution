差分好题，虽然只用树状数组就能使实现，但是思维难度不低。

如果把题目中的每个时间点的状态记录下来，我们就会得到一个二维数组。每个询问相当于求一个长为一的矩形的和。对于这个大矩阵，直接维护肯定是不行的，但是我们发现可以离线，再从左往右扫一遍，这样就只用维护当前位置的每个历史版本了。

我们发现，原来每个数组在这个矩阵内产生了一个类似平行四边形的东西。那么我们分直线和斜线分别维护，对离线询问拆成两个离线询问即直线和斜线，就能解决单点查询问题。

那么如何把单点查询变为区间查询？类似区修区查树状数组，我们用整体乘若干倍减去每个点乘下标，求出一个前缀，再用两个前缀差分出所求区间。对于斜线的修改，我们把区间修改换为在差分数组上区间修改，就能做到插入等差数列了。

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) (x & (-x))
using namespace std;
const int N = 200010;
int n, m, a[N], l[N], r[N], sta[N], top;
long long ans[N];
struct BIT
{
	long long c[2][N * 2];
	inline void add(int id, int pos, int num)
	{
		for(int i = pos; i <= n * 2; i += lowbit(i))
			c[id][i] += num;
	}
	inline long long ask(int id, int pos)
	{
		long long ans = 0;
		for(int i = pos; i; i -= lowbit(i)) ans += c[id][i];
		return ans;
	}
	inline void insert(int l, int r, int num)
	{
		add(0, l, num), add(0, r + 1, -num);
		add(1, l, l * num), add(1, r + 1, -num * (r + 1));
	}
	inline long long sum(int l, int r)
	{
		if(l > r) return 0;
		return ((r + 1) * ask(0, r) - ask(1, r)) - (l * ask(0, l - 1) - ask(1, l - 1));
	}
};
BIT T1, T2, T3, T4;
int n1, n2, tot;
struct node {int pos, from, to; long long num;};
node s1[N * 2], s2[N * 2];
struct query {int opt, tim, pos, id;} q[N * 2];
inline bool cmp1(node x, node y) {return x.pos < y.pos;}
inline bool cmp2(query x, query y) {return x.pos < y.pos;}
inline bool cmp3(query x, query y) {return x.pos - x.tim + 1 < y.pos - y.tim + 1;}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; ++i) cin >> a[i], l[i] = 0, r[i] = n + 1;
	for(int i = 1; i <= n; ++i)
	{
		while(top && a[sta[top]] < a[i]) r[sta[top]] = i, --top;
		sta[++top] = i;
	}
	top = 0;
	for(int i = n; i >= 1; --i)
	{
		while(top && a[sta[top]] <= a[i]) l[sta[top]] = i, --top;
		sta[++top] = i;
	}
	for(int i = 1; i <= n; ++i)
	{
		int l1 = n1, l2 = n2;
		int cur = l[i];
		if(!cur) s1[++n1].pos = i, s1[n1].from = 1, s1[n1].to = n + 1, s1[n1].num = a[i];
		else
		{
			if(cur < i - 1) s1[++n1].pos = i, s1[n1].from = 1, s1[n1].to = i - cur - 1, s1[n1].num = a[i];
			s2[++n2].pos = i - (i - cur - 1), s2[n2].from = i - cur, s2[n2].to = min({n + 1, i - cur + r[i] - i - 1}), s2[n2].num = a[i];
		}
		cur = r[i];
		if(cur > i + 1) s2[++n2].pos = i + 1, s2[n2].from = 1, s2[n2].to = cur - i - 1, s2[n2].num = -a[i];
		if(cur != n + 1)
		{
			s1[++n1].num = -a[i];
			s1[n1].pos = cur, s1[n1].from = cur - i;
			if(l[i] == 0) s1[n1].to = n + 1;
			else s1[n1].to = cur - l[i] - 1;
		}
	}
	for(int i = 1; i <= m; ++i)
	{
		int ti, x, y; cin >> ti >> x >> y;
		++ti;
		if(x > 1) q[++tot].opt = -1, q[tot].pos = x - 1, q[tot].tim = ti, q[tot].id = i;
		q[++tot].opt = 1, q[tot].pos = y, q[tot].tim = ti, q[tot].id = i;
	}
	sort(s1 + 1, s1 + n1 + 1, cmp1);
	sort(s2 + 1, s2 + n2 + 1, cmp1);
	sort(q + 1, q + tot + 1, cmp2);
	int at = 1;
	for(int i = 1; i <= tot; ++i)
	{
		while(at <= n1 && s1[at].pos <= q[i].pos)
		{
			T1.insert(s1[at].from, s1[at].to, s1[at].num);
			T2.insert(s1[at].from, s1[at].to, s1[at].num * s1[at].pos);
			++at;
		}
		ans[q[i].id] += q[i].opt * (T1.sum(q[i].tim, q[i].tim) * (q[i].pos + 1) - T2.sum(q[i].tim, q[i].tim));
	}
	sort(q + 1, q + tot + 1, cmp3);
	at = 1;
	for(int i = 1; i <= tot; ++i)
	{
		while(at <= n2 && s2[at].pos <= q[i].pos - q[i].tim + 1)
		{
			T3.insert(s2[at].from, s2[at].to, s2[at].num);
			T4.insert(s2[at].from, s2[at].to, s2[at].num);
			T4.insert(s2[at].from, s2[at].from, s2[at].num * (s2[at].pos + s2[at].from - 2));
			if(s2[at].to + 1 <= n + 1) T4.insert(s2[at].to + 1, s2[at].to + 1, -s2[at].num * (s2[at].to - s2[at].from + 1 + s2[at].pos + s2[at].from - 2));
			++at;
		}
		if(q[i].pos - q[i].tim + 1 >= 1)
			ans[q[i].id] += q[i].opt * (T3.sum(q[i].tim, q[i].tim) * (q[i].pos + 1) - T4.sum(1, q[i].tim));
	}
	for(int i = 1; i <= m; ++i) cout << ans[i] << '\n';
	return 0;
}
```
