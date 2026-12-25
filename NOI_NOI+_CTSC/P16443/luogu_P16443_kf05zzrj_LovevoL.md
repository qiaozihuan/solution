# 前言

很巧妙的题目，~或许是我不知道这个套路？~

模拟赛 T3，赛时完全不知道这是个图论题。

# Solution

首先我们考虑什么时候无解，由题意知 $B_{i,j}=A_{i,j}+A_{j,i}$ 于是有 $B_{i,j}=B_{j,i}$，$B_{i,i}=2A_{i,i}$，那么显然当 $B_{i,j}\ne B_{j,i}$ 或 $2\nmid B_{i,i}$ 时无解。

考虑 $2\mid B_{i,j}$ 的情况，能够想到令 $A_{i,j}=\frac{B_{i,j}}{2}$ 即可构造一组可行解。

回到 $2\nmid B_{i,j}$ 的情况，我们考虑先令 $A_{i,j}=A_{j,i}=\lfloor \frac{B_{i,j}}{2} \rfloor$，那么此时 $A_{i,j}+A_{j,i}=B_{i,j}-1$，为了使 $A_{i,j}+A_{j,i}=B_{i,j}$，我们要选择 $A_{i,j}$ 或者 $A_{j,i}$ 使其 $+1$，并且所有选择选完之后仍需保证 $\left\lfloor \frac{1}{2}\sum\limits_{i=1}^n B_{i,j}\right\rfloor \le \sum\limits_{i=1}^n A_{i,j} \le \left\lceil \frac{1}{2}\sum\limits_{i=1}^n B_{i,j} \right\rceil$ 和 $\left\lfloor \frac{1}{2}\sum\limits_{j=1}^n B_{i,j} \right\rfloor \le \sum\limits_{j=1}^n A_{i,j} \le \left\lceil \frac{1}{2}\sum\limits_{j=1}^n B_{i,j} \right\rceil$。



首先给出一个结论，只需考虑列的满足，行可以自动满足，感性理解就是对于 $A_{i,j}$ 和 $A_{j,i}$，要么是 $i$ 行 $+1$，和 $j$ 列 $+1$；要么是 $j$ 行 $+1$，和 $i$ 列 $+1$，永远是相对的，上述结论可得。

那么若我们给 $A_{i,j}+1$，第 $i$ 列就会 $+1$，第 $i,j$ 列就会产生 $1$ 的差值，根据上面，我们的任务是让这个差值尽可能为 $0$。

然后是一个经典的技巧，把此处的选择 $+1$ 视作给一条无向边赋方向。

考虑对于一个 $2\nmid B_{i,j}$，连边 $(i,j)$，然后令 **将这条边的方向指向 $i$** 的含义为 **使 $i$ 列赋值 $+1$**。

然后来推下式子，原来第 $i$ 行要求尽量接近的总和为：

$$
\left\lfloor \sum_{j=1}^{n} \frac{B_{i,j}}{2} \right\rfloor
$$

或：

$$
\left\lceil \sum_{j=1}^{n} \frac{B_{i,j}}{2} \right\rceil
$$

设有 $d_i$ 个 $B_{i,j}$ 满足 $2 \nmid B_{i,j}$，那么有：

$$
\sum_{j=1}^n \left\lfloor \frac{B_{i,j}}{2} \right\rfloor=\frac{\sum_{j=1}^n B_{i,j} - d_i}{2}
$$

注意这里 $d_i$ 的含义，根据上面，$d_i$ 即为点 $i$ 的度，假设 $i$ 点的入度为 $\text{in}_i$，那么最终第 $i$ 列的值就为：

$$
\sum_{j=1}^n \left\lfloor \frac{B_{i,j}}{2} \right\rfloor+\text{in}_i=\frac{\sum_{j=1}^n B_{i,j} - d_i}{2}+\text{in}_i
$$

于是我们的目标是使得：

$$
\frac{\sum_{j=1}^n B_{i,j} - d_i}{2}+\text{in}_i= \left\lfloor \frac{\sum_{j=1}^{n}B_{i,j}}{2} \right\rfloor
$$

或：

$$
\frac{\sum_{j=1}^n B_{i,j} - d_i}{2}+\text{in}_i= \left\lceil \frac{\sum_{j=1}^{n}B_{i,j}}{2} \right\rceil
$$

也就是尽可能使得：

$$
2\text{in}_i=d_i
$$

注意到这个玩意的形式，出度等于入度，于是联想到欧拉回路。

但是有可能存在度数为奇数的情况，如何处理？

注意到这是一个图，那么度数一定是偶数，所以度数为奇数的点一定是偶数个。

考虑建一个虚点与所有度数是奇数的点相连那么这样就能使所有点的度数为偶数，存在欧拉回路。

然后跑欧拉回路即可求出答案。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define mod 998244353
#define inf 1e9
using namespace std;
const int maxn=2e3+210;

vector<pair<int,int>> edge[maxn]; 

int T,n,B[maxn][maxn],d[maxn],cur[maxn],A[maxn][maxn]; bool judge;

void dfs(int u){
	for(int i=cur[u]+1;i<(int)edge[u].size();i=cur[u],i++){
		cur[u]=i; 
		if(edge[u][i].first!=inf)
			edge[edge[u][i].first][edge[u][i].second].first=inf,
			A[u][edge[u][i].first]++,
			dfs(edge[u][i].first);
	}
}

signed main(){
	YUANSHEN QIDONG
//	freopen("split.in","r",stdin);
//	freopen("split.out","w",stdout);
	cin>>T;
	while(T--){
		cin>>n; judge=false;
		for(int i=0;i<=n;i++)cur[i]=-1,edge[i].clear(),d[i]=0;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)cin>>B[i][j];
		for(int i=1;i<=n;i++)if(B[i][i]%2==1)judge=true;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)if(B[i][j]!=B[j][i])judge=true;
		if(judge){cout<<"No"<<endl; continue;}
		for(int i=1;i<=n;i++)
			for(int j=i+1;j<=n;j++)
				if(B[i][j]%2==1)edge[i].push_back({j,edge[j].size()}),edge[j].push_back({i,edge[i].size()-1}),d[j]++,d[i]++;
		for(int i=1;i<=n;i++)if(d[i]%2==1)edge[0].push_back({i,edge[i].size()}),edge[i].push_back({0,edge[0].size()-1});
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)A[i][j]=B[i][j]/2;
		for(int i=1;i<=n;i++)dfs(i);
		cout<<"Yes"<<endl;
		for(int i=1;i<=n;i++,cout<<endl)
			for(int j=1;j<=n;j++)cout<<A[i][j]<<" ";
	}
	return 0;
}
```
