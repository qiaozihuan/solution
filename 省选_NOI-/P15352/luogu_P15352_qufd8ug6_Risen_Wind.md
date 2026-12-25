怎么说呢，我好像想到了正解，又好像没想到正解。

首先我们可以把一次操作互换看做连一条无向边，那么其实最终我们要求的就是从一个点开始跳，能跳到的最远的点和最近的点。这个显然可以用 DSU 来维护，时间复杂度 $O(qn\alpha(n))$。

我们思考怎么优化。其实很容易发现我们时间复杂度之所以这么高，主要原因就在于我们会重复连一些边。如果每次连的边都是新的边，那么理论上来说只需要连 $n-1$ 条边。因此我们可以想办法把一些无用的加边操作跳过。

这里我先开始想了个分块的方法，然后发现分块似乎根本没法写，因为你没法保证左右两边的块正好对齐。于是这里我们考虑倍增优化。

倍增优化是一种非常常见的手段。这里我们把原本的 $fa_x$ 改成 $fa_{x,y}$，表示 $[x,x+2^y-1]$ 这一段区间的父亲节点。

这个东西有点难以理解，我们可以换种想法：我们思考如何快速将两个部分一一连边，我们当然可以在这整个块里面选出一个代表和另一个块的代表连边，表示这两个块进行了一次操作。

这里我们用同样的思路，不过为了方便处理我们用了倍增的思想：将原本的整个区间拆成很多块，然后每一块之间选出一个代表互相连边。这个代表是什么呢？这就随便选了，当然选开头的那一个作为代表更方便处理。

那么合并的时候只需要找一下当前这两段区间的父亲节点，如果相同则直接不连边，否则先连边，然后把这一段的子区间连边。

我们再算一下时间复杂度：因为有父亲相同则直接跳过这个判断，所以一共 $n\log n$ 个节点，最多也只会连 $(n-1)\log n$ 条边，再算上倍增枚举的时间，总时间复杂度：$O(n\log^2n\alpha(n\log n))$。

代码：

```cpp
#include<bits/stdc++.h>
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
struct DSU{
	int fa[200006][26],mx[200006],mn[200006];
	void init(int x)
	{
		for(int j=0;j<=20;j++)
		{
			for(int i=1;i<=x;i++)
			{
				fa[i][j]=i;
				mx[i]=i;
				mn[i]=i;
			}
		}
	}
	int find(int x,int y)
	{
		return fa[x][y]=(fa[x][y]==x?x:find(fa[x][y],y));//这里跟原本的其实差不多
	}
	void merge(int x,int y,int z)
	{
		if(z<0)
		{
			return;
		}
		int fx=find(x,z),fy=find(y,z);
		if(fx==fy)
		{
			return;
		}
		fa[fy][z]=fx;
		if(z==0)
		{
			mx[fx]=max(mx[fx],mx[fy]);
			mn[fx]=min(mn[fx],mn[fy]);
			return;
		}
		merge(x,y,z-1);//拆成子区间继续合并
		merge(x+(1<<z-1),y+(1<<z-1),z-1);
	}
}dsu;
int n,q;
signed main()
{
	n=read(),q=read();
	dsu.init(n);
	while(q--)
	{
		int op;
		op=read();
		if(op==1)
		{
			int x;
			x=read();
			write(dsu.mn[dsu.find(x,0)]);
			putchar(' ');
			write(dsu.mx[dsu.find(x,0)]);
			putchar('\n');
		}
		else
		{
			int l,r,len;
			l=read(),r=read(),len=read();
			for(int i=20;i>=0;i--)
			{
				if((len>>i)&1)
				{
					dsu.merge(l,r,i);
					l+=(1<<i),r+=(1<<i);
				}
			}
		}
	}
	return 0;
}
```
