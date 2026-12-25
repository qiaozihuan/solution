### 题目大意

对于一个 $n$ 个点，$m$ 条边的图，求这个图中大小为 $n-k$ 的独立集数量。

大小为 $n-k$ 的独立集，简单来讲就是选 $k$ 个点，使得所有边都至少有一个顶点被选。

### 题目分析

这道题一看 $n,m$ 都很大，但是 $k$ 才 $18$，所以肯定要在 $k$ 上面下手。

对于纯暴力，暴力枚举选哪 $k$ 个点的话是 $\mathcal O(n ^k)$ 的。

然后考虑有哪些点事必须选的，首先如果一个点没被选，要使他所有连边都被选，则至少需要将这些边的另一个顶点选上。由此可得如果一个点的度大于 $k$，则这个点必须选否则选 $k$ 个点后一定不能覆盖完这个点连出的边。

如果将这些点都选去后，则剩下的点度数都不大于 $k$，然后我们再来考虑，如果选任意一点，至多只能覆盖 $k$ 条边，于是我们就可以得出选 $k$ 个点后，至多覆盖 $k^2$ 调边，即现在剩下的边数一定不大于 $k ^ 2$ 条，否则一定覆盖不全。

对于一个只有 $k^2$ 条边的图，就已经很小了，于是我们就可以考虑暴力一点的算法了，就是暴力枚举每条边的被覆盖状态。假设一条边的两顶点是 $u,v$，且这条边未被覆盖，那么可能的状态只有：选 $u,v$；选 $u$；选 $v$。三种。最后枚举完会有一些点我们可选可不选，也有可能剩一些选点名额，我们排列组合计算答案即可。

于是我们就可以设计出一个 $3 ^ {k^2}$ 的算法，并且由于这 $k^2$ 条边最开始都是没被覆盖的，所以每枚举完一条边 $k$ 都会减小，所以跑不满，大概只能跑到 $3 ^ k$ 的级别，可过。

### 坑点

1. 最开始的图可能有重边，所以在计算每个点的度数的时候要先判重。

2. 枚举边的状态是，我们所记录的状态应是：选 $u,v$；选 $u$ 且以后不能选 $v$；选 $v$ 且以后不能选 $u$。

（因为如果开始枚举的是选 $u$，后面又把 $v$ 选上了，这种情况跟选 $u,v$ 的情况会算重）

3. [（本人卡了 5 天交了 18 发的错误）](https://www.luogu.com.cn/discuss/800673)，我们枚举完最后计算答案的事后需要知道哪些点可选可不选，这时如果我们再遍历一遍所有点的状态的话时间复杂度就是 $\mathcal O(3 ^k \times n)$，凭空多出 $10^6$ 会导致最后两个 subtask 直接 T 掉。所以我们边枚举边维护可选可不选的点的数量即可。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <set>

using namespace std;

const int N = 1e5 + 5, K = 25, MOD = 998244353;
int T, n, m, k, du[N], ans, c[N][K];
int flag[N];	//0-待定,1-留,2-选 
set <int> e[N];		//set建边，自动去重，还可以直接删边
vector <pair <int, int> > v;

void change(int x, int goal)
{
	flag[x] = goal;
	if(goal == 2)
	{
		du[x] = 0, k--;
		for(set<int>::iterator it = e[x].begin();it != e[x].end();it++)
			if(flag[*it] == 0 && du[*it])
				du[*it]--, e[*it].erase(x);
	}
	return ;
}	//覆盖点 x，状态为 goal

inline void dfs(int x, int kk, int sum)
{
	if(kk < 0)
		return ;
	while(x < v.size() && (flag[v[x].first] == 2 || flag[v[x].second] == 2))
		x++;
	if(x == v.size())
	{
		(ans += c[sum][kk]) %= MOD;
		//printf("%d %d\n", tmp, ans);
		return ;
	}
	if(flag[v[x].first] == 0)
	{
		if(flag[v[x].second] == 1)
		{
			flag[v[x].first] = 2;
			dfs(x + 1, kk - 1, sum - 1);
			flag[v[x].first] = 0;
		}
		else if(flag[v[x].second] == 0)
		{
			flag[v[x].first] = 2, flag[v[x].second] = 2;
			dfs(x + 1, kk - 2, sum - 2);
			flag[v[x].first] = 1, flag[v[x].second] = 2;
			dfs(x + 1, kk - 1, sum - 2);
			flag[v[x].first] = 2, flag[v[x].second] = 1;
			dfs(x + 1, kk - 1, sum - 2);
			flag[v[x].first] = 0, flag[v[x].second] = 0;
		}
	}
	if(flag[v[x].first] == 1)
	{
		if(flag[v[x].second] == 0)
		{
			flag[v[x].second] = 2;
			dfs(x + 1, kk - 1, sum - 1);
			flag[v[x].second] = 0;
		}
	}
	return ;
}

inline void solve()
{
	v.clear(), ans = 0;
	scanf("%d %d %d", &n, &m, &k);
	for(register int i = 0;i <= n;i++)	du[i] = flag[i] = 0, e[i].clear();
	for(register int i = 1, u, v;i <= m;i++)
	{
		scanf("%d %d", &u, &v);
		e[u].insert(v);
		e[v].insert(u);
	}
	for(register int i = 1;i <= n;i++)	du[i] = e[i].size();
	while(k >= 0)
	{
		int mx = 0;
		for(register int i = 1;i <= n;i++)	if(du[i] > du[mx])	mx = i;
		if(du[mx] <= k)	break;
		change(mx, 2);
		//printf("%d\n", k);
	}
	if(k < 0)
	{
		puts("0");
		return ;
	}
	for(register int i = 1;i <= n;i++)
	{
		for(set<int>::iterator it = e[i].begin();it != e[i].end();it++)
		{
			if(*it <= i || flag[i] == 2 || flag[*it] == 2)
				continue;
			v.push_back(make_pair(i, *it));
			if(v.size() > k * k)
			{
				puts("0");
				return ;
			}
		}
	}
	//printf("edge:%d\n", v.size());
	int tmp = 0;
	for(register int i = 1;i <= n;i++)
		if(flag[i] == 0)	tmp++;
	dfs(0, k, tmp);
	//for(int i = 1;i <= 15;i++)	printf("%d\n", sum[i]);
	printf("%d\n", ans);
	return ;
}

signed main()
{
	for(register int i = 0;i <= 100000;i++)	c[i][0] = 1;
	for(register int i = 1;i <= 100000;i++)
		for(register int j = 1;j <= min(i, 18);j++) c[i][j] = (c[i-1][j] + c[i-1][j-1]) % MOD;
	//提前预处理排列组合优化常数
	scanf("%d", &T);
	while(T--)	solve();
	return 0;
}
```
