场切了，用的是一个非常神秘的做法，也不知道是怎么想出来的，似乎与现在的所有题解都不一样。

首先，因为要求路径最短，每次尽量向右跳显然是最优的。

同时，对于一个双径岛屿对，两条路径中只有一个点不一样。

简单证明一下，假设 $a\to b$ 有这样两条路径：$a\to c\to d\to b$ 和 $a\to e\to f\to b$。钦定 $c<e$，那么 $e$ 一定能够到达 $d$，则一定会有第三条合法路径 $a\to e\to d\to b$，这样就不是双径岛屿对了。

我们考虑倒推，设 $las_i$ 表示从 $i$ 向左能跳到的最远点。

状态设计比较神奇，好像不太解释的清为什么这样设计：

- $f_{1,i}$：终点为 $i$，有且仅有一条最短路径，不能在同样的步数内到达 $i+2$ 的起点数。

- $g_{1,i}$：终点为 $i$，有且仅有一条最短路径，不能在同样的步数内到达 $i+1$ 的起点数。

- $f_{2,i}$：终点为 $i$，有且仅有两条最短路径的起点数。

- $g_{2,i}$：终点为 $i$，有且仅有两条最短路径，不能在同样的步数内到达 $i+1$ 的起点数。

以上的所有起点都是包含 $i$ 本身的。

转移有非常复杂的分类讨论：

$$
f_{1,i}=\max(0,\min(i,las_{i+2})-las_i-1)+1+[a_{las_i}+d<a_{i+2}]\cdot g_{1,las_i}
$$

在 $las_i$ 和 $las_{i+2}$ 之间的点都可以一步跳到 $i$，但不能一步跳到 $i+2$，$i$ 本身到自己的步数为 $0$，也要加上。如果 $las_i$ 不能一步跳到 $i+2$，则还要加上 $g_{1,las_i}$，因为如果能在相同的步数内跳到 $las_i$ 和 $las_i+1$，两者显然都能一步跳到 $i$，这样就有两条路径了。

$$
g_{1,i}=\max(0,\min(i,las_{i+1})-las_i-1)+1+[a_{las_i}+d<a_{i+1}]\cdot g_{1,las_i}
$$

与第一个转移类似，只是将不能到达 $i+2$ 的限制换成了不能到达 $i+1$。

$$
f_{2,i}=f_{1,las_i}-g_{1,las_i}+g_{2,las_i}
$$

如果两条路径中不同的点是 $las_i$ 和 $las_{i}+1$，那就是要在相同的步数中走到这两个点，且不能走到 $las_{i}+2$，也就是 $f_{1,las_i}-g_{1,las_i}$。不同的点也可以在 $las_i$ 前面，但这就要求不能出现新的分支，否则会有大于两条路径，那么就是加上 $g_{2,las_i}$。

$$
g_{2,i}=[a_{las_i}+d<a_{i+1}]\cdot g_{2,las_i}+[a_{las_i+1}+d<a_{i+1}]\cdot(f_{1,las_i}-g_{1,las_i})
$$

加上的东西其实和第三个转移是一样的，但是有更加严格的限制，也就是无法在同样步数内跳到 $i+1$。

如果 $las_i=i$，需要特殊处理一下，直接令 $f_{1,i}=g_{1,i}=1,f_{2,i}=g_{2,i}=0$ 即可。

统计答案也是容易的，直接对 $f_2$ 求和即可。

这样就做完了，时间复杂度 $O(n)$。可能有点抽象，不知道有没有讲清楚，建议自己画图，帮助理解。

:::info[赛后复现的代码，能够通过洛谷数据]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+5,inf=4e18;
int c,t,n,d,a[N],las[N],f1[N],g1[N],f2[N],g2[N];
signed main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>c>>t;
	while(t--){
		cin>>n>>d;
		for(int i=1;i<=n;i++){
			cin>>a[i];
		}
		for(int i=1,j=1;i<=n;i++){
			while(a[j]+d<a[i]){
				j++;
			}
			las[i]=j;
		}
		las[n+1]=las[n+2]=n+1;
		a[n+1]=a[n+2]=inf;
		for(int i=1;i<=n;i++){
			if(las[i]==i){
				f1[i]=g1[i]=1;
				f2[i]=g2[i]=0;
				continue;
			}
			f1[i]=max(0ll,min(i,las[i+2])-las[i]-1)+1;
			if(a[las[i]]+d<a[i+2]){
				f1[i]+=g1[las[i]];
			}
			g1[i]=max(0ll,min(i,las[i+1])-las[i]-1)+1;
			if(a[las[i]]+d<a[i+1]){
				g1[i]+=g1[las[i]];
			}
			f2[i]=f1[las[i]]-g1[las[i]]+g2[las[i]];
			g2[i]=0;
			if(a[las[i]]+d<a[i+1]){
				g2[i]+=g2[las[i]];
			} 
			if(a[las[i]+1]+d<a[i+1]){
				g2[i]+=f1[las[i]]-g1[las[i]];
			}
		}
		int ans=0;
		for(int i=1;i<=n;i++){
			ans+=f2[i];
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
:::
