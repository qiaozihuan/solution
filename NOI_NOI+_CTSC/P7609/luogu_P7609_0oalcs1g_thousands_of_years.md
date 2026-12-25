没见过的数位 dp 技巧，记录一下。（还有怎么没几个人写记搜啊）
## solution
对于答案，我们考虑用所有情况减去先手输的情况数。

对于所有情况，这是一个[不定方程非负整数解计数](https://oi-wiki.org/math/combinatorics/inclusion-exclusion-principle/#%E4%B8%8D%E5%AE%9A%E6%96%B9%E7%A8%8B%E9%9D%9E%E8%B4%9F%E6%95%B4%E6%95%B0%E8%A7%A3%E8%AE%A1%E6%95%B0)，简单容斥即可。

对于先手输的情况，Nim 游戏先手输条件满足每一堆的数量异或和为 $0$，我们考虑对这个进行进行计数，而这里的总数很大，而组数较小，考虑对它进行数位 dp。

对于 dp 状态，我们首先可以想到一个这样的状态为 $dp_{u,limit,k}$ 为第 $u$ 位，$limit$ 是所有位置是否贴上限的情况，$k$ 是剩下的总和，满足这些条件的方案数。

然而状态最后一位大小是值域，我们考虑从数位 dp 角度，怎么一位一位的刻画总和 $n$ 的限制，我们重新设置状态为 $dp_{u,limit,j}$，我们修改的状态中 $j$ 定义为只管 $n$ 在 $u$ 及以上的二进制位，剩下来到这一位上的值，每次往低位转移时，将剩下来到这一位上的值乘上 $2$ 给下一位当新 $j$。

这样容易发现同样可以约束 $n$ 总和，那我们这样做的好处呢，$j$ 范围也是值域，吗？

其实 $j$ 范围是 $[1,2m)$，分析一下，如果当前位 $j$ 的范围大于了 $2m$，那么对于每一堆最多只能够消掉 $1$ 个当前位的值，$m$ 个堆最多能够消掉 $m$ 个，而剩下来的 $j-m$ 会乘上 $2$，那么 $j-m$ 一旦大于了 $m$ 是一定消不完，状态不合法。

所以我们状态数就可以缩小了成 $2^mm\log_2 n $ 个，然后每次枚举 $m$ 堆每一位上的该位对应的值，对它进行转移，可以做到 $O(4^m m^2 \log_2 n)$，经过卡常，可以通过，通过预处理可以做到 $O(4^m m \log_2 n)$。
::::info[部分代码]
```cpp
int dfs(int u,int limit,int sum)
{
	if(vis[u][limit][sum]) return dp[u][limit][sum];
	vis[u][limit][sum]=1;
	for(int j=0;j<(1<<m);j++)
	{
		bool io=1;
		for(int k=1;k<=m;k++)
		{
			if(limit&(1ll<<(k-1)))
			{
				if((a[k]&(1ll<<(u)))==0 && (j&(1ll<<(k-1)))){
					io=0;
					break;
				}
			}
		}
		if(__builtin_popcount(j)>sum)
			io=0;
		if(__builtin_popcount(j)&1)
			io=0;
		if(!io) continue;
		int res=limit;
		for(int k=1;k<=m;k++){
			if((j&(1ll<<(k-1)))==0 && (res&(1ll<<(k-1))) && (a[k]&(1ll<<(u))))
				res^=(1ll<<(k-1));
		}
		int summ=(sum-__builtin_popcount(j))*2;
		if(u==0)
		{
			if(summ==0)
				dp[u][limit][sum]++;
		}
		else
		{
			if(n&(1ll<<(u-1))) summ++;
			if(summ>=2*m) continue;
			(dp[u][limit][sum]+=dfs(u-1,res,summ))%=mod;
		}
		
	}	
	return dp[u][limit][sum];
}
```
::::
考虑对它进行优化，我们注意到我们从下一位转移来的只关心 $limit,j$ 的，而下一位的 $limit$ 一定是这一位 $limit$ 的子集，我们可以通过枚举这个的子集与 $j$ 值，而对应转移的 dp 权重是 $\binom{m-\operatorname{popcount}(limit)}{j-\operatorname{popcount}(limit)}$，从而做到复杂度是 $O(3^m m^3 \log_2n)$，可以预处理组合数做到 $O(3^m m^2 \log_2n)$。
::::info[部分代码]
```cpp
int dfs(int u,int limit,int sum)
{
	if(vis[u][limit][sum]) return dp[u][limit][sum];
	vis[u][limit][sum]=1;
	for(int res=limit;;res=limit&(res-1))
	{
		int last1=0,io=1;
		for(int k=1;k<=m;k++)
		{
			if((limit&(1ll<<(k-1))))
			{
				if((res&(1ll<<(k-1)))==0)
				{
					if((a[k]&(1ll<<(u)))==0)
					{
						io=0;
						break;
					}
				}
				else
				{
					last1+=((a[k]&(1ll<<u))>0);
				}
			}
		}
		if(!io){
			if(res==0)
				break;
			continue;
		}
		for(int j=0;j<=m-__builtin_popcount(limit);j++)
		{
			if(j+last1>sum) break;
			if((j+last1)&1) continue;
			int summ=(sum-((j+last1)))*2;
			int op=1;
			for(int i=1;i<=j;i++)
				op=op*i%mod;
			op=qpow(op,mod-2);
			for(int i=1;i<=j;i++)
				op=op*(m-__builtin_popcount(limit)-i+1)%mod;
			if(u==0)
			{
				if(summ==0){
					dp[u][limit][sum]+=op;
					dp[u][limit][sum]%=mod;
				}
			}
			else
			{
				if(n&(1ll<<(u-1))) summ++;
				if(summ>=2*m) continue;
				(dp[u][limit][sum]+=dfs(u-1,res,summ)*op%mod)%=mod;
			}
		}
		if(res==0) break;
	}	
	return dp[u][limit][sum];
}
```
::::
## code
[完整代码](https://www.luogu.com.cn/record/284437172)，复杂度是 $O(3^m m^2 \log_2n)$ 的。
