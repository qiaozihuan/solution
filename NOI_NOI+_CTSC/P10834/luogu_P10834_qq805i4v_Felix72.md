这是一道线段树合并的好题，如果用启发式合并也可以用略低的思维难度通过，但考虑到训练价值问题还是用了线段树合并。

对于线段树的题目，其核心就是信息的结合律以及可快速合并性。我们维护以下信息，以达到上面两个要求：

- 对于一个覆盖范围为 $[l, r]$ 的树点，我们仅考虑这个范围之内的边界线（边界线指图形中黑白交替的部分）
- $data$ 表示最中心的位置是什么颜色；
- $sum$ 表示这个图形**不考虑 $[1, l)$ 范围边界线时**的黑色面积大小；

这些信息可以简单地在合并时维护，但怎样计算答案是一个问题。

不妨考虑在计算大范围时先不管正方形在 $[1, l)$ 范围的边界线，如果多算了就挖去，少算了就加上。这样就可以仅用当前节点的信息求答案了。

我们在合并过程中维护这些东西：

- $nx$ 和 $ny$ 表示节点编号
- 当前考虑的范围
- $ex$ 和 $ey$ 表示若考虑 $[r + 1, \infty)$ 的边界线，当前范围内的图形是否需要反色；
- $opt$ 表示是加上面积还是去掉多算的面积。

这样，我们便在 $O(N \log{M})$ 的时间完成了这道题。

```cpp
/*Good Game, Well Play.*/
#include <bits/stdc++.h>
using namespace std;

const int N = 100010, M = 1000010;
typedef pair < long long, bool > PII;
int n, m, a[N];

int rt[N * 2], idx;
inline long long pw(long long x) {return x * x;}
struct SGT
{
	int ls, rs; bool data;
	long long sum;
	#define ls(x) tree[x].ls
	#define rs(x) tree[x].rs
	#define data(x) tree[x].data
	#define sum(x) tree[x].sum
} tree[M * 20];
inline void pushup(int now, int l, int r)
{
	data(now) = data(ls(now)) ^ data(rs(now));
	if(data(rs(now))) sum(now) = sum(rs(now)) - sum(ls(now));
	else sum(now) = sum(rs(now)) + sum(ls(now));
}
inline void insert(int &now, int l, int r, int pos)
{
	now = ++idx;
	if(l == r) {data(now) = true; sum(now) = pw(pos * 2); return ;}
	int mid = (l + r) >> 1;
	if(pos <= mid) insert(ls(now), l, mid, pos);
	if(mid < pos) insert(rs(now), mid + 1, r, pos);
	pushup(now, l, r);
}
inline PII combine(int &nx, int ny, int l, int r, bool ex, bool ey, bool opt)
{
//	cerr << "Combine " << nx << " " << ny << " " << l << " " << r << " " << ex << " " << ey << " " << data(nx) << " " << data(ny) << " " << opt << '\n';
	long long res = 0; bool flag = false;
	if(!nx && !ny) {return {0, opt};}
	else if(!nx || !ny)
	{
		if(!nx) swap(nx, ny), swap(ex, ey);
		if(!opt)
		{
			if(ey) res += (ex ? (pw(r * 2) - sum(nx)) : sum(nx));
			if(ey && (ex ^ data(nx))) flag = true;
			else flag = false;
		}
		else
		{
			if(!ey) res -= pw(r * 2);
			else if(!ex) res -= (pw(r * 2) - sum(nx));
			else res -= sum(nx);
			if(!ey || !(ex ^ data(nx))) flag = false;
			else flag = true;
		}
		return {res, flag};
	}
	if(l == r)
	{
		if(!opt)
		{
			if((ex ^ data(nx)) && (ey ^ data(ny))) res += pw(r * 2), flag = true;
			else flag = false;
		}
		else
		{
			if(!(ex ^ data(nx)) || !(ey ^ data(ny))) res -= pw(r * 2), flag = false;
			else flag = true;
		}
		
		data(nx) ^= data(ny); sum(nx) = data(nx) * pw(r * 2);
		return {res, flag};
	}
	int mid = (l + r) >> 1;
	bool lx = (ex ^ data(rs(nx))), ly = (ey ^ data(rs(ny)));
	PII rn = combine(rs(nx), rs(ny), mid + 1, r, ex, ey, opt);
	res += rn.first;
	PII ln = combine(ls(nx), ls(ny), l, mid, lx, ly, rn.second);
	res += ln.first;
	pushup(nx, l, r); return {res, ln.second};
}
inline void output(int now, int l, int r)
{
	if(!now) return ;
	cerr << "output " << now << " " << l << " " << r << " " << data(now) << " " << sum(now) << '\n';
	if(l == r) return ; int mid = (l + r) >> 1;
	output(ls(now), l, mid); output(rs(now), mid + 1, r);
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> a[i], m = max(m, a[i] / 2);
	for(int i = 1; i <= n; ++i) insert(rt[i], 1, m, a[i] / 2);
	for(int i = 1; i < n; ++i)
	{
		int x, y; cin >> x >> y;
		cout << combine(rt[x], rt[y], 1, m, 0, 0, 0).first << '\n';
		rt[n + i] = rt[x];
//		output(rt[n + i], 1, m);
	}
	return 0;
}
/*
2
8 6
1 2
*/
```
