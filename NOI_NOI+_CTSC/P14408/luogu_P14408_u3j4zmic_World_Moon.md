**[传送门](https://www.luogu.com.cn/problem/P14408)**

# P14408 [JOISC 2015] IOIOI 卡牌占卜 / IOIOI Cards

## 题意

有 $A + B + C + D + E$ 张卡牌并排放在桌子上，从左到右依次是 $A$ 个 `I`、$B$ 个 `O`、$C$ 个 `I`、$D$ 个 `O`、$E$ 个 `I`，卡牌都是正面是 `I`，反面是 `O`。

现在有 $N$ 种操作，第 $i$ 种操作会使将从左数第 $L_i$ 张到第 $R_i$ 张卡片的所有正反面翻转，代价为 $R_i - L_i +1$。

求若干次操作后是否有可能使卡牌全是正面，如果可以则求成功的最小代价。

## 思路

首先考虑一个操作区间，翻转两次后就和原来相同了，我们显然是不会去反复翻转同一个区间的。

考虑题目中的要求，因为要求代价最小，那如果有操作涉及翻转 $A,E$ 的部分后，因为让其中的一段变为了背面，想要变回来只能再翻一次，显然使答案更劣。所以我们最终只需要使区间 $B,D$ 被操作奇数次，但这样不一定最优，且考虑到翻转两个区间后中间相交部分还是不变的，所以还需要考虑 $C$ 翻转偶数次的情况。

接下来分类讨论一下，使区间 $B,D$ 翻转总共有三种方法：

1. 翻 $B,D$；

2. 翻 $BC,CD$；

3. 翻 $BCD,C$。

那么现在的问题变成了求翻转区间的最小代价。考虑到翻转两个区间后中间相交部分还是不变的，那我们要翻转完整个区间使用的操作区间肯定只能是首尾相接的。

这样就可以考虑到建图，将每个操作区间的首、尾分别视为一个点，两点之间连一条边，权值为这个操作的代价跑最短路就行了。

最终的答案就是每种情况翻转的两个区间所用的代价之和的最小值，都不可达的话就是无解。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[11],sum[11],n,dis[500010],ans=1e18;//INT_MAX 不够，记得开大一点
vector<pair<int,int>> to[500010];
int dij(int s,int t)//经典最短路
{
	for(int i=1;i<=sum[5];i++)
		dis[i]=1e18;
	dis[s]=0;
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>> > pq;
	pq.push({0,s});
	while(!pq.empty())
	{
		int x=pq.top().second,w=pq.top().first;
		pq.pop();
		if(dis[x]!=w)
			continue;
		for(int i=0;i<(int)to[x].size();i++)
		{
			int y=to[x][i].first;
			if(dis[y]>dis[x]+to[x][i].second)
			{
				dis[y]=dis[x]+to[x][i].second;
				pq.push({dis[y],y});
			}
		}
	}
	return dis[t];
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	sum[0]=1;//因为要差分，差分要 +1，所以起点从 1 开始
	for(int i=1;i<=5;i++)
		cin>>a[i],sum[i]=sum[i-1]+a[i];
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		int l,r;
		cin>>l>>r;
		to[l].emplace_back(r+1,r-l+1);
		to[r+1].emplace_back(l,r-l+1);//记得写 +1，有同学模拟赛没写被创飞了
	}
	ans=min({dij(sum[1],sum[2])+dij(sum[3],sum[4]),dij(sum[1],sum[3])+dij(sum[2],sum[4]),dij(sum[1],sum[4])+dij(sum[2],sum[3])});//计算答案
	if(ans>=1e18)//判断无解
		cout<<-1;
	else
		cout<<ans;
	return 0;//完结撒花
}
```
