## Solution
考虑一个显然的结论：如果拿走了某个方格中的一块三明治，立刻拿走这个方格中剩下的一块一定是最优的。因为如果不拿走剩下的一块，先拿走的一块不能发挥任何作用。

因此针对每个方格，答案就是拿走其中一块三明治所需最少数量 $+1$。

考虑暴力。针对一个方格，钦定一块三明治先拿；则要拿这块三明治必须先拿邻直角边的三明治（因为钦定了邻斜边的三明治后拿），以此类推形成依赖关系：
![](https://cdn.luogu.com.cn/upload/image_hosting/pwg59jwg.png)

如果出现了你依赖我我依赖你的矛盾情况，则无解。

用 dfs 可以模拟依赖关系，然而单次 dfs 最坏达到 $RC$ 量级，枚举每个格子也是 $RC$，$(RC)^2$ 是我们无法接受的，怎么办？

注意到同个行的每个格子中靠左边的三明治总是依赖左侧格子，靠右边的三明治总是依赖右侧格子，这意味着同一行的依赖关系形成了一条链（列同理）。那么同一行中的每一个格子总是需要调用左侧（右侧）的 dfs 函数，我们可以从左往右依次 dfs，每个格子继承上一个格子的状态继续递归。（随后从右往左 dfs，同理）

这样每行只会全局访问 $O(1)$ 次，复杂度是 $O(R^2C)$ 的，可过。
## Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define ppc(a) __builtin_popcount(a)
#define lowbit(a) a&(-a)
#define PII pair<int,int>
#define ull unsigned long long
using namespace std;
const int N = 405,inf = 0x3f3f3f3f3f3f3f3f;
int r,c,vis[N][N],num,ans[N][N];
char mp[N][N];
bool dfs(int x,int y,int tmp)
{
	if (x <= 0 || y <= 0 || x > r || y > c) return 1;
	vis[x][y] = -1;
	if (mp[x][y] == 'N' && tmp == 0)
	{
		int tx = x,ty = y-1;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,0);
			if (!u) return vis[x][y] = -1,0;
		}
		tx = x+1,ty = y;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,mp[tx][ty] == 'N'? 0: 1);
			if (!u) return vis[x][y] = -1,0;
		}
	}
	else if (mp[x][y] == 'N' && tmp == 1)
	{
		int tx = x,ty = y+1;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,1);
			if (!u) return vis[x][y] = -1,0;
		}
		tx = x-1,ty = y;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,mp[tx][ty] == 'N'? 1: 0);
			if (!u) return vis[x][y] = -1,0;
		}
	}
	else if (mp[x][y] == 'Z' && tmp == 0)
	{
		int tx = x,ty = y-1;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,0);
			if (!u) return vis[x][y] = -1,0;
		}
		tx = x-1,ty = y;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,mp[tx][ty] == 'N'? 1: 0);
			if (!u) return vis[x][y] = -1,0;
		}
	}
	else
	{
		int tx = x,ty = y+1;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,1);
			if (!u) return vis[x][y] = -1,0;
		}
		tx = x+1,ty = y;
		if (vis[tx][ty] == -1)
			return vis[x][y] = -1,0;
		if (!vis[tx][ty])
		{
			bool u = dfs(tx,ty,mp[tx][ty] == 'N'? 0: 1);
			if (!u) return vis[x][y] = -1,0;
		}
	}
	num++;
	return vis[x][y] = 1,1;
}
signed main()
{
	ios_base::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> r >> c;
	for (int i = 1; i <= r; i++)
		for (int j = 1; j <= c; j++)
			cin >> mp[i][j],ans[i][j] = inf;
	for (int i = 1; i <= r; i++)
	{
		num = 0;
		memset(vis,0,sizeof vis);
		bool tmp = 0;
		for (int j = 1; j <= c; j++)
		{
			if (vis[i][j]) tmp = 1;
			if (tmp) continue;
			dfs(i,j,0);
			if (vis[i][j] == -1) tmp = 1;
			if (tmp) continue;
			ans[i][j] = min(ans[i][j],num*2);
		}
		num = 0;
		memset(vis,0,sizeof vis);
		tmp = 0;
		for (int j = c; j >= 1; j--)
		{
			if (vis[i][j]) tmp = 1;
			if (tmp) continue;
			dfs(i,j,1);
			if (vis[i][j] == -1) tmp = 1;
			if (tmp) continue;
			ans[i][j] = min(ans[i][j],num*2);
		}
	}
	for (int i = 1; i <= r; i++,cout << '\n')
		for (int j = 1; j <= c; j++)
			cout << (ans[i][j] == inf? -1: ans[i][j]) << ' ';
	return 0;
}
```
