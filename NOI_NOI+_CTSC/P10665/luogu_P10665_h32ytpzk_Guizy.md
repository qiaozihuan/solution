很厉害的转化！

这题就是给你一个网格图然后不断删边，问你每次删完边之后边的两个端点还是否在一个连通块内。强制在线。

考虑离线怎么做。就是时间倒流，然后把删边变成加边。考虑强制在线之后怎么将删边变成加边。

我们只要把网格图画出来，就发现删边等于合并两个格点（可以自己画一下）。

如果现在要合并的两个格点（这是好求的）已经连通，那使它们连通的这条路径必然会让现在这条边的两个端点分开。

所以就转化成了一个简单的并查集问题了。实现的好的话代码很短。

对了，还要维护一个虚拟格点，代表网格图外部，实现的时候我记为了格点 $0$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define r(x) for (int i = 1; i <= x; i++)
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define reb(i, a, b) for (int i = a; i >= b; i--)
using namespace std;

const int N = 5e6 + 50, M = 550;
int r, n, fa[N], x, y, xx, yy;
char ch;

void usful() 
{
	cin >> x >> y >> ch; 
	if (ch == 'N') xx = x, yy = y + 1;
	else xx = x + 1, yy = y;
}
void usless() { int k; cin >> k >> k >> ch; }
int refl(int x, int y) {
	if (x < 1 || y < 1 || x >= r || y >= r)
		return 0; return (x - 1) * (r - 1) + y;
}
int fd(int x) 
{
	if (x == fa[x]) return x;
	return fa[x] = fd(fa[x]);
}

bool check()
{
	int fa1, fa2;
    if (x > xx) swap(x, xx); 
    if (y < yy) swap(y, yy);
    if (x == xx)
	{
		fa1 = fd(refl(x - 1, y - 1));
		fa2 = fd(refl(xx, yy));
	} 
    else
	{
		fa1 = fd(refl(x, y));
		fa2 = fd(refl(xx - 1, yy - 1));
	}
    if (fa1 != fa2)
    {
    	cout << "TAK\n";
    	return fa[fa1] = fa[fa2], 1;
	}
	return cout << "NIE\n", 0;
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin >> r >> n;
	r(r * r) fa[i] = i;
	rep(i, 1, n)
	{
		if (i == 1)
		{
			usful(), usless();
			continue;
		}
		if (check()) usful(), usless();
		else usless(), usful();
	} check();
	return 0;
}
```
