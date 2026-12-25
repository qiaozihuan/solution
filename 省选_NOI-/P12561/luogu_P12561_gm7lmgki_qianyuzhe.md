## 题意简述

给定大小为 $n\times m$ 的矩阵 $A=\{a_{i,j}\}$，定义以位置 $(x,y)$ 为起点、大小为 $k$ 的**三角形**为：从 $(x,y)$ 出发，通过**向上**或**向右**移动不超过 $k-1$ 步所能到达的所有点的集合。

对于每个满足 $k\le x\le n,1\le y\le m-k+1$ 的位置 $(x,y)$，需要求出以下两个值：
- 以 $(x,y)$ 为起点的大小为 $k$ 的三角形中的最大值；
- 该最大值在三角形中出现的次数。

## 题目分析

考虑 DP。设 $dp1_{k,i,j}$ 表示以 $(i,j)$ 为起点的大小为 $k$ 的三角形中的最大值，$dp2_{k,i,j}$ 表示以 $(i,j)$ 为起点的大小为 $k$ 的三角形中的最大值在三角形中出现的次数。

发现一个大小为 $k$ 三角形可以分成四部分：

|$\color{red}3$||||
|:-:|:-:|:-:|:-:|
|$\color{red}3$|$\color{red}3$|||
|$\color{orange}1$|$\color{green}2$|$\color{blue}4$||
|$\color{orange}1$|$\color{orange}1$|$\color{blue}4$|$\color{blue}4$|

其中 $1,2,3,4$ 四部分大小分别为 $\lfloor\frac{k+1}{2}\rfloor,\lfloor\frac{k-1}{2}\rfloor,\lfloor\frac{k}{2}\rfloor,\lfloor\frac{k}{2}\rfloor$。

于是考虑倍增。定义以位置 $(x,y)$ 为起点、大小为 $k$ 的**反三角形**为：从 $(x,y)$ 出发，通过**向下**或**向左**移动不超过 $k-1$ 步所能到达的所有点的集合。类似地定义 $dp3_{k,i,j}$ 和 $dp4_{k,i,j}$ 表示反三角形中最大值及其出现次数。

于是有：

$\begin{cases}dp1_{k,i,j}=\max\{dp1_{\lfloor\frac{k+1}{2}\rfloor,i,j},dp3_{\lfloor\frac{k-1}{2}\rfloor,i-\lfloor\frac{k-1}{2}\rfloor,j+\lfloor\frac{k-1}{2}\rfloor},dp1_{\lfloor\frac{k}{2}\rfloor,i-\lfloor\frac{k+1}{2}\rfloor,j},dp1_{\lfloor\frac{k}{2}\rfloor,i,j+\lfloor\frac{k+1}{2}}\rfloor\}\\dp2_{k,i,j}=[dp1_{\lfloor\frac{k+1}{2}\rfloor,i,j}=dp1_{k,i,j}]dp2_{\lfloor\frac{k+1}{2}\rfloor,i,j}+[dp3_{\lfloor\frac{k-1}{2}\rfloor,i-\lfloor\frac{k-1}{2}\rfloor,j+\lfloor\frac{k-1}{2}\rfloor}=dp1_{k,i,j}]dp4_{\lfloor\frac{k-1}{2}\rfloor,i-\lfloor\frac{k-1}{2}\rfloor,j+\lfloor\frac{k-1}{2}\rfloor}+[dp1_{\lfloor\frac{k}{2}\rfloor,i-\lfloor\frac{k+1}{2}\rfloor,j}=dp1_{k,i,j}]dp2_{\lfloor\frac{k}{2}\rfloor,i-\lfloor\frac{k+1}{2}\rfloor,j}+[dp1_{\lfloor\frac{k}{2}\rfloor,i,j+\lfloor\frac{k+1}{2}\rfloor}=dp1_{k,i,j}]dp2_{\lfloor\frac{k}{2}\rfloor,i,j+\lfloor\frac{k+1}{2}\rfloor}\}\\dp3_{k,i,j}=\max\{dp3_{\lfloor\frac{k+1}{2}\rfloor,i,j},dp1_{\lfloor\frac{k-1}{2}\rfloor,i+\lfloor\frac{k-1}{2}\rfloor,j-\lfloor\frac{k-1}{2}\rfloor},dp3_{\lfloor\frac{k}{2}\rfloor,i+\lfloor\frac{k+1}{2}\rfloor,j},dp3_{\lfloor\frac{k}{2}\rfloor,i,j-\lfloor\frac{k+1}{2}\rfloor}\}\\dp4_{k,i,j}=[dp3_{\lfloor\frac{k+1}{2}\rfloor,i,j}=dp3_{k,i,j}]dp4_{\lfloor\frac{k+1}{2}\rfloor,i,j}+[dp1_{\lfloor\frac{k-1}{2}\rfloor,i+\lfloor\frac{k-1}{2}\rfloor,j-\lfloor\frac{k-1}{2}\rfloor}=dp1_{k,i,j}]dp2_{\lfloor\frac{k-1}{2}\rfloor,i+\lfloor\frac{k-1}{2}\rfloor,j-\lfloor\frac{k-1}{2}\rfloor}+[dp3_{\lfloor\frac{k}{2}\rfloor,i+\lfloor\frac{k+1}{2}\rfloor,j}=dp3_{k,i,j}]dp4_{\lfloor\frac{k}{2}\rfloor,i+\lfloor\frac{k+1}{2}\rfloor,j}+[dp3_{\lfloor\frac{k}{2}\rfloor,i,j-\lfloor\frac{k+1}{2}\rfloor}=dp3_{k,i,j}]dp4_{\lfloor\frac{k}{2}\rfloor,i,j-\lfloor\frac{k+1}{2}\rfloor}\}\end{cases}$

