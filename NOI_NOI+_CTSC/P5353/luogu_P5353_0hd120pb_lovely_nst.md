# P5353 树上后缀排序

## 前置知识

1. 树的遍历

2. [后缀数组 SA](https://oi-wiki.org/string/sa/)

## [后缀排序](https://www.luogu.com.cn/problem/P3809)

这里先贴一份普通后缀排序的代码。

```cpp
for (int i = 1;i <= n;i ++)
		rk[i] = s[i] , sa[i] = i;
	for (w = 1;w < n;w <<= 1)
	{
		sort (sa + 1 , sa + n + 1 , [](int x , int y){return rk[x] == rk[y] ? rk[x + w] < rk[y + w] : rk[x] < rk[y];});
		for (int j = 1;j <= n;j ++) lrk[j] = rk[j];
		int p = 0;
		for (int j = 1;j <= n;j ++)
		{
			if (lrk[sa[j]] == lrk[sa[j - 1]] && lrk[sa[j] + w] == lrk[sa[j - 1] + w])
				rk[sa[j]] = p;
			else
				rk[sa[j]] = ++ p;
		}
	}
```

这份代码使用了倍增法求后缀数组，具体就是先按前一段的排名排序，若相同就比较后面的一段的排名，然后得到排名。

## 树上后缀排序

现在思考如何转换为树上排序。

设 $fa_{i,u}$ 为点 $u$ 向上走 $2^i$ 步后到达的点，那么前一段的排名不变，还是 $rk_u$，而后面一段的排名则是 $rk_{fa_{i,u}}$，具体代码为

```
w : 0 - log2(n)
sort (sa + 1 , sa + n + 1 , [](int x , int y){return rk[x] == rk[y] ? rk[fa[w][x]] < rk[fa[w][y]] : rk[x] < rk[y];});
```

求排名也是一样的，把原来直接加的换成树上往上跳即可。

## 去重

发现可能存在相同的字符串，而两个字符串相同那一定所在的节点深度也相同，自己画图手推易得。

跑一遍深搜，存储每个深度所有的节点，然后层级遍历，每层先按 $fa_i$ 的排名排序，若相等就按编号 $i$ 排序（按题意模拟）。因为是层级遍历，所以在处理 $i$ 时 $fa_i$ 一定已经处理完了，不会冲突。（层级遍历也可以用广搜）

## AC Code

```cpp
#include <bits/stdc++.h>
using namespace std;
vector <int> g[500005] , dep[500005];
int cc , d[500005] , n , w , sa[500005] , rk[500005] , lrk[500005] , fa[20][500005] , lg[500005];
int cnt[500005] , ans[500005];
void dfs (int u)
{
	dep[d[u]].push_back (u);
	for (int v : g[u])
		d[v] = d[u] + 1 , dfs (v);
}
bool cmp (int x , int y)
{
	return ans[x] == ans[y] ? (ans[fa[0][x]] == ans[fa[0][y]] ? x < y : ans[fa[0][x]] < ans[fa[0][y]]) : rk[x] < rk[y];
}
signed main ()
{
	ios::sync_with_stdio (0) , cin.tie (0) , cout.tie (0);
	cin >> n;
	for (int i = 2;i <= n;i ++)
		cin >> fa[0][i] , g[fa[0][i]].push_back (i);
	string s;
	cin >> s;
	s = ' ' + s;
	lg[0] = -1;
	for (int i = 1;i <= n;i ++)
		rk[i] = s[i] , sa[i] = i , lg[i] = lg[i >> 1] + 1;
	for (int i = 1;i <= lg[n];i ++)
		for (int j = 1;j <= n;j ++)
			fa[i][j] = fa[i - 1][fa[i - 1][j]];
	for (w = 0;w <= lg[n];w ++)
	{
		sort (sa + 1 , sa + n + 1 , [](int x , int y){return rk[x] == rk[y] ? rk[fa[w][x]] < rk[fa[w][y]] : rk[x] < rk[y];});
		for (int j = 1;j <= n;j ++) lrk[j] = rk[j];
		int p = 0;
		for (int j = 1;j <= n;j ++)
		{
			if (lrk[sa[j]] == lrk[sa[j - 1]] && lrk[fa[w][sa[j]]] == lrk[fa[w][sa[j - 1]]])
				rk[sa[j]] = p;
			else
				rk[sa[j]] = ++ p;
		}
	}
	dfs (1);
	for (int i = 1;i <= n;i ++) cnt[rk[i]] ++;
	for (int i = 1;i <= n;i ++) cnt[i] += cnt[i - 1];
	for (int i = 1;i <= n;i ++) ans[i] = cnt[rk[i] - 1] + 1;
	for (int i = 0;i <= n;i ++)
	{
		sort (dep[i].begin () , dep[i].end () , cmp);
		int lst = 0;
		for (int u : dep[i])
		{
			if (rk[lst] == rk[u])
				ans[u] = ans[lst] + 1;
			lst = u;
		}
	}
	for (int i = 1;i <= n;i ++)
		sa[ans[i]] = i;
	for (int i = 1;i <= n;i ++)
		cout << sa[i] << ' ';
	return 0;
}
```
