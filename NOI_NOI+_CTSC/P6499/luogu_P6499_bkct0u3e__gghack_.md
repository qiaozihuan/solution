## 前言：

不知道说什么了，赛时我的假做法 60pts，别人暴力加个卡时就过了？

赛后看了题解貌似懂了，所以写一下来总结。

## 分析：

首先可以先扣掉 $k$ 步之内一定无法到达的子树。

然后考虑一个状压的做法：设 $dp_{S}$ 表示选择的点是 $S$ 这个集合里面的，最终能覆盖的叶子是 $[1,dp_S]$ 这个范围的。

至于这个覆盖的范围你可以理解成：把叶子从左往右标号，其实也就是按照搜索顺序给叶子节点标号。

接下来想一下，发现你肯定是没法标记同一层的点的，毕竟玩家不能往上走，我再堵一遍他走过的层有何用？

那么我的 $S$ 代表的含义就可以变成：每个深度是否选择堵死。

转移的话，先找到一个新的深度 $dep$，满足 $dep\notin S$。转移是把这个 $dep$ 算上取并集。
现在假设某一个点 $u$ 所控制的叶子节点的范围右端点是 $dp_S+1$，则转移方程就是：

$$
dp_{S\cup dep}=\max\{dp_{S\cup dep},F_u\}
$$

其中 $F_u$ 表示 $u$ 能控制的最远右端点距离。

我的代码实现略有麻烦：

```cpp
# include<bits/stdc++.h>
# define pb push_back
using namespace std;
vector <int> g[505] ;
int n , k;
int dp[1 << 20] , dep[505] , L[505] , R[505] , fgR[505][505];//fgR表示最远的能表示的那个点 
int leaf ;
void dfs (int now , int fa) {
	dep[now] = dep[fa] + 1;
	L[now] = leaf + 1;
	for (auto x : g[now]) if (x != fa) dfs (x , now) ; 
	if (g[now].size() == 1 && fa != 0 && (dep[now] == k + 1 || dep[now] == k + 2)) ++ leaf;
	R[now] = leaf;
	if (dep[now] <= k + 1 && dep[now] != 1) for (int i = L[now] ; i <= R[now] ; ++i) fgR[dep[now]][i] = R[now];
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k;
	if (k > 19) return cout << "DA\n",0;//下文证明这里为什么是对的。
	for (int i = 1;i < n;++i){
		int u , v ;
		cin >> u >> v , g[u].pb(v) , g[v].pb(u);
	}
	dfs (1 , 0);
	int lim = (1 << (k + 1)) - 1;
	for (int S = 0 ; S <= lim;++S) for (int dep = 1;dep <= k + 1;++dep) 
	if (!(S & (1ll << dep))) dp[S | (1ll << dep)] = max(dp[S | (1ll << dep)] , fgR[dep + 1][dp[S] + 1ll]) ;
	for (int S = 0 ; S <= lim; ++S) if (dp[S] == leaf) return cout << "DA\n",0;
	cout << "NE\n";
	return 0;
}
/*
*/
```

然后 $k$ 一大你就做不了，猜测一定有一个策略使得能在 $k$ 轮内结束游戏，然后发现这是对的，考虑怎么证明。

首先最差的情况肯定是我只能堵死一条链，那么可以构造出来一棵树，形如菊花图和链的结合体：

![](https://cdn.luogu.com.cn/upload/image_hosting/lsczlvhb.png)

那么这种情况无论怎么跑，他都能在最后给你堵死，见下面的方法：

![](https://cdn.luogu.com.cn/upload/image_hosting/gc7193us.png)


这种情况有 $k(k+1)$ 个非根的点，注意根我们不考虑。

则当 $k(k+1)\geq n$ 的时候一定可以堵死，因为没有比这种更差的情况了。

所以这题就圆满解决了。
