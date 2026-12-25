[原题传送门](https://www.luogu.com.cn/problem/P3576)

## 题意

一棵树，在每个叶子结点都会有 $g $ 个蚁群**依次**进入，即每个时刻树上只有一个蚁群。

蚁群在某个节点时，若该节点连有 $d$ 条道路，则蚁群会分散成 $d$ 组向前行进（**向下取整**）。

在第一条路径上有一只食蚁兽，假如在这条路径上有 $k$ 只蚂蚁经过，这些蚂蚁会被吃掉，求最终食蚁兽能吃掉几只蚂蚁


## 思路

如果暴力模拟 $g$ 群蚂蚁行进的过程，显然会 T 飞,但是似乎无法在暴力的基础上优化

正难则反，我们考虑**倒推**，从食蚁兽所在的边开始推

对于每个节点记录两个值 

$dpl_u$ 表示想让食蚁兽吃掉蚂蚁，该节点上**最少**有几只蚂蚁

$dph_u$ 表示想让食蚁兽吃掉蚂蚁，该节点上**最多**有几只蚂蚁

得到转移方程

$dpl_v=dpl_u\cdot d$

$dph_v=(dph_u+1)\cdot d-1$

其中 $d$ 表示节点 $u$ 的儿子个数

我们通过 BFS 得到所有点的两个 dp 值，并提前将 $m$ 数组排序（方便后边的二分）

然后对于每个叶子节点，用  upper_bound  分别查找到 $dph$ 和 $dpl$ 的位置并作差，即可求得在所有蚁群中有多少满足条件，即可以让食蚁兽吃掉，再乘上 $k$ 求得最终的答案

**注意：**

因为~~食蚁兽比较能吃~~数据范围比较大，**要开 long long**

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,g,k;
int rt1,rt2;
int a[1000005];
vector<int>e[1000005];
long long dp_l[1000005],dp_h[1000005];
long long ans;
void dfs(int u,int pa){
	int d=e[u].size();
	d--;//减去与父亲的连边 
	for(int i=0;i<e[u].size();i++){
		int v=e[u][i];
		if(v==pa)continue;
		dp_l[v]=dp_l[u]*d;
		dp_h[v]=(dp_h[u]+1)*d-1;
		//状态转移 
		dfs(v,u);
	}
	if(d==0){
		ans+=(upper_bound(a+1,a+g+1,dp_h[u])-lower_bound(a+1,a+g+1,dp_l[u]))*k;//统计答案 
	}
	return;
}
int main(){
	scanf("%d%d%d",&n,&g,&k);
	for(int i=1;i<=g;i++)scanf("%d",&a[i]);
	sort(a+1,a+1+g);//排序，以便二分 
	for(int i=1;i<n;i++){
		int u,v;
		scanf("%d%d",&u,&v);
		if(i==1){
			rt1=u,rt2=v;
			e[0].push_back(rt1);
			e[rt1].push_back(0);
			e[0].push_back(rt2);
			e[rt2].push_back(0);
			//将食蚁兽所在边与0点相连，方便后续的处理 
			continue;
		}
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dp_l[0]=k;
	dp_h[0]=k;
	dfs(0,-1);
	printf("%lld",ans);
	return 0;
	//下班~~ 
}
```
