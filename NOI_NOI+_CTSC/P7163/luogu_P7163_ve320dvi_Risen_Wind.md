神秘树形 DP 题，转移我都推了一个下午。

首先我们将题意转化一下，就是让你在树上选出一条路径（可重复经过同一点），每经过一个点就将它的状态翻转，问要让整棵树的状态全变成打开时这个路径的最小长度。

首先我们要找路径，那肯定要找端点。因此我最先设的一个 DP 是 $f_x$ 表示以 $x$ 为一个端点时的答案，然后尝试能不能换根。

在经过我的一通大力尝试下，我发现这玩意似乎转移不了啊……

好吧那就只能尝试第二种树形 DP 了：设 $f_x$ 表示端点在 $x$ 的子树内部时的答案。

因为端点有两个，所以在 $x$ 的子树内的端点个数有三种情况：没有端点、有一个端点、有两个端点。于是我们可以设三个 DP：设 $f_x$ 表示没有端点在 $x$ 的子树内，$g_x$ 表示有一个端点在 $x$ 的子树内，$h_x$ 表示有两个端点在 $x$ 的子树内。

画个图看大致就是长这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/eqn9j9f8.png)

~~画风有点诡异。~~

这里我们会敏锐的观察到一个问题：比如对于 $f$，因为这个红线会经过两次根，所以正常来讲会翻转两次，但是为了后面方便，我们会选择只保留一个带来的影响。

现在考虑转移，你会发现这堆玩意儿还是不好转啊。不好转在哪？显然是因为我们并不知道当前这个 $x$ 是亮着的还是关上的，因此我们在后面多加一维：设 $f_{x,0/1}$ 表示没有端点在 $x$ 的子树内且 $x$ 是关着（或打开）的状态，$g_{x,0/1},h_{x,0/1}$ 也是同理。

这下我们就可以转移了。先来看看 $f$ 的转移。

假设当前已经到了第 $x$ 个点，我们要将 $x$ 的一个子节点 $y$ 接到 $x$ 上，设 $f0$ 表示原本的 $f_{x,0}$，$f1$ 表示原本的 $f_{x,1}$，那么有：

$$\begin{cases}f_{x,0}=\min\{f0+f_{y,1}+4,f1+f_{y,0}+2\}\\f_{x,1}=\min\{f0+f_{y,0}+2,f1+f_{y,1}+4\}\end{cases}$$

简单说一下转移方程是怎么来的：考虑让子树内全亮着但是 $x$ 是关着的状态（即 $f_{x,0}$），首先你可以原本就是关着的，然后顺着 $x\to y$ 这条路走到 $y$，此时 $y$ 的状态会翻转，如果原本 $y$ 在一通乱搞后状态变成了开着，那么现在加上最初的翻转状态就变成了关着，因此我们还要再往返一次才行，这条边总共经过了四次，所以贡献是 $f0+f_{y,1}+4$。

其余的转移同理。

现在来转移 $g$（$g0,g1$ 跟上面定义类似）：

$$\begin{cases}g_{x,0}=\min\{f_{y,0}+g0+3,f_{y,1}+g1+1,g0+f_{y,1}+4,g1+f_{y,0}+2\}\\g_{x,1}=\min\{g0+f_{y,0}+2,g1+f_{y,1}+4,f0+g_{y,1}+1,f1+g_{y,0}+3\}\end{cases}$$

这里要注意的是走的方向，起点位置不同，经过这条边的方向也不同，那么变化的先后顺序也会不同。

最后转移 $h$（$h0,h1$ 根上面的定义类似）：

$$\begin{cases}h_{x,0}=\min\{f0+h_{y,1}+4,f1+h_{y,0}+2,g0+g_{y,1},g1+g_{y,0}+2,h0+f_{y,1}+4,h1+f_{y,0}+2\}\\h_{x,1}=\min\{f0+h_{y,0}+2,f1+h_{y,1}+4,g0+g_{y,0}+2,g1+g_{y,1},h0+f_{y,0}+2,h1+f_{y,1}+4\}\end{cases}$$

（这串转移方程还是我边看题解边推的）。

看起来很完美，似乎到这就结束了。

上伪代码：

