## 前言
题解区已经有的题解都是什么牛魔，建议全部撤下。
## 思路
考虑一个和恒颓人贴贴的暂颓人，他最后肯定要颓废，然后剩下的人只要最开始全在卷就可以一直卷下去。那么我们可以发现如果交换，我们一定将一个恒颓人旁边的人换成暂卷人。

所以转化题意看起来是这样的：

- 给定两个序列 $a_i,b_i$，一个常数 $c$ 和步数限制 $k$。
- 每一步可以将 $c-1$，然后将 $a_i\leftarrow b_i$。
- 每一步也可以将 $a_i\neq 0$ 进行 $a_i\leftarrow b_i$。
- 每一步也可以将 $a_i\neq 0$ 进行 $a_i\leftarrow 0$，$a_j\leftarrow b_j$。

然后这个好像没法简单贪，考虑流一下，这个还是简单的。

最后把流的部分变成模拟费用流就完了，决策只有四种：

- 将 $x$ 选为 $a_x\leftarrow b_x$。
- 将 $x$ 牺牲掉，使某个 $a_y=0$ 选为 $a_y\leftarrow b_y$。
- 将 $x$ 代替 $y$ 牺牲掉。

维护三类决策就做完了，时间复杂度 $O(n\log n)$ 或 $O(n)$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
   int s=0,w=1;
   char ch=getchar();
   while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
   while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
   return s*w;
}
int a[2000003];
int A[2000003],B[2000003],nf;
int v[2000003];
signed main()
{
	int n=read(),m=read(),ans=0;
	for(int i=1; i<=n; ++i) a[i]=read(),ans+=(a[i]==1);
	priority_queue<int> g;
	for(int i=2,j=1; i<=n; ++i) if(a[i]<=2)
	{
		int S=0,fir=0;
		for(int k=j+1; k<i; ++k)
			if(a[k]==3) ++S;
		if(S==0){g.push(i-j-1),j=i;continue;}
		if(a[i]==2)	for(int k=i-1; a[k]==4; --k) ++fir;
		else for(int k=j+1; a[k]==4; ++k) ++fir;
		A[++nf]=fir,B[nf]=i-j-fir-1;
		for(int i=1; i<S; ++i) ++nf;
		ans+=i-j-fir-1,j=i;
	}
	priority_queue<pair<int,int>> qa,qb,qab;
	m=min(m,nf);
	for(int i=1; i<=nf; ++i)
		qa.push({A[i],i}),qb.push({-B[i],i});
	while(m--)
	{
		while(!qa.empty()&&v[qa.top().second]) qa.pop();
		while(!qb.empty()&&v[qb.top().second]) qb.pop();
		int v1=-1,v2=-1;
		if(!qa.empty()) v1=qa.top().first;
		if(!qb.empty()&&!g.empty()) v2=qb.top().first+g.top();
		if(v1<0&&v2<0) break;
		ans+=max(v1,v2);
		if(v1>=v2) v[qa.top().second]=2;
		else v[qb.top().second]=1,
		g.pop(),g.push(A[qb.top().second]+B[qb.top().second]);
	}
	puts("HaitangSuki");
	return 0;
}
```
