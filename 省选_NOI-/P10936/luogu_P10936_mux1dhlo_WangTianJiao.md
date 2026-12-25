# 前置知识

匈牙利算法求二分图最大匹配

# 题意分析

显然时间越**长**越容易达成目标，于是可以通过二分答案把问题转化成判断**固定时间** $tm$ 之内能不能摧毁所有目标。由于每个防御塔能发射多枚导弹，考虑把每颗导弹拆开来看。每枚导弹只摧毁一个目标，每个目标只被一颗导弹摧毁，把导弹作为左部，敌人作为右部，求这个二分图的最大匹配。如果最大匹配等于 $M$ 就可以摧毁。

# 具体实现

**注意：题目中 $T_1$ 的单位是秒，下面的 $T_1$ 都是换算成分钟后的结果。**

钦定时间 $tm$ 之后，计算防御塔共经历多少个完整周期（长度为 $T_1 + T_2$ ），就至少能发射多少导弹。如果经历这些完整周期之后剩余时间大于 $T_1$，就可以再发射一颗。记每个防御塔导弹数目为 $cnt$。所有导弹共 $N \times cnt$ 颗。

那么，对于每个防御塔，每颗导弹如果之前共发射了 $k$ 颗导弹（$0 \le k < cnt$），那么需要等待 $k(T_1 + T_2) + T_1$ 分钟才可以发射，**可供飞行的时间**就是 $tm - k(T_1 + T_2) - T_1$ 分钟，飞行距离等于上式乘上 $V$。对于每个敌人，如果导弹所属防御塔和它的距离**小于等于**飞行距离，这枚导弹就有希望击毁它，在这枚导弹和敌人之间连一条边。

连边完成后，用匈牙利算法求二分图最大匹配。如果结果等于 $M$，就可以摧毁，把上界缩小；否则增大下界。实测最大答案约 $3\times 10^4$。

# 代码（求评价码风）

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const int MAXN = 6005;
const db eps = 1e-6;
vector<int> edge[MAXN];
int vis[MAXN], match[MAXN];
struct pt
{
	db x, y;
}twr[MAXN], tgt[MAXN];
db T1, T2, V;
int n, m;
bool dfs(int now)
{
	for (auto v : edge[now])
	{
		if (!vis[v])
		{
			vis[v] = 1;
			if (!match[v] || dfs(match[v]))
			{
				match[v] = now;
				return true;
			}
		}
	}
	return false;
}
bool check(db tm)
{
	int cnt = int(tm / (T1 + T2));
	if ((T1 + T2) * cnt + T1 < tm)
		++cnt;
	for (int i = 0; i < MAXN; ++i)
		edge[i].resize(0);
	memset(vis, 0, sizeof(vis));
	memset(match, 0, sizeof(match));
	for (int i = 1; i <= n; ++i)
	{
		for (int k = 0; k < cnt; ++k)
		{
			db wait = k * (T1 + T2) + T1;
			db maxlen = (tm - wait) * V;
			for (int j = 1; j <= m; ++j)
			{
				if (maxlen >= hypot(tgt[j].x - twr[i].x, tgt[j].y - twr[i].y))
				{
					edge[(i - 1) * cnt + k + 1].push_back(j);
				}
			}
		}
	}
	int ans = 0;
	for (int i = 1; i <= n * cnt; ++i)
	{
		memset(vis, 0, sizeof(vis));
		if (dfs(i))
			++ans;
	}
	return ans >= m;
}
int main()
{
	cin >> n >> m >> T1 >> T2 >> V;
	T1 /= 60;
	for (int i = 1; i <= m; ++i)
		cin >> tgt[i].x >> tgt[i].y;
	for (int i = 1; i <= n; ++i)
		cin >> twr[i].x >> twr[i].y;
	db L = 0.0, R = 3e4;
	while (R - L > eps) 
	{
		db Mid = (R + L) / 2.0;
		if (check(Mid))
			R = Mid;
		else
			L = Mid;
	}
	printf("%.6lf\n", L);
	return 0;
}

```
