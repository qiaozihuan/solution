### 题目分析

~~VP 了这场比赛，感觉 T4 比 T2 简单~~

首先我们考虑把询问挂在右端点上跑扫描线，那么如果我们能够维护出对每个 $a_i$ 能让它跑到 $1$ 号点的最右合法左端点 $pos_i$，就可以配合树状数组简单维护答案。具体地来说，每次扫到右端点 $r$ 就更新 $a_r$ 对应左端点，查询就是查合法最右左端点 $\ge l$ 的 $a_i$ 个数。

考虑如何求 $pos_i$。我们对于一个 $a_i$，我们对于它所有出边连向的 $x$，用值为 $x$ 的 $a_j(j<i)$ 对应的 $pos_j$ 取 $\max$ 更新 $pos_i$。

最简单的思路当然是暴力扫出边更新，而这样在点度数特别大的时候复杂度就会炸。老套路，设一个阈值 $T$，那么度数 $>T$ 的点个数小于 $\frac nT$。对度数 $\le T$ 的点我们暴力被动转移去更新；而对于度数 $>T$ 的点我们采用主动转移。这样的复杂度是 $O(k(\frac nT+T))$，$T=\sqrt n$ 时复杂度最优为 $O(k\sqrt n)$。总时间复杂度 $O((k+q)\log k+m+k\sqrt n)$。

细节不太多，可看代码。就是要注意主动转移要在扫到那个点的时候再更新。

### 代码实现


```cpp
#include<bits/stdc++.h> 
using namespace std;
const int T=300;
int N,m,n,nn,q,P[200010],pos[200010],a[200010],x,y,c[200010],ans[200010],fg[200010];
vector<int>E[200010],BG;
bitset<700>S[200010];
struct node
{
	int x,id;
};
vector<node>Q[200010];
void add(int x,int y)
{
	for(;x;x-=x&-x)
		c[x]+=y;
}
int ask(int x)
{
	int res=0;
	for(;x<=n;x+=x&-x)
		res+=c[x];
	return res;
}
int main()
{
	scanf("%d%d%d%d%d",&N,&N,&m,&n,&q);
	for(int i=1;i<=m;i++)
	{
		scanf("%d%d",&x,&y);
		E[x].push_back(y);
	}
	for(int i=1;i<=N;i++)
		if(E[i].size()>T)
			BG.push_back(i);
	nn=BG.size();
	for(int i=0;i<nn;i++)
		for(int x:E[BG[i]])
			S[x][i]=1;
	for(int i=1;i<=n;i++)
	{
		P[1]=i;
		for(int j=0;j<nn;j++)
			if(S[1][j])
				fg[BG[j]]=max(fg[BG[j]],i);
		scanf("%d",&a[i]);
		if(E[a[i]].size()<=T)
		{		 
			for(int x:E[a[i]])
				pos[i]=max(pos[i],P[x]);
			P[a[i]]=pos[i];
		}
		else
			pos[i]=P[a[i]]=max(P[a[i]],fg[a[i]]);
		for(int j=0;j<nn;j++)
			if(S[a[i]][j])
				fg[BG[j]]=max(fg[BG[j]],pos[i]);
	}
	for(int i=1;i<=q;i++)
	{
		scanf("%d%d",&x,&y);
		Q[y].push_back({x,i});
	}
	memset(P,0,sizeof P);
	for(int i=1;i<=n;i++)
	{
		add(P[a[i]],-1);
		add(P[a[i]]=pos[i],1);
		for(node j:Q[i])
			ans[j.id]=ask(j.x);
	}
	for(int i=1;i<=q;i++)
		printf("%d\n",N-1-ans[i]);
	return 0;
}
```
