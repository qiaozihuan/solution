# [NOI2012] 迷失游乐园

**题意就是给你一颗树或者基环树，要求随机选择一条路径的期望长度，同时要求路径终点所连的所有点都已被选择。**

## Sub 1-5

我们考虑树怎么做，我们很容易想到一个 $O(n^2)$ 的暴力 dp，即枚举一个点，以他为根，$dp(x)$ 表示 $x$ 子树内贡献，则转移式如下：
$$
dp(x)=\sum\limits_{y\in son(x)}{dp(y)\over deg(x)-(x!=root)}
$$
实际实现时，要考虑到分母为 $0$ 的情况，要不然会获得 `nan` 的好输出。

此部分代码如下：

```c++
void dfs(int x,int fa)
{
	for(int i=0;i<v[x].size();i++)
	{
		int y=v[x][i].first;
		double val=v[x][i].second;
		if(y==fa)continue;
		dfs(y,x); 
		dp[x]+=(dp[y]+val);
	}
	if(x==1) dp[x]*=(1.0/(double)(v[x].size()));
	else {	
	    if(v[x].size()!=1) dp[x]*=(1.0/(double)(v[x].size()-1));
	}
}
```

显然，这个枚举根的过程可以用换根来优化掉，我们只需要将 $dp(x)$ 减去 $y$ 作为其子树的贡献，在用 $dp(x)$ 去更新 $dp(y)$ 即可，复杂度为 $O(n)$ 代码如下:

```c++
void Dp(int x,int fa)
{
	double tmpx,tmpy;
	for(auto [y,val]:v[x])
	{
		if(y==fa||vis[y])continue;
		tmpx=dp[x],tmpy=dp[y];
		dp[x]-=(dp[y]+val)/deg[x];
		if(deg[x]>1)dp[x]=dp[x]*deg[x]/(deg[x]-1);
		else dp[x]=0;
		dp[y]=dp[y]*(deg[y]-1)/deg[y];
		dp[y]+=(dp[x]+val)/deg[y];
		ans+=1.0/n*dp[y];
		Dp(y,x);
		dp[x]=tmpx,dp[y]=tmpy;
	}
}
```



至此，就可以获得 $50$ 分的好成绩了。



## Sub 6-10

树我们已经会了，那我们考虑基环树怎么做，同时题目要求也说明了**环的大小 $\le20$**，我们可以从这里入手，我们考虑将图变成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/o0jsdmpt.png)
我们发现图变成了，中间一个环，环上每个点作为根，连了一棵树出来，这样的话，我们只需要求出环上每个点作为全局根的 $dp$ 值就可以向他的子树内换根了。

现在我们考虑如何求出环上一点的全局 $dp$ 值，从环上点出发的一条合法路径一定形似这个点走到环上另一点的子树内，或者仅仅只有一个环的时候，就是走完一整个环结束。

那环的大小又这么小，我们考虑枚举起点，并顺时针枚举终点，逆时针同理，我们只需再做一遍即可，用终点的 $dp$ 值更新起点的 $dp$ 值，再从起点向子树内换根就可以。

具体实现的话就是：

我们维护一个概率 $p$，和距离 $dis$，$p$ 的更新就是到每个点我们更新 $p$ 为 $p\times (deg(j)-1)$ 因为来时路已经不能走了，所以要减 $1$，当然结算每个点的贡献时要考虑一个额外的概率，就是我们走进这个点的子树内的概率，即为 $deg(j)-2\over deg(j)-1$，还有一个细节是，在走到最后一个环上这个点的时候，我们就不用考虑上面说的这个额外概率了，因为此时只能走进这个点的子树内了。

[代码实现](https://www.luogu.com.cn/paste/wbbs9zd8)
