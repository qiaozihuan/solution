首先将大直角三角形沿斜线拆分成若干个腰长为 $1$ 梯形，接下来考虑梯形之间的重叠部分，观察到 $n$ 很小，说明对于每层梯形数量很少，于是考虑离散后差分数组去重。

时间复杂度 $O(nm\log{nm})$，瓶颈在于排序。

~~~cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2005;
const int maxm = 1005;

int n, len, ans;

struct node
{
	int d, p, v;
	bool operator<(const node& rhs) const
	{
		return d < rhs.d || d == rhs.d && p < rhs.p;
	}
} a[maxn * maxm * 2]; 

int read()
{
	int res = 0, f = 0, ch = getchar();
	for (; !isdigit(ch); ch = getchar())
		f = (ch == '-');
	for (; isdigit(ch); ch = getchar())
		res = (res << 3) + (res << 1) + (ch & 15);
	return f ? -res : res; 
}

void insert(int d, int l, int r)
{
	a[++len] = (node){ d, l, 1 };
	a[++len] = (node){ d, r + 1, -1 };
} 

int main()
{
	n = read();
	for (int i = 1; i <= n; ++i)
	{
		int x = read(), y = read(), m = read();
		for (int j = 0; j < m; ++j)
			insert(x + y + j, x * 2, (x + j) * 2);
	} 
	sort(a + 1, a + len + 1);
	for (int i = 1, j = 0; i <= len; ++i)
	{
		j += a[i].v;
		if (j > 0)
			ans += a[i + 1].p - a[i].p;
	}
	printf("%.1lf\n", ans / 2.0); 
	return 0;
}
~~~
