# Dilworth 定理好题

## 1.分析：

前置知识：[Dilworth 定理](https://oi-wiki.org/math/order-theory/#dilworth-%E5%AE%9A%E7%90%86%E4%B8%8E-mirsky-%E5%AE%9A%E7%90%86)。

本题给定的 DAG 可以抽象为偏序集，求最少需要多少个工人即求最长的反链长度。

![](https://cdn.luogu.com.cn/upload/image_hosting/n4vhxjc5.png)

画出样例，可以发现最长反链长度为 $8$。

这时候就已经可以直接用匹配或者网络流做了。

由于给定的是一张平面图，图的性质比较特殊，我们考虑更加优秀的做法。

我们发现一个神奇的性质：**对于最长反链中相邻两条链，它们一定分别是一个面的左右界的一条边**。

举个例子，$1\rightarrow 2\rightarrow 9 \rightarrow10$ 与 $1\rightarrow 4\rightarrow 6\rightarrow 10$ 分别为它们围成的“面”的左右界。由于所有的点都可以由 $1$ 出发到达，并都可以到 $n$，可以证明**任何面都有唯一的左右界且左右界对应的两条链有相同的起点和终点**。

于是我们考虑 dp。设 $f_i$ 表示当前反链到第 $i$ 条边的答案。可以得到转移 $f_i \leftarrow \max\{f_j\}+1$，$j\in$ 以 $i$ 为某个面右界中一条边的左界的边的集合。即就是用左界中的边的最大值 $+1$ 转移给右界上的每一条边。最终答案就是 $\max\{f_i\}$。

## 2.细节：

我们考虑实现这个 dp。

![](https://cdn.luogu.com.cn/upload/image_hosting/8w4tb3yz.png)

这是样例对应的每个 $f_i$。紫色路径即为最长反链。

我们充分利用“**左右界对应的两条链有相同的起点和终点**”这个性质。因为题目是按照每个点所连的边从左到右给定，因此直接按顺序 dfs。定义两个标记数组 $vis_i$ 与 $flag_i$ 分别表示当前点是否被访问过以及是否正在访问中。可以发现每次 $flag_i$ 为 $true$ 的点构成了从 $1$ 到当前节点的一条链。同时定义一个 $lst_i$ 数组，表示 $i$ 号节点最后一次是由哪个节点到达的。

当每次访问到 $vis_i$ 已经为 $true$ 的点时，说明有一条左界形成的链可以来更新。假设当前在 $x$，发现其指向的 $y$ 已经访问过，那么 $y$ 就是当前要更新的右界与用来更新的左界形成的面的低端节点。那么我们只需要找到顶端节点即可。暴力从 $y$ 沿着之前的路径向上跳，每次 $y \leftarrow lst_y$ 即可，直到 $flag_y$ 为 $true$，说明找到了顶端节点。跳的同时记录每条边的 $f$ 的最大值用于转移。接着从将 $lst_y$ 改为 $x$，从 $y$ 接着向上跳直到跳到顶端，进行转移即可。

由于每条边最多同时作为一个面的左界和另一个面的右界，所以每条边至多在暴力跳的过程中跳 $2$ 次，时间复杂度 $\mathcal O(n+m)$，理论上这题可以加强数据。

## 3.代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,lst[5005],f[5005],ans;
bool flag[5005],vis[5005];
vector<int> g[5005];
void dfs(int x){
	flag[x]=vis[x]=1;//进来都打上标记
	f[x]=1;//初始化，其实只对最左边的边赋初值是有意义的
	for(int y:g[x]){
		if(!vis[y]){
			lst[y]=x;//如果没走过就走
			dfs(y);
		}
		else{
			int yy=y,ma=0;
			while(!flag[yy]){
				ma=max(ma,f[yy]);
				yy=lst[yy];
			}
			int xx=y;
			lst[y]=x;//记得在这里再将lst[y]修改，这样两次往上跳一次是上次的，也就是左界，一次是这次的，就是右界
			while(xx!=yy){
				f[xx]=ma+1;
				xx=lst[xx];
			}
		}
	}
	flag[x]=0;//只将flag标记改为0
}
int main(){
	cin>>n;
	for(int i=1;i<n;i++){
		int k,x;
		scanf("%d",&k);
		for(int j=1;j<=k;j++){
			scanf("%d",&x);
			g[i].push_back(x);
		}
	}
	dfs(1);
	for(int i=1;i<=n;i++){
		ans=max(ans,f[i]);
	}
	cout<<ans;
	return 0;
}
```
