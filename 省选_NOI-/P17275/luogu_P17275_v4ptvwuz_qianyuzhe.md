## 题意简述

求树的所有直径的颜色数之和。

## 题目分析

以下路径“长度”遵循题目定义，指**路径上的边数**。

::::success[观察一]{open}
**若直径长度为偶数，则所有直径共中点；若直径长度为奇数，则所有直径共中边。**

证明：以直径长度为偶数为例，若有两条直径不共中点，则从一条直径的端点到其中点到另一条直径的中点到其端点是一条更长的路径，矛盾。直径长度为奇数同理。
::::

先考虑直径长度为偶数的情形。我们以任一直径的中点 $r$ 为根求出每个点的深度，那么所有直径都是连接 $r$ 的两个不同儿子子树内最深叶子的路径，称这样的叶子为**好叶子**。

::::success[观察二]{open}
**对于每种颜色，当且仅当没有与其同色的祖先时保留其颜色，则根链上每种颜色最多出现一次。**

证明：显然。
::::

那么直径上的一种颜色要么出现一次，要么出现 $2$ 次。出现 $1$ 次时，我们直接枚举出现的点，将答案加上与其在 $r$ 的不同儿子的子树内的根链上没有同色点的好叶子数量。出现 $2$ 次时，我们枚举出现的点，将答案加上与其在 $r$ 的不同儿子的子树内的根链上有同色点的好叶子数量除以 $2$。特殊处理 $r$ 的颜色。

预处理一下子树内好叶子的数量、每种颜色对应结点的子树内的好叶子数量和即可线性求出上述问题答案。

直径长度为奇数时，我们直接把中边断开，用一个虚点向原中边端点连边，即可转化为直径长度为偶数的情形。

时空复杂度均为线性。

## 代码

代码是边睡边写的，较为丑陋。

::::success[code]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
long long teamfulness(int n,int k,vector<int>a,vector<int>u,vector<int>v){
	#define int long long
	int i,x=0,y=0,z=0,s=0,t=0;
	vector<int>d(n+5,0),f(n+5,0),g(n+5,0),h(n+5,0),w(n+5,0),e[n+5],b[n+5];
	for(i=0;i<n-1;i++){
		e[u[i]+1].push_back(v[i]+1);
		e[v[i]+1].push_back(u[i]+1);
	}
	function<void(int,int)>dfs=[&](int x,int y)->void{
		d[x]=d[f[x]=y]+1;
		g[a[x-1]]++;
		for(auto i:e[x]){
			if(i!=y){
				dfs(i,x);
				w[x]+=w[i];
			}
		}
		if(g[a[x-1]]==1){
			h[a[x-1]]+=w[x];
			b[z].push_back(x);
		}
		g[a[x-1]]--;
	};
	dfs(1,0);
	for(i=1;i<=n;i++)if(d[i]>d[x])x=i;
	dfs(x,0);
	for(i=1;i<=n;i++)if(d[i]>d[y])y=i;
	if(d[y]&1){
		for(i=d[y]/2;i--;)y=f[y];
		g:dfs(y,0);
		for(x=i=1;i<=n;i++)x=max(x,d[i]);
		for(i=1;i<=n;i++)if(i!=y&&(w[i]=d[i]==x))w[y]++;
		g[a[y-1]]=1;
		b[0].clear();
		for(auto i:e[y]){
			dfs(i,y);
			z++;
		}
		for(i=1;i<=n;i++)g[i]=0;
		for(i=0;i<e[y].size();i++){
			if(a[y-1]<k)t+=w[e[y][i]]*(w[y]-w[e[y][i]]);
			for(auto j:b[i])g[a[j-1]]+=w[j];
			for(auto j:b[i]){
				s+=g[a[j-1]]*(w[y]-h[a[j-1]]-w[e[y][i]]+g[a[j-1]]);
				t+=g[a[j-1]]*(h[a[j-1]]-g[a[j-1]]);
				g[a[j-1]]=0;
			}
		}
		return s+t/2;
	}else{
		for(i=d[y]/2-1;i--;)y=f[y];
		a.push_back(k);
		e[++n]={y,f[y]};
		for(auto&i:e[y])if(i==f[y])i=n;
		for(auto&i:e[f[y]])if(i==y)i=n;
		y=n;
		goto g;
	}
	#undef int
}
```
::::