```cpp
int n,a[500006],f[500006][2],g[500006][2],h[500006][2];
vector<int>v[500006];
void dfs(int x,int fa)
{
	f[x][a[x]]=0;
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		dfs(i,x);
		int f0=f[x][0],f1=f[x][1],g0=g[x][0],g1=g[x][1],h0=h[x][0],h1=h[x][1];
		f[x][0]=min(f0+f[i][1]+4,f1+f[i][0]+2);
		f[x][1]=min(f0+f[i][0]+2,f1+f[i][1]+4);
		g[x][0]=min({g0+f[i][1]+4,g1+f[i][0]+2,f0+g[i][0]+3,f1+g[i][1]+1});
		g[x][1]=min({g0+f[i][0]+2,g1+f[i][1]+4,f0+g[i][1]+1,f1+g[i][0]+3});
		h[x][0]=min({f0+h[i][1]+4,f1+h[i][0]+2,g0+g[i][1],g1+g[i][0]+2,h0+f[i][1]+4,h1+f[i][0]+2});
		h[x][1]=min({f0+h[i][0]+2,f1+h[i][1]+4,g0+g[i][0]+2,g1+g[i][1],h0+f[i][0]+2,h1+f[i][1]+4});
	}
}
signed main()
{
	n=read();
	for(int i=1;i<=n;i++)
	{
		char c;
		cin>>c;
		a[i]=c-'0';
	}
	for(int i=1,x,y;i<n;i++)
	{
		x=read(),y=read();
		v[x].push_back(y);
		v[y].push_back(x);
	}
	int rt=1;
	for(int i=1;i<=n;i++)
	{
		if(!a[i])
		{
			rt=i;
            break;
		}
	}
	memset(f,0x3f,sizeof(f));
	memset(g,0x3f,sizeof(g));
	memset(h,0x3f,sizeof(h));
	dfs(rt,0);
	write(h[rt][1]);
	return 0;
}
```

然后非常完美的 WA 了（不信你交一发看看）。

原因很简单：考虑如果你的 $x$ 正好是端点的时候，这时候会有四个单独的转移：

$$\begin{cases}g_{x,0}=\min\{g_{x,0},f_{x,1}+1\}\\g_{x,1}=\min\{g_{x,1},f_{x,0}+1\}\\h_{x,0}=\min\{h_{x,0},g_{x,0}\}\\h_{x,1}=\min\{h_{x,1},g_{x,1}\}\end{cases}$$

解释一下：第一个转移方程就是说如果 $x$ 就是端点，那么显然我可以先假设两端点都不在 $x$ 的子树内，因为先开始的时候我们说了两次经过 $x$ 只算一次，那么现在要把端点移到 $x$，就需要把 $x$ 再算一次，所以就是 $f_{x,1}+1$，下面同理。

至于 $h_{x,0}$ 直接用 $g_{x,0}$ 的原因也很简单：因为最初在设 $g$ 的时候本来就只经过了 $x$ 一次，所以我们没有排除掉 $x$ 的任何一次计算（就是上面的更新也没有），所以直接用就行。

最后再说一个细节：我们考虑如果当前子树内的所有节点都是亮着的，那么显然这里的任何 DP 值都应该是 $0$，但是上面的转移干了个很蠢的事：沿着一条边往返两次使其状态保持不变。显然这是错的，因此如果遇到这种子树，直接跳过即可。

代码：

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
int n,a[500006],f[500006][2],g[500006][2],h[500006][2];
bool b[500006];
vector<int>v[500006];
void dfs1(int x,int fa)
{
	b[x]=a[x];
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		dfs1(i,x);
		b[x]&=b[i];
	}
}
void dfs(int x,int fa)
{
	f[x][a[x]]=0;
	for(auto i:v[x])
	{
		if(i==fa||b[i])
		{
			continue;
		}
		dfs(i,x);
		int f0=f[x][0],f1=f[x][1],g0=g[x][0],g1=g[x][1],h0=h[x][0],h1=h[x][1];
		f[x][0]=min(f0+f[i][1]+4,f1+f[i][0]+2);
		f[x][1]=min(f0+f[i][0]+2,f1+f[i][1]+4);
		g[x][0]=min({g0+f[i][1]+4,g1+f[i][0]+2,f0+g[i][0]+3,f1+g[i][1]+1});
		g[x][1]=min({g0+f[i][0]+2,g1+f[i][1]+4,f0+g[i][1]+1,f1+g[i][0]+3});
		h[x][0]=min({f0+h[i][1]+4,f1+h[i][0]+2,g0+g[i][1],g1+g[i][0]+2,h0+f[i][1]+4,h1+f[i][0]+2});
		h[x][1]=min({f0+h[i][0]+2,f1+h[i][1]+4,g0+g[i][0]+2,g1+g[i][1],h0+f[i][0]+2,h1+f[i][1]+4});
	}
	g[x][0]=min(g[x][0],f[x][1]+1);
	g[x][1]=min(g[x][1],f[x][0]+1);
	h[x][0]=min(h[x][0],g[x][0]);
	h[x][1]=min(h[x][1],g[x][1]);
}
signed main()
{
	n=read();
	for(int i=1;i<=n;i++)
	{
		char c;
		cin>>c;
		a[i]=c-'0';
	}
	for(int i=1,x,y;i<n;i++)
	{
		x=read(),y=read();
		v[x].push_back(y);
		v[y].push_back(x);
	}
	int rt=1;
	for(int i=1;i<=n;i++)
	{
		if(!a[i])//显然从没亮的灯开始更优
		{
			rt=i;
		}
	}
	dfs1(rt,0);
	memset(f,0x3f,sizeof(f));
	memset(g,0x3f,sizeof(g));
	memset(h,0x3f,sizeof(h));
	dfs(rt,0);
	write(h[rt][1]);
	return 0;
}
```
