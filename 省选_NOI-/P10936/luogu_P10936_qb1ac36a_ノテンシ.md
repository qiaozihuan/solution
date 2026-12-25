### 注：本专栏参考自《算法竞赛进阶指南》
# 重要知识点
1. 二分答案（大家应该都会，我就不多说了，为什么要用，在分析里找）；
2. 二分图最大匹配，建议大家看一下我的[这篇专栏](https://www.luogu.com.cn/article/lrjw6tm4)。

# 分析 & 代码
如果时间较短时能击退入侵者，那么时间较长时也能击退入侵者，显然，本题具有单调性。我们使用二分答案，设当前二分的中值为击退时间，我们就可以把问题转化为“能否在当前击退时间（当前二分中值）之内击退所有入侵者”。

首先我们要注意：**每个入侵者被攻击一次后就会死，虽然每个塔台可以发射多枚导弹，但是，一个导弹只能击退一个入侵者**。（~~这入侵者也太弱了qwq~~

已知，发射预热时间 $T_1$、冷却时间 $T_2$，我们容易计算出每座塔在当前二分的击退时间内至多能够发射多少枚导弹，我们将它记为 $P$。经过分析，我们容易发现，这道题是一个**多重匹配问题**，我们可以把入侵者看作二分图的左部节点，把每座塔台拆成 $P$ 个导弹，作为二分图的右部节点。最终，共有 $M$ 个左部节点，和 $N \times P$ 个右部节点。

注意，因为塔台和入侵者的坐标各不相同，所以导弹飞到飞到入侵者的时间也可能不同。我们在连边时，还需要检查导弹是否有足够的时间飞到入侵者。因此，一座塔台的 $P$ 个导弹是不等价的，这个**多重匹配问题**必须使用**拆点**的方法解决。如果在当前二分中值时间内，第 $i(1 \leq i \leq M)$ 个入侵者能够被第 $j(1 \leq j \leq N)$ 座塔台的第 $k(1 \leq k \leq P)$ 个导弹击中，那么，在第 $i$ 个左部节点和第 $(j - 1) \times P + K$ 个右部节点之间连一条无向边。

用匈牙利算法计算该二分图的最大匹配。若每个左部节点都能找到匹配节点，说明能够在当前二分中值的时间内击退所有入侵者，就令二分上界为当前中值，否则令二分下界为二分中值加一。

最后附上代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define N 3005
using namespace std;
const double M = 1e-5;
struct node
{
    double x, y;
} a[N], b[N];
vector<int> g[N];
int match[N], n, m, vis[N];
double t1, t2, v;
bool dfs(int x, int tag)
{
	if (vis[x] == tag)
        return 0;
	vis[x] = tag;
	for (auto to : g[x])
		if (!match[to] || dfs(match[to], tag))
        {
			match[to] = x;
			return true;
		}
	return false;
}
bool check(double mid)
{
    memset(match, 0, sizeof match);
	memset(vis, 0, sizeof vis);
	for (int i = 1; i <= m; i++)
        g[i].clear();
	int num = min(m, max(0ll, (int)floor((mid + t2) / (t1 + t2))));
	for (int i = 1; i <= m; i++)
		for (int j = 1; j <= n; j++)
			for (int k = 1; k <= num; k++)
            {
				double tmp = sqrt(pow(b[i].x - a[j].x, 2) + pow(b[i].y - a[j].y, 2)) / v + (k - 1) * 1.00 * (t1 + t2) + t1;
				if (tmp > mid)
                    continue;
				g[i].push_back((j - 1) * num + k);
			}
	for (int i = 1; i <= m; i++)
		if (!dfs(i, i))
            return false;
	return true;
}
signed main()
{
    cin >> n >> m >> t1 >> t2 >> v;
    t1 /= 60.00;
    for (int i = 1; i <= m; i++)
        cin >> b[i].x >> b[i].y;
	for (int i = 1; i <= n; i++)
        cin >> a[i].x >> a[i].y;
	double l = 0, r = 1e9;
	while (l + M < r)
    {
		double mid = (l + r) / 2.00;
		if(check(mid)) r = mid;
		else l = mid;
	}
	printf("%.6lf", l);
	return 0;
}
```
