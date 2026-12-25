MX 盖世计划青岛 C 班 Day 8 T3 原题。

MX 也是相当无敌。四个题黄蓝紫黑。除了 T1 其他全部在洛谷上有原。

我不反对出原题。这个题也相当不错。

## Solution P9361

### 一次转移状态：贪心

赛时想了个拆点然后跑最短路的做法。显然对于这个题，是过不去的。这个题是全源最短路，最快也只能达到 $\operatorname{O}(n^2\log n)$。我们需要寻找更优的解法。

$m$ 很小。

假如说，我们现在在第 $i$ 场比赛的 $x$，想要到达第 $j$ 场比赛的 $y$。那么我们该如何选择呢？

假如我们要从下面第 $2$ 场比赛的 $7$ 到第 $1$ 场比赛的一个点。

![](https://cdn.luogu.com.cn/upload/image_hosting/qbwuedhj.png)

如果目的地是 $\{4,8,3,5\}$ 中一个，那么答案就是 $1$。

否则，就要考虑中转。

如果我们在比赛 $2$ 中选择 $4$ 作为中转点，可到达 $1$ 的集合有 $\{1,5,7,6,8\}$；选择 $8$ 则是哪也去不了；选择 $3$ 是所有的都能去；选择 $5$ 是可以去 $\{7,6,8\}$。

设 $S_i$ 为在这一场比赛中选择 $i$ 作为中转节点的下一场比赛的可选点集合。

那么可以发现 $S_8\subseteq S_5\subseteq S_4\subseteq S_3$。

那么我们为什么要选择 $4$ 甚至 $8$ 这些可选状态少的点，而放弃 $3$ 这个可选状态多的点呢？选择 $3$ 一定不劣于选择其他状态。

至此，我们得出了一个贪心：先枚举当前比赛 $i$ 和中转比赛 $j$，那么从后往前枚举，记录后缀新比赛中最靠前的排名位置，然后记录下来。

### 多次转移：倍增

显然 $q$ 次询问，每次询问暴力是 $\operatorname{O}(nq)$ 的，我们接受不了。

考虑倍增。

设 $nxt_{i,j,k}$ 表示从 $i$ 位置出发，经过 $j$ 步，到达的人在第 $k$ 次比赛中的最小排名。

那么转移非常简单：设这次比赛为 $j$，经过 $len$ 步。上一次比赛为 $k$。

那么 $nxt_{i,len,j}=\min(nxt_{i,len-1,k},nxt_{i,len,j})$。

对于询问，我们从点 $u$ 开始，记录 $lst$ 状态和 $now$ 新状态。每一次，我们先计算更新之后的状态 $now$。如果更新之后仍然无法满足条件，那么就把 $lst$ 更新为 $now$。

如果你发现答案到了最大值仍然无法满足条件，输出 $-1$ 即可。

否则，输出 $ans+2$，因为我们还需要计算开头和结尾。

### Code

```
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
int n,q,m;
int nxt[N][20][6],a[N][6],pl[N][6];
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			scanf("%d",&a[j][i]);
			pl[a[j][i]][i]=j;
		} 
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			nxt[j][0][i]=n+1;
		}
		for(int j=1;j<=m;j++){
			int lst=n+1;
			for(int k=n;k>=1;k--){
				lst=min(lst,pl[a[k][j]][i]);
				nxt[a[k][j]][0][i]=min(nxt[a[k][j]][0][i],lst);
			}
		}
	} 
	for(int len=1;len<=19;len++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				nxt[i][len][j]=n+1;
			}
			for(int j=1;j<=m;j++){
				for(int k=1;k<=m;k++){
					nxt[i][len][j]=min(nxt[i][len][j],nxt[a[nxt[i][len-1][k]][k]][len-1][j]);
				}
			}
		}
	}
	scanf("%d",&q);
	for(int u,v;q;q--){
		scanf("%d%d",&u,&v);
		int fl=0;
		for(int j=1;j<=m;j++){
			if(pl[u][j]<pl[v][j]){
				fl=1;
				break;
			}
		}
		if(fl){
			printf("1\n");
			continue;
		}
		int lst[6],now[6],ans=0;
		for(int j=1;j<=m;j++){
			lst[j]=pl[u][j];
		}
		for(int st=19;st>=0;st--){
			fl=0;
			for(int j=1;j<=m;j++){
				now[j]=n+1;
			}
			for(int j=1;j<=m;j++){
				for(int k=1;k<=m;k++){
					now[j]=min(now[j],nxt[a[lst[k]][k]][st][j]);
				}
			}
			for(int j=1;j<=m;j++){
				if(now[j]<=pl[v][j]){
					fl=1;
					break;
				}
			}
			if(!fl){
				ans=ans+(1<<st);
				for(int j=1;j<=m;j++)lst[j]=now[j];
			}
		}
		if(ans==1048575)printf("-1\n");
		else printf("%d\n",ans+2);
	}
}
```