边界情况为：

$\begin{cases}dp1_{0,i,j}=0\\dp2_{0,i,j}=0\\dp3_{0,i,j}=0\\dp4_{0,i,j}=0\\dp1_{1,i,j}=a_{i,j}\\dp2_{1,i,j}=1\\dp3_{1,i,j}=a_{i,j}\\dp4_{1,i,j}=1\end{cases}$

注意到求 $dp_k$ 时我们只关心 $dp_{\frac{k+1}{2}}$ 和 $dp_{\frac{k+1}{2}}$ 这两维的值，所以可以把需要计算的维度从小到大依次计算，再用滚动数组优化一下即可做到时间复杂度 $O(nm\log k)$，空间复杂度 $O(nm)$。

## 代码

```cpp
#include<bits/stdc++.h> 
using namespace std;
int n,m,k,i,j,p[2005],dp1[5][2005][2005],dp2[5][2005][2005],dp3[5][2005][2005],dp4[5][2005][2005];
bool f[2005];
vector<int>v;
void dfs(int k){
	if(f[k])return;
	f[k]=1;
	v.push_back(k);
	dfs((k+1)/2);
	dfs((k-1)/2);
}
void solve(int k){
	int i,j;
	for(i=k;i<=n;i++){
		for(j=1;j+k-1<=m;j++){
			dp1[p[k]][i][j]=max({dp1[p[(k+1)/2]][i][j],dp3[p[(k-1)/2]][i-(k-1)/2][j+(k-1)/2],dp1[p[k/2]][i-(k+1)/2][j],dp1[p[k/2]][i][j+(k+1)/2]});
			dp2[p[k]][i][j]=0;
			if(dp1[p[(k+1)/2]][i][j]==dp1[p[k]][i][j])dp2[p[k]][i][j]+=dp2[p[(k+1)/2]][i][j];
			if(dp3[p[(k-1)/2]][i-(k-1)/2][j+(k-1)/2]==dp1[p[k]][i][j])dp2[p[k]][i][j]+=dp4[p[(k-1)/2]][i-(k-1)/2][j+(k-1)/2];
			if(dp1[p[k/2]][i-(k+1)/2][j]==dp1[p[k]][i][j])dp2[p[k]][i][j]+=dp2[p[k/2]][i-(k+1)/2][j];
			if(dp1[p[k/2]][i][j+(k+1)/2]==dp1[p[k]][i][j])dp2[p[k]][i][j]+=dp2[p[k/2]][i][j+(k+1)/2];
		}
	}
	for(i=1;i+k-1<=n;i++){
		for(j=k;j<=m;j++){
			dp3[p[k]][i][j]=max({dp3[p[(k+1)/2]][i][j],dp1[p[(k-1)/2]][i+(k-1)/2][j-(k-1)/2],dp3[p[k/2]][i+(k+1)/2][j],dp3[p[k/2]][i][j-(k+1)/2]});
			dp4[p[k]][i][j]=0;
			if(dp3[p[(k+1)/2]][i][j]==dp3[p[k]][i][j])dp4[p[k]][i][j]+=dp4[p[(k+1)/2]][i][j];
			if(dp1[p[(k-1)/2]][i+(k-1)/2][j-(k-1)/2]==dp3[p[k]][i][j])dp4[p[k]][i][j]+=dp2[p[(k-1)/2]][i+(k-1)/2][j-(k-1)/2];
			if(dp3[p[k/2]][i+(k+1)/2][j]==dp3[p[k]][i][j])dp4[p[k]][i][j]+=dp4[p[k/2]][i+(k+1)/2][j];
			if(dp3[p[k/2]][i][j-(k+1)/2]==dp3[p[k]][i][j])dp4[p[k]][i][j]+=dp4[p[k/2]][i][j-(k+1)/2];
		}
	}
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>k;
	for(i=p[1]=1;i<=n;i++){
		for(j=1;j<=m;j++){
			cin>>dp1[1][i][j];
			dp3[1][i][j]=dp1[1][i][j];
			dp2[1][i][j]=dp4[1][i][j]=1;
		}
	}
	dfs(k);
	sort(v.begin(),v.end());
	v.end()=unique(v.begin(),v.end());
	j=1;
	for(auto i:v){
		if(i>1){
			p[i]=(j=(j+1)%5);
			solve(i);
		}
	}
	for(i=k;i<=n;i++){
		for(j=1;j+k-1<=m;j++)cout<<dp1[p[k]][i][j]<<' ';
		cout<<'\n';
	}
	for(i=k;i<=n;i++){
		for(j=1;j+k-1<=m;j++)cout<<dp2[p[k]][i][j]<<' ';
		cout<<'\n';
	}
}
```
