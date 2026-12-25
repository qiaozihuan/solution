作为模拟赛的 T3，考场上就打了个没分的暴力。

### 题意简述
求一个区间内，最大值为左或右端点，最小值为右或坐端点的区间最大长度是多少。

### 解题思路
我们可以先认为左端点就是最小值，右端点就是最大值，对于左端点是最大值，右端点是最小值的情况，按照左小右大的方法把数组倒过来再跑一边就可以了。

我们先把边离线下来，把询问挂到 $r$ 上，维护最小的左端点。当遇到一个 $l(l\le r)$ 时，它能作为一个合法的左端点，当且仅当 $\min _ {i=l} ^ {r}=a_l$ 和 $\max _ {i=l} ^ {r}a_i=a_r$ 都成立。

那么我们可以想到用单调栈来维护对于右端点 $r$ 的最小的左端点。具体地，我们可以用单调栈扫出最小的满足 $\max ^ {r} _ {i=l}a_i=a_r$ 的值，然后用单调栈维护后缀 $\min$。若数据随机，单调栈的大小期望 $\log n$，这时我们可以暴力取出所有值。又因为有 $l$ 的限制，所以我们可以建一个树状数组来维护以该点为左端点的合法的最大长度，对于从单调栈中取出的值就可以直接在树状数组上更新。最后再按照右端点统计答案即可。

这个做法在本题中没有被卡得太难看，同时证明了数据的随机性。

那么时间复杂度为 $\Theta(n\log^2 n)$。

### 代码部分

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e5 + 5;
int n, q, a[N], s[N], top, l[N], ans[N];
struct Question{int lef, id;};//离线询问。
vector <Question> v[N];
int lowbit (int x){return x & -x;}
struct Bit_Tree//树状数组模板。
{
	int tree[N], f;
	void Clear (){memset (tree, 0, sizeof (tree));}
	void update (int to, int d){for (; to && to <= n; to += f * lowbit (to))tree[to] = max (tree[to], d);}
	int query (int to){int s = 0;for (; to && to <= n; to -= f * lowbit (to))s = max (s, tree[to]);return s;}
}que, con;
void solve ()
{
	top = 0;
	for (int i = 1; i <= n; ++ i)
	{
		while (top && a[s[top]] <= a[i])-- top;
		l[i] = s[top] + 1;//维护最小的左端点。
		s[++ top] = i;
	}
	top = 0;
	for (int i = 1; i <= n; ++ i)
	{
		while (top && a[s[top]] > a[i])
		{
			que.update (s[top], con.query(top) - s[top] + 1);//取出单调栈中的值在树状数组中更新。
			-- top;
		}
		s[++ top] = i;
		int p = lower_bound (s + 1, s + top + 1, l[i]) - s;//找到第一个大于等于右端点的值。
		con.update (p, i); //更新。
		que.update (s[p], i - s[p] + 1);
		for (int j = 0; j < v[i].size (); ++ j)
		{
			Question t = v[i][j];
			int pp = lower_bound (s + 1, s + top + 1, t.lef) - s;
			ans[t.id] = max ({ans[t.id], que.query (t.lef), con.query (pp) - s[pp] + 1});//更新答案。
		}
	}
}
signed main ()
{
	ios::sync_with_stdio (0), cin.tie (0), cout.tie (0);
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i)cin >> a[i];
	for (int i = 1, x, y; i <= q; ++ i)
	{
		cin >> x >> y;
		v[y].push_back (Question{x, i});//离线询问。
	}
	que.f = -1, con.f = 1;
	solve ();
	for (int i = 1; i <= n; ++ i)a[i] *= -1;//反转数组，其实只需要反转大小关系。
	que.Clear ();
	con.Clear ();
	solve ();
	for (int i = 1; i <= q; ++ i)cout << ans[i] << '\n';
	return 0;
}
```
