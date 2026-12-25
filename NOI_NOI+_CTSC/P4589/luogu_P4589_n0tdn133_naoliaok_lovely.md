# 题意
给出一个带权有向图，选出 $n+1$ 条链，问能否全部点覆盖，如果不能，问不能覆盖的点权最小值最大是多少。

# 分析
显然是在求 DAG 最少链覆盖。（不会的可以看[我的博客](https://www.luogu.com.cn/blog/511676/er-fen-tu)）由于判定十分简单，考虑**二分**。

这里点出我自己思考时的一个小误区：二分即意味着要删掉所有权值较大的点，这会不会使得判定的结果不存在单调性？（因为不能经过那些点了）事实上，由于我们已经跑了一边传递闭包，上面的担忧是完全多余的。

# Code
```
#include<bits/stdc++.h>
using namespace std;

const int N = 510, M = N * N;
int n, m, w[N], d[N][N];
int link[N];
bool vis[N];

int h[N], ne[M], e[M], idx;
void add(int a, int b)
{
	e[++idx] = b, ne[idx] = h[a], h[a] = idx;
}

void floyd()
{
	for(int k = 1; k <= n; k++)
		for(int i = 1; i <= n; i++)
			for(int j = 1; j <= n; j++)
				d[i][j] |= d[i][k] & d[k][j];
}

bool dfs(int x, int s)
{
	for(int i = h[x]; i; i = ne[i])
		if(d[x][e[i]] && !vis[e[i]] && w[e[i]] <= s)
		{
			int j = e[i];
			vis[j] = 1;
			if(!link[j] || dfs(link[j], s))
			{
				link[j] = x;
				return 1;
			}
		}
	return 0;
}

bool check(int x)
{
	int ans = 0, sum = 0;
	memset(link, 0, sizeof(link));
	for(int i = 1; i <= n; i++)
		if(w[i] <= x)
		{
			sum++;
			memset(vis, 0, sizeof(vis));
			ans += dfs(i, x);
		}
	return sum - ans <= m;
}

int main()
{
	cin >> m >> n;
	m++;
	
	for(int i = 1; i <= n; i++) d[i][i] = 1;
	for(int i = 1, m, x; i <= n; i++)
	{
		scanf("%d%d", &w[i], &m);
		while(m--) scanf("%d", &x), d[i][x] = 1;
	}
	floyd();
	for(int i = 1; i <= n; i++)
		for(int j = 1; j <= n; j++)
			if(i != j && d[i][j]) add(i, j);
		
	if(check(1e9))
	{
		puts("AK");
		return 0;
	}
	int l = 0, r = 1e9;
	while(l < r)
	{
		int mid = l + r >> 1;
		if(check(mid)) l = mid + 1;
		else r = mid;
	}
	cout << l << endl;
	return 0;
}
```
