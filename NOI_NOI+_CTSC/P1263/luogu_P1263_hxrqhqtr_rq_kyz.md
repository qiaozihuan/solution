# 【题解】宫廷守卫

## 传送门
[P1263 [CEOI2002] Royal guards](https://www.luogu.com.cn/problem/P1263)

## 题意

现在有一个 $m \times n$ 大小的方格图，上面分别有 $0$、$1$、$2$ 三种数字，现在要在上面选一些格子放守卫，每个格子放一个守卫，$0$ 可以选，$1$ 和 $2$ 不能选，并且每两个守卫之间不能是同一行或同一列，除非中间有数字 $2$ 把它们隔开，不然他们就会互相攻击。现在问你最多可以放多少个守卫，并把守卫的坐标打印出来。

## 分析

我们把题目精简一下（虽然上面的题目是作者已经经过精简的），一个方格图上有 $0$、$1$、$2$ 三种数字，$0$ 可以选，不能阻挡；$1$ 不能选和阻挡；$2$ 不能选，可阻挡。问最多可选多少个格子。

既然同一行或同一列中没有 $2$ 阻挡的两个格子不能同时选，我们只需要通过行和 $2$ 将这些格子分为不同个部分，再通过列和 $2$ 将这些格子分为不同个部分，每个部分就是一个节点，格子有重叠的两个节点之间连边，这样建完之后就是一个二分图，再在上面跑[二分图最大匹配（增广路算法）](https://oi-wiki.org/graph/graph-matching/bigraph-match/)，整道题就解决了。

我们再把思路理一下，首先我们从行的方向将方格图分隔，具体如下（白色为空地，绿色为陷阱，黑色为墙）：

![行](https://x.imgs.ovh/x/2023/09/08/64fb2374a126a.bmp)

然后，我们再按列将它分隔：

![列](https://x.imgs.ovh/x/2023/09/08/64fb23bd94c16.bmp)

分隔完成之后，我们把每一个可以选的格子将它按行所在的结点和按列所在的结点连接起来，构成一张二分图（两个行和两个列之间不可能建边）。

![二分图](https://x.imgs.ovh/x/2023/09/08/64fb24ba2b24b.bmp)

这样构建的二分图它的每一个结点代表从行或列上分隔的一部分，而每条边表示一个可以选择的格子，换句话说有几个为 $0$ 的格子就有几条边。

最后的最后，我们只需要通过这个图跑一遍最大匹配就行了。

## 本蒟蒻的 AC 代码（蒟蒻有点懒，注释不是很多）

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll last[40001];
struct s{
	ll t,to,x,y;
}nxet[40001];
ll cd=0;
void lj(ll x,ll y,ll i,ll j){
	nxet[++cd].t=last[x];
	nxet[cd].to=y;
	nxet[cd].x=i;//连边的时候也要记录这条边所指的那个格子的坐标，因为最后要输出
	nxet[cd].y=j;
	last[x]=cd;
}
bool vis[40001];
ll dis[40001];
ll zb[40001][2];
bool dfs(ll u){
	for(ll j=last[u];j;j=nxet[j].t){
		ll v=nxet[j].to;
		if(vis[v])
			continue;
		vis[v]=1;
		if(!dis[v] || dfs(dis[v])){
			dis[v]=u;
			zb[v][0]=nxet[j].x;//记录坐标
			zb[v][1]=nxet[j].y;
			return 1;
		}
	}
	return 0;
}
ll a[201][201];
ll t[201][201][2];
int main(){
	ll n,m;
	scanf("%lld%lld",&n,&m);//这里是作者的习惯，将m和n的含义调换了
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<=m;j++)
			scanf("%lld",&a[i][j]);
	ll cd0=0;
	for(ll i=1;i<=n;i++){//行向建点
		ll j=1;
		while(1){
			while(j<=m && a[i][j]==2)
				j++;
			if(j>m)
				break;
			cd0++;
			while(j<=m && a[i][j]<2)
				t[i][j++][0]=cd0;
		}
	}
	ll cd1=cd0;
	for(ll j=1;j<=m;j++){//列向建点
		ll i=1;
		while(1){
			while(i<=n && a[i][j]==2)
				i++;
			if(i>n)
				break;
			cd1++;
			while(i<=n && a[i][j]<2)
				t[i++][j][1]=cd1;
		}
	}
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<=m;j++)
			if(!a[i][j])//遍历可以放的格子，并连边
				lj(t[i][j][0],t[i][j][1],i,j);
	ll sum=0;
	for(ll i=1;i<=cd0;i++){//跑最大匹配
		memset(vis,0,sizeof(vis));
		if(dfs(i))
			sum++;
	}
	printf("%lld",sum);
	for(ll i=cd0+1;i<=cd1;i++)
		if(dis[i])
			printf("\n%lld %lld",zb[i][0],zb[i][1]);
    return 0;
}
```
