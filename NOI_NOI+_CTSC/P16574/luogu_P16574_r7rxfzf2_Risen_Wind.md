我又来写树形 DP 的题解啦。

树形 DP 在设状态时其实有一个比较套路的状态设计方法：

1. 设 $f_x$ 表示 $x$ 的子树内，$x$ 满足什么条件时的答案，这种状态可能需要换根。
2. 设 $f_x$ 表示考虑 $x$ 的子树内某个节点满足什么条件时的答案。
3. 设 $f_x$ 表示在考虑父节点的贡献时 $x$ 的子树内的答案是什么，当然一般情况下这种状态后面都会伴随着第二维。

观察这个题的特点，显然这个无根完美二叉树的根肯定是一个很好的特点。我们可以从这里入手设出状态。

显然，只用 $x$ 的子树肯定没法算出答案（因为这个完美二叉树的根是随意的，它的一棵子树可能就是父亲节点），因此第二种 DP 排除。

第一种 DP 也不可能，因为如果要用第一种 DP，显然我们要对每棵子树都进行一次换根，因此第一种 DP 排除。

现在考虑第三种 DP。

设 $f_{x,0/1}$ 表示以 $x$ 为根的子树中，不考虑父亲节点（或考虑父亲节点）时的答案是多少。

显然这个限制并不够用，因为我们无法保证两部分拼起来后一定是同高的完美二叉树。因此我们需要加一维：设 $f_{x,h,0/1}$ 表示考虑以 $x$ 为根的子树中，不考虑父亲节点（或考虑父亲节点）时，形成了一棵高为 $h$ 的完美二叉树的方案数。

为了方便，这里我写成两个 DP：$f_{x,h}$ 和 $g_{x,h}$，分别表示不考虑父亲节点和考虑父亲节点。

现在尝试转移：我们很容易发现 $f_{x,h}$ 可以由它的其中两个子节点转移过来。设 $u,v\isin\operatorname{son}(x)\land u<v$，那么我们显然可以由 $f_{u,h-1}\times f_{v,h-1}$ 转移到 $f_{x,h}$。

考虑如果根在子树内，那么显然要用 $g$，我们 $g$ 的定义是考虑父亲节点后形成的高度为 $h$ 的完美二叉树，但是问题来了：我的父亲节点应该构成的完美二叉树的高度是多少？或者再说大点：我的祖先要构成的完美二叉树的高度是多少？不知道。

因此我们改一下定义：设 $g_{x,h}$ 表示向父亲节点申请一棵高为 $h$ 的完美二叉树时的答案。

然后我们就可以推出一串转移方程。

转移方程太多我懒得写了，直接看代码吧：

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
	inline void read(int *st,int *ed)
	{
		for(;st!=ed;st++)
		{
			(*st)=read();
		}
	}
	inline void write(string s)
	{
		for(auto i:s)
		{
			putchar(i);
		}
	}
	template<typename T>inline void write(vector<T>v)
	{
		for(auto i:v)
		{
			write(i);
			putchar(' ');
		}
	}
	template<typename T>inline void write(T *st,T *ed)
	{
		for(;st!=ed;st++)
		{
			write(*st);
			putchar(' ');
		}
	}
}
using namespace fastio;
const int mod=1e9+7;
int n,ans[100006],f[100006][26],g[100006][26],pre[100006][26][6],suf[100006][26][6];
vector<int>v[100006];
int qpow(int x,int y)
{
	int z=1;
	while(y)
	{
		if(y&1)
		{
			z=z*x%mod;
		}
		x=x*x%mod;
		y>>=1;
	}
	return z;
}
void dfs(int x,int fa)
{
	vector<int>son;
	son.push_back(0);
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		dfs(i,x);
		son.push_back(i);
	}
	f[x][0]=1;
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		f[x][0]=f[x][0]*ans[i]%mod;
	}
	int len=son.size()-1;
	for(int k=0;k<=20;k++)
	{
		pre[0][k][0]=suf[len+1][k][0]=1;
		for(int i=1;i<=len;i++)
		{
			pre[i][k][0]=pre[i-1][k][0]*ans[son[i]]%mod;
			pre[i][k][1]=(pre[i-1][k][1]*ans[son[i]]%mod+pre[i-1][k][0]*f[son[i]][k]%mod)%mod;
			pre[i][k][2]=(pre[i-1][k][2]*ans[son[i]]%mod+pre[i-1][k][1]*f[son[i]][k]%mod)%mod;
		}
		for(int i=len;i>=1;i--)
		{
			suf[i][k][0]=suf[i+1][k][0]*ans[son[i]]%mod;
			suf[i][k][1]=(suf[i+1][k][1]*ans[son[i]]%mod+suf[i+1][k][0]*f[son[i]][k]%mod)%mod;
			suf[i][k][2]=(suf[i+1][k][2]*ans[son[i]]%mod+suf[i+1][k][1]*f[son[i]][k]%mod)%mod;
		}
	}
	for(int k=1;k<=20;k++)
	{
		f[x][k]=pre[len][k-1][2];
	}
	for(int k=0;k<=20;k++)
	{
		ans[x]=(ans[x]+f[x][k])%mod;
	}
	for(int k=0;k<=20;k++)
	{
		for(int i=1;i<=len;i++)
		{
			g[x][k]=(g[x][k]+g[son[i]][k+1]*((pre[i-1][k][1]*suf[i+1][k][0]%mod+pre[i-1][k][0]*suf[i+1][k][1]%mod)%mod)%mod+f[son[i]][k]*pre[i-1][k][0]%mod*suf[i+1][k][0]%mod)%mod;
			ans[x]=(ans[x]+g[son[i]][k+1]*((pre[i-1][k][0]*suf[i+1][k][2]%mod+pre[i-1][k][1]*suf[i+1][k][1]%mod+pre[i-1][k][2]*suf[i+1][k][0]%mod)%mod)%mod)%mod;
		}
	}
	for(int i=1;i<=len;i++)
	{
		ans[x]=(ans[x]+g[son[i]][0]*pre[i-1][0][0]%mod*suf[i+1][0][0]%mod)%mod;
	}
	for(int k=0;k<=20;k++)
	{
		for(int i=0;i<=len;i++)
		{
			pre[i][k][0]=pre[i][k][1]=pre[i][k][2]=suf[i][k][0]=suf[i][k][1]=suf[i][k][2]=0;
		}
	}
}
signed main()
{
	int T=read();
	while(T--)
	{
		n=read();
		for(int i=1,x,y;i<n;i++)
		{
			x=read(),y=read();
			v[x].push_back(y);
			v[y].push_back(x);
		}
		dfs(1,0);
		write(ans[1]);
		putchar('\n');
		for(int i=1;i<=n;i++)
		{
			v[i].clear();
		}
		for(int k=0;k<=20;k++)
		{
			for(int i=1;i<=n;i++)
			{
				ans[i]=0;
				f[i][k]=g[i][k]=0;
			}
		}
	}
	return 0;
}
```

其中 $ans_x$ 表示以 $x$ 为根的子树的总答案是多少。至于那个 $pre$ 和 $suf$ 只要是为了优化转移用的。
