被翻译坑坏了。

如果你没读懂题可以看看[这篇帖子](https://www.luogu.com.cn/discuss/1262770)。

于是我们很容易想到：一个没有环的图明显是一个森林。那我们先考虑单个树。

首先很容易想到的一个定义是设 $f_{i,j}$ 表示以 $i$ 为根，饮料总量为 $j$ 时的最大答案。不过这个 DP 光是状态数就爆炸了，明显做不出来。

仔细观察不难发现：$n\le1000$。因此我们可以换种设法：设 $f_{i,j}$ 表示在以 $i$ 为根的子树中保证有 $j$ 个人会交流需要的最小总量是多少。不过我们容易发现这个 DP 有很多限制，包括 $i$ 号节点有没有喝饮品和 $i$ 号节点有没有交流。因此我们可以在后面再加上一维 $f_{i,j,0/1/2}$ 分别表示 $i$ 号节点没有喝饮品、$i$ 号节点喝了饮品但还没有交流、$i$ 号节点喝了饮品并且已经交流了。

于是我们稍加思索就能~~轻松地~~写出一长串转移方程：

$$\begin{cases}f_{i,j+k,0}=\min_{u\isin\operatorname{son}(i)}\{f_{i,j,0}+f_{u,k,0},f_{i,j,0}+f_{u,k,1},f_{i,j,0}+f_{u,k,2}\}\\f_{i,j+k,1}=\min_{u\isin\operatorname{son}(i)}\{f_{i,j,1}+f_{u,k,0}\}\\f_{i,j+k,2}=\min_{u\isin\operatorname{son}(i)}\{f_{i,j,2}+f_{u,k,0},f_{i,j,2}+f_{u,k,2}\}\\f_{i,j+k+1,2}=\min_{u\isin\operatorname{son}(i)}\{f_{i,j,1}+f_{u,k,2},f_{i,j,2}+f_{u,k,1}\}\\f_{i,j+k+2,2}=\min_{u\isin\operatorname{son}(i)}\{f_{i,j,1}+f_{u,j,1}\}\end{cases}$$

现在回到森林：因为森林有很多棵树，我们不可能一个一个去遍历。因此我们可以设一个超级源点为根，然后把这个根和其他树的根连在一起。求根这个问题很简单啦，直接用并查集就能解决。

最后就是输出答案：因为我们已知饮料总量，而且 $f$ 的单调性也是很容易感知出来的，所以我们可以二分这个 $j$，然后看看目前所需要的饮料总量是多少。

可是 $f$ 的单调性真的是显然的吗？

实则不然，通过转移方程我们很容易想到如果当前这个根没喝饮料，而它的一个子节点喝了但是没喝别人交流，此时的这个子节点就是完全浪费的，那我们完全有可能在点数更多的情况下用更少的饮料。所以我们直接做一个后缀最小值，然后在这个后缀最小值上面二分。这样才算是对的。

时间复杂度：DP 转移时的时间复杂度趋近于 $O(n^3)$，但是跑不满，应该比 $O(n^2)$ 大一点，可以近似看成 $O(n^2+Q\log n)$。

**代码实现：**

```cpp
#include<bits/stdc++.h>
#define int long long
#define code using
#define by namespace
#define plh std
code by plh;
namespace fastio
{
	inline int read()
	{
		int z=0,f=1;
		char c=getchar();
		if(c==EOF)
		{
			exit(0);
		}
		while(c<'0'||c>'9')
		{
			if(c==EOF)
			{
				exit(0);
			}
			if(c=='-')
			{
				f=-1;
			}
			c=getchar();
		}
		while(c>='0'&&c<='9')
		{
			z=z*10+c-'0';
			c=getchar();
		}
		return z*f;
	}
	inline void write(int x)
	{
		if(x<0)
		{
			putchar('-');
			x=-x;
		}
		static int top=0,stk[106];
		while(x)
		{
			stk[++top]=x%10;
			x/=10;
		}
		if(!top)
		{
			stk[++top]=0;
		}
		while(top)
		{
			putchar(char(stk[top--]+'0'));
		}
	}
	inline void write(string s)
	{
		for(auto i:s)
		{
			putchar(i);
		}
	}
}
using namespace fastio;
class DSU{
	public:
		void init(int x)
		{
			for(int i=1;i<=x;i++)
			{
				fa[i]=i;
			}
		}
		int find(int x)
		{
			return fa[x]=(fa[x]==x?x:find(fa[x]));
		}
		void merge(int x,int y)
		{
			int fx=find(x),fy=find(y);
			if(fx!=fy)
			{
				fa[fy]=fx;
			}
		}
	private:
		int fa[1006];
}dsu;
int n,m,q,a[1006],siz[1006],mn[1006],f[1006][1006][3];
vector<int>v[1006];
void dfs(int x,int fa)
{
	siz[x]=1;
	f[x][0][0]=0,f[x][0][1]=a[x];
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		dfs(i,x);
		for(int j=siz[x];j>=0;j--)
		{
			for(int k=siz[i];k>=0;k--)
			{
				f[x][j+k][0]=min(f[x][j+k][0],f[x][j][0]+min({f[i][k][0],f[i][k][1],f[i][k][2]}));
				f[x][j+k][1]=min(f[x][j+k][1],f[x][j][1]+f[i][k][0]);
				f[x][j+k][2]=min(f[x][j+k][2],f[x][j][2]+min(f[i][k][0],f[i][k][2]));
				f[x][j+k+1][2]=min(f[x][j+k+1][2],f[x][j][2]+f[i][k][1]);
				f[x][j+k+1][2]=min(f[x][j+k+1][2],f[x][j][1]+f[i][k][2]);
				f[x][j+k+2][2]=min(f[x][j+k+2][2],f[x][j][1]+f[i][k][1]);
			}
		}
		siz[x]+=siz[i];
	}
}
signed main()
{
	n=read(),m=read();
	dsu.init(n);
	for(int i=1;i<=n;i++)
	{
		a[i]=read();
	}
	for(int i=1,x,y;i<=m;i++)
	{
		x=read(),y=read();
		v[x].push_back(y);
		v[y].push_back(x);
		dsu.merge(x,y);
	}
	for(int i=1;i<=n;i++)
	{
		if(dsu.find(i)==i)
		{
			v[0].push_back(i);
		}
	}
	memset(f,0x3f,sizeof(f));
	dfs(0,-1);
	mn[n+1]=1e18;
	for(int i=n;i>=1;i--)
	{
		mn[i]=min(mn[i+1],f[0][i][0]);
	}
	q=read();
	while(q--)
	{
		int x;
		x=read();
		write(upper_bound(mn+1,mn+n+1,x)-mn-1);
		putchar('\n');
	}
	return 0;
}
```
