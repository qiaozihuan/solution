首先考虑在这个图上生成一个森林，然后在上面 dp。

注意到“任意两点间不存在节点数超过 $10$ 的简单路径”，于是得知树的深度必然 $\le 10$。

然后发现这是唯一的入手点，考虑状态压缩。

考虑设 $dp_{i,j}$ 表示 dfs 序小于 $i$ 节点的所有节点（不包括节点 $i$ 到根节点的这条路径上的）都被覆盖的最小费用，$j$ 为一个三进制数字，表示节点 $i$ 到根节点的这条路径上的所有节点的状态。

至于为什么要设 $3$ 种状态：因为只有一个“是否被覆盖”或者只有一个”是否放置旅游站点“是不够用的。

那么就考虑把它们拼起来：$0$ 表示被覆盖，且放置旅游站点；$1$ 表示没被覆盖，且不放置旅游站点；$2$ 表示被覆盖，且放置旅游站点。

每次看当前点放不放置，然后从父亲节点继承一下，算一下就行。

但是有一个严峻的问题。

举个例子，比如给你一个链，你按照前文正常的继承，转移，但是回溯的时候发现一个问题：

当前节点的儿子可能还没被覆盖。

因为你在转移孩子的时候，孩子的状态是被压在 $j$ 里的，但是现在它不在 $j$ 中压缩了，按照我们的 dp 设计，它现在必然要被覆盖了。

因此要记得回溯的时候更新当前节点 dp 值。

然后还有一个细节问题，我们最开始就说过我们生成出了一个森林，因此最终答案是每棵树的最优加起来。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node
{
	int to , nxt;
}e[400010];
int n , m , a[20010] , head[20010] , tot , q[20010] , dep[20010];
long long ans , dp[20][177148] , pow3[12] = {1 , 3 , 9 , 27 , 81 , 243 , 729 , 2187 , 6561 , 19683 , 59049 , 177147}; // pow3 处理到第 11 个，因为最高就是 10. 
bool vis[20010];
void add(int u , int v)
{
	++ tot;
	e[tot].to = v;
	e[tot].nxt = head[u];
	head[u] = tot;
}
#define calc(x , y) (x / pow3[dep[y]] % 3) //	用于计算 x 的 3 进制第 y 位。这东西没法左右移很烦人。 
// long long calc(int x , int y)
// {
// 	return x / pow3[dep[y]] % 3;
// }
void dfs(int u)
{
	vis[u] = 1;// , dep[u] = dep[fa] + 1;
	int cnt = 0;
	for(int i = head[u] ; i != 0 ; i = e[i].nxt)
	{
		int v = e[i].to;
		if(vis[v] && dep[v] < dep[u]) q[++ cnt] = v;
	}
	if(!dep[u]) dp[0][0] = a[u] , dp[0][1] = 0 , dp[0][2] = INT_MAX;
	else
	{
		for(int j = 0 ; j < pow3[dep[u] + 1] ; j ++) dp[dep[u]][j] = INT_MAX;
		for(int i = 0 ; i < pow3[dep[u]] ; i ++)
		{
			long long sum1 = 1 , sum2 = i;
			for(int j = 1 ; j <= cnt ; j ++)
			{
				if(calc(i , q[j]) == 0) sum1 = 2;
				if(calc(i , q[j]) == 1) sum2 += pow3[dep[q[j]]];
			}
			dp[dep[u]][i + sum1 * pow3[dep[u]]] = min(dp[dep[u]][i + sum1 * pow3[dep[u]]] , dp[dep[u] - 1][i]);
			dp[dep[u]][sum2] = min(dp[dep[u]][sum2] , dp[dep[u] - 1][i] + 1ll * a[u]);
		}
	}
	for(int i = head[u] ; i != 0 ; i = e[i].nxt)
	{
		int v = e[i].to;
		if(vis[v]) continue;
		dep[v] = dep[u] + 1;
		dfs(v);
		for(int j = 0 ; j < pow3[dep[v]] ; j ++) dp[dep[u]][j] = min(dp[dep[v]][j] , dp[dep[v]][j + 2 * pow3[dep[v]]]);
	}
}
signed main()
{
	scanf("%d%d" , &n , &m);
	for(int i = 1 ; i <= n ; i ++) scanf("%d" , &a[i]);
	for(int i = 1 , u , v ; i <= m ; i ++) scanf("%d%d" , &u , &v) , add(u , v) , add(v , u);
	for(int i = 1 ; i <= n ; i ++)
		if(!vis[i]) dfs(i) , ans += min(dp[0][0] , dp[0][2]); // !vis 说明这是一个树的根节点，所以算一下 
	printf("%lld" , ans);
	return 0;
}
```
