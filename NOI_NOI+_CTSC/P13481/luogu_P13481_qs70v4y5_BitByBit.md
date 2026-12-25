此题王走的是八联通的，先考虑四联通的，即每步只能往上下左右走。这个非常的典。棋盘染色后相邻黑点白点连边跑二分图匹配，如果起点是二分图最大匹配必须点则先手必胜，否则后手必胜。

推广到一般图也是对的。如果起点为**最大匹配必须点**则先手必胜，否则后手必胜。
:::info[证明]
先手每次把王移动到最大匹配中的匹配点，则先手每次总是能走一步，而当匹配完以后后手就无法移动了。

从起点开始的任何路径都不会在不在匹配中的顶点结束，因为如果它在一个未匹配的顶点结束，就可以构造出一个匹配数相同但不经过起点的匹配。所以先手总是可以沿着已匹配的边移动。
:::
考虑一般图最大匹配，带花树即可。

官方题解根据网格图给出了一种状压 DP 的写法，复杂度是指数级的，可能只能通过原题的 $180s$ 时限。多项式级别复杂度的图匹配算法轻松爆标。我的带花树只跑了 $10ms$。所以这题要把时限开到 $1s$ 我觉得也是合理的。

贴个代码：
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uint unsigned int
#define ull unsigned long long
#define lll __int128
#define db double
#define ld long double
#define fi first
#define se second
#define endl '\n'
#define ainl inline __attribute__((always_inline))
#define inf 0x3f3f3f3f
#define ninf 0xcfcfcfcf
#define infll 0x3f3f3f3f3f3f3f3f
#define ninfll 0xcfcfcfcfcfcfcfcf
#define start_mtest\
	int tcnt;\
	cin>>tcnt;\
	for(int tcase=1;tcase<=tcnt;tcase++)[&]()\
	{
#define end_mtest\
	}();
#define N 1010
int n,m,matches,dfn;
basic_string<int>G[N];
int F[N],Mch[N],Pre[N],Dfn[N],Vis[N];
deque<int>Q;
void match(int x,int y)
{
	Mch[x]=y;Mch[y]=x;
}
int find(int x)
{
	return F[x]==x?x:F[x]=find(F[x]);
}
int lca(int x,int y)
{
	dfn++;
	while(1)
	{
		x=find(x);
		if(Dfn[x]==dfn)return x;
		else if(x)Dfn[x]=dfn;
		x=Pre[Mch[x]];
		swap(x,y);
	}
	return x;
}
void blossom(int x,int y,int z)
{
	while(find(x)!=z)
	{
		Pre[x]=y;y=Mch[x];
		F[x]=F[y]=z;
		if(Vis[y]==2)Vis[y]=1,Q.push_back(y);
		x=Pre[y];
	}
}
void rev(int x)
{
	if(x)rev(Mch[Pre[x]]),match(x,Pre[x]);
}
int augment(int s)
{
	if((matches+1)<<1>n)return 0;
	iota(F+1,F+n+1,1);
	memset(Vis,0,sizeof(Vis));
	memset(Pre,0,sizeof(Pre));
	Q.clear();
	Q.push_back(s);
	Vis[s]=1;
	while(!Q.empty())
	{
		int x=Q.front();
		Q.pop_front();
		for(int y:G[x])
		{
			if(Vis[y]==1)
			{
				int z=lca(x,y);
				blossom(x,y,z);
				blossom(y,x,z);
			}
			else if(!Vis[y])
			{
				Vis[y]=2;
				Pre[y]=x;
				if(!Mch[y])return rev(y),1;
				Vis[Mch[y]]=1;
				Q.push_back(Mch[y]);
			}
		}
	}
	return 0;
}
void blossom_tree()
{
	for(int i=1;i<=n;i++)
		for(int j:G[i])
			if(!Mch[i]&&!Mch[j])
				match(i,j),matches++;
	for(int i=1;i<=n;i++)if(!Mch[i])matches+=augment(i);
}
int r,c;
int A[16][16],Id[16][16];
int solve()
{
	const vector<pair<int,int>>Dir={{1,0},{-1,0},{0,1},{0,-1},{1,1},{1,-1},{-1,1},{-1,-1}};
	auto check=[&](int x,int y)->bool
	{
		return x>=1&&x<=r&&y>=1&&y<=c;
	};
	n=0;
	memset(Id,0,sizeof(Id));
	for(int i=1;i<=r;i++)
		for(int j=1;j<=c;j++)
			if(A[i][j])
				Id[i][j]=++n;
	for(int i=1;i<=n;i++)G[i].clear();
	for(int i=1;i<=r;i++)
		for(int j=1;j<=c;j++)
			if(A[i][j])
				for(auto[dx,dy]:Dir)
				{
					int x=i+dx,y=j+dy;
					if(check(x,y)&&A[x][y])G[Id[i][j]]+=Id[x][y];
				}
	matches=dfn=0;
	memset(Mch,0,sizeof(Mch));
	memset(Dfn,0,sizeof(Dfn));
	blossom_tree();
	return matches;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	start_mtest
	cin>>r>>c;
	memset(A,0,sizeof(A));
	int x0,y0;
	for(int i=1;i<=r;i++)
		for(int j=1;j<=c;j++)
		{
			char ch;
			cin>>ch;
			if(ch=='.')A[i][j]=1;
			else if(ch=='K')x0=i,y0=j;
		}
	int a=solve();
	A[x0][y0]=1;
	int b=solve();
	cout<<"Case #"<<tcase<<": "<<(b>a?'A':'B')<<endl;
	end_mtest
	return 0;
}
```
