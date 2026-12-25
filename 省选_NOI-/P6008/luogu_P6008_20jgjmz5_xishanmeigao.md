[题目传送门](https://www.luogu.com.cn/problem/P6008)

考虑求出所有联通块内部的方案数，再相乘。

先跑一次并查集将所有联通块找出来。

从下往上考虑，从初始开始合并联通块。对于第 $k$ 行，记 $v_i$ 表示第 $i$ 个联通块的形态个数。然后找出**最终**在第 $i$ 个联通块但**现在**还没有合并的所有 $i_1,i_2\dots i_t$，则 $\prod\limits_{j=1}^t v_{i_j}$ 是只考虑行数 $\ge k$ 的贡献。容斥一下，记 $f_{i,j}$ 表示最终第 $i$ 个联通块在第 $j$ 行的答案，将 $\prod v_{i_{j}} -f_{i,k+1}\to f_{i,k}$。

每个联通块的答案就是 $\sum\limits_{k=1}^n f_{i,k}$。

如何维护 $v$ ？同样使用并查集，每次将下一行的 $v$ 相乘，合并完再加 $1$（表示选上这一行）。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define db double
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

const int N=1010,M=1e6+10,MOD=1e9+7;

void addm(int &x,int y){(x+=y<0? MOD+y:y)%=MOD;}

int n,m,anc[N][N],ans[M];
bool vis[M];
unordered_map <int,int> f,g;
char s[N][N];

int id(int i,int j)
{
	return (i-1)*m+j;
}

struct DS
{
	int fa[M],v[M];

	int get(int x)
	{
		if(x==fa[x]) return x;
		return fa[x]=get(fa[x]);
	}

	void merge(int x,int y,int op)
	{
		x=get(x), y=get(y);
		if(x==y) return;
		if(x>y) swap(x,y);
		fa[y]=x;
		if(op)
		{
			v[x]=1LL*v[x]*v[y]%MOD;
		}
	}

}S,T;

int main()
{
	//freopen("1.in","r",stdin);
	//freopen("1.out","w",stdout);

	scanf("%d%d",&n,&m);
	for(int i=1; i<=n; i++)
		scanf("%s",s[i]+1);

	for(int i=1; i<=n; i++)
		for(int j=1; j<=m; j++)
		{
			S.fa[id(i,j)]=T.fa[id(i,j)]=id(i,j);
			T.v[id(i,j)]=1;
		}

	for(int i=n; i>=1; i--)
	{
		for(int j=1; j<=m; j++)
			if(s[i][j]==s[i][j+1] && s[i][j]=='.')
				S.merge(id(i,j),id(i,j+1),0);
		for(int j=1; j<=m; j++)
			if(s[i][j]==s[i+1][j] && s[i][j]=='.')
				S.merge(id(i,j),id(i+1,j),0);
	}

	for(int i=1; i<=n; i++)
		for(int j=1; j<=m; j++)
			anc[i][j]=S.get(id(i,j));

	for(int i=n; i>=1; i--)
	{
		for(int j=1; j<=m; j++)
			if(s[i][j]==s[i][j+1] && s[i][j]=='.')
				T.merge(id(i,j),id(i,j+1),0);
		for(int j=1; j<=m; j++)
			if(s[i][j]==s[i+1][j] && s[i][j]=='.')
				T.merge(id(i,j),id(i+1,j),1);

		for(int j=1; j<=m; j++)
			if(s[i][j]=='.') f[anc[i][j]]=1, vis[anc[i][j]]=0;
		for(int j=1; j<=m; j++)
		{
			if(T.get(id(i,j))==id(i,j))
			{
				addm(T.v[id(i,j)],1);
				f[anc[i][j]]=1LL*f[anc[i][j]]*T.v[id(i,j)]%MOD;
			}
		}
		for(int j=1; j<=m; j++)
		{
			if(T.get(id(i,j))==id(i,j) && !vis[anc[i][j]])
			{
				vis[anc[i][j]]=1;
				int tmp=g[anc[i][j]];
				addm(ans[anc[i][j]],(f[anc[i][j]]-tmp)%MOD);
			}
		}
		swap(f,g);
		f.clear();
	}

	int prod=1;
	for(int i=1; i<=n; i++)
		for(int j=1; j<=m; j++)
			if(s[i][j]=='.' && anc[i][j]==id(i,j))
				prod=1LL*prod*ans[id(i,j)]%MOD;

	printf("%d\n",prod);
	
	return 0;
}
```
