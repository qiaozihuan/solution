题意说得很清楚也很简洁了，这里不再多说。

首先很明显你只需要把输入的树黑白染色，最后输出的时候黑白交替输出就好了。

这题你需要按照 $k$ 分类讨论来做。

### $k=1$

`xwx`。

### $k=2$

黑白交替染色，如果黑白点数不同就 `xwx`。

### $k=3$

注意到此时 $n\le10^k=1000$，考虑 $O(n^2)$ 树上 DP。

设状态 $f_{x,y,0/1}$ 表示以 $x$ 为根的子树内颜色和 $x$ 的颜色相同的节点个数恰好为 $y$，$x$ 有或没有一个儿子与 $x$ 颜色相同是否合法，转移就是树上背包的板子，最后如果有解，倒着把方案还原出来就好了。

### $k\ge4$

`Ciallo~`。

首先黑白交替染色，记此时黑点个数减去 $\frac{n}{2}$ 为 $x$（显然因为 $n$ 是偶数，$x$ 是个整数），我们希望让 $x$ 变为 $0$。

考虑按深度从小到大排列，然后把一个前缀的点反色，这样最多只有一层染了两种颜色，其他的层都是黑白交替染色，不难发现此时至多只有长为 $3$ 的路径颜色相同。

不难发现，我们每多把一个点反色，$x$ 都会改变 $1$，并且把所有点都反色以后 $x$ 会变成 $-x$，不难发现一定存在某个时刻 $x=0$，于是这题就做完了。

:::success[参考代码]
这是我的 [AC 记录](https://www.luogu.com.cn/record/231988938)。

```
#include<cstdio>
#include<cstdlib>
using namespace std;
int i,n,k,x[1100000],y[1100000],val[1100000],num[1100000],*mp[1100000],fa[1100000],deep[1100000],size[1100000],cnt,s0[1100000],s1[1100000],q[1100000],f0[1100][1100],f1[1100][1100],**g0[1100],**g10[1100],**g11[1100];
void dfs(int x)
{
	int i;
	deep[x]=deep[fa[x]]+1;
	size[x]=1; 
	for(i=1;i<=mp[x][0];i++)
	if(mp[x][i]!=fa[x])
	{
		fa[mp[x][i]]=x;
		dfs(mp[x][i]);
		size[x]=size[x]+size[mp[x][i]];
	}
}
void print()
{
	int i;
	printf("Ciallo~\n");
	for(i=1;i<=n;i++)
	if(val[i]==0)
	{
		s0[0]++;
		s0[s0[0]]=i;
	}
	else
	{
		s1[0]++;
		s1[s1[0]]=i;
	}
	for(i=1;i<=n/2;i++)
	printf("%d %d ",s0[i],s1[i]);
	exit(0);
}
void sort(int l,int r)
{
	int mid=(l+r)/2,i=l,j=mid+1,k=l;
	if(l==r)
	{
		q[l]=num[l];
		return;
	}
	sort(l,mid);
	sort(mid+1,r);
	while(i<=mid&&j<=r)
	{
		if(deep[q[i]]<=deep[q[j]])
		{
			num[k]=q[i];
			i++;
		}
		else
		{
			num[k]=q[j];
			j++;
		}
		k++;
	}
	while(i<=mid)
	{
		num[k]=q[i];
		i++;
		k++;
	}
	while(j<=r)
	{
		num[k]=q[j];
		j++;
		k++;
	}
	for(i=l;i<=r;i++)
	q[i]=num[i];
}
void getans(int x)
{
	int i,j,k,sz=1;
	for(i=1;i<=mp[x][0];i++)
	if(mp[x][i]!=fa[x])
	getans(mp[x][i]);
	g0[x]=new int*[mp[x][0]+1];
	g10[x]=new int*[mp[x][0]+1];
	g11[x]=new int*[mp[x][0]+1];
	for(i=0;i<=mp[x][0];i++)
	{
		g0[x][i]=new int[size[x]+1];
		g10[x][i]=new int[size[x]+1];
		g11[x][i]=new int[size[x]+1];
		for(j=0;j<=size[x];j++)
		{
			g0[x][i][j]=0;
			g10[x][i][j]=0;
			g11[x][i][j]=0;
		}
	}
	g0[x][0][1]=1;
	g10[x][0][1]=1;
	for(i=1;i<=mp[x][0];i++)
	if(mp[x][i]!=fa[x])
	{
		for(j=0;j<=sz;j++)
		if(g0[x][i-1][j]==1)
		for(k=0;k<=size[mp[x][i]];k++)
		if(f0[mp[x][i]][size[mp[x][i]]-k]==1||f1[mp[x][i]][size[mp[x][i]]-k]==1)
		g0[x][i][j+k]=1;
		for(j=0;j<=sz;j++)
		if(g10[x][i-1][j]==1)
		for(k=0;k<=size[mp[x][i]];k++)
		if(f0[mp[x][i]][size[mp[x][i]]-k]==1||f1[mp[x][i]][size[mp[x][i]]-k]==1)
		g10[x][i][j+k]=1;
		for(j=0;j<=sz;j++)
		if(g11[x][i-1][j]==1)
		for(k=0;k<=size[mp[x][i]];k++)
		if(f0[mp[x][i]][size[mp[x][i]]-k]==1||f1[mp[x][i]][size[mp[x][i]]-k]==1)
		g11[x][i][j+k]=1;
		for(j=0;j<=sz;j++)
		if(g10[x][i-1][j]==1)
		for(k=0;k<=size[mp[x][i]];k++)
		if(f0[mp[x][i]][k]==1)
		g11[x][i][j+k]=1;
		sz=sz+size[mp[x][i]];
	}
	else
	for(j=0;j<=sz;j++)
	{
		g0[x][i][j]=g0[x][i-1][j];
		g10[x][i][j]=g10[x][i-1][j];
		g11[x][i][j]=g11[x][i-1][j];
	}
	for(i=0;i<=size[x];i++)
	{
		f0[x][i]=g0[x][mp[x][0]][i];
		f1[x][i]=g11[x][mp[x][0]][i];
	}
}
void get1(int,int,int);
void get0(int x,int w,int col)
{
	int a,b,i;
	val[x]=col;
	a=mp[x][0];
	b=w;
	while(a>0)
	{
		if(mp[x][a]==fa[x])
		{
			a--;
			continue;
		}
		for(i=0;i<=size[mp[x][a]]&&i<=b;i++)
		if(g0[x][a-1][b-i]==1&&(f0[mp[x][a]][size[mp[x][a]]-i]==1||f1[mp[x][a]][size[mp[x][a]]-i]==1))
		{
			if(f0[mp[x][a]][size[mp[x][a]]-i]==1)
			get0(mp[x][a],size[mp[x][a]]-i,!col);
			else
			get1(mp[x][a],size[mp[x][a]]-i,!col);
			a--;
			b=b-i;
			break;
		}
	}
}
void get1(int x,int w,int col)
{
	int a,b,t,i;
	val[x]=col;
	a=mp[x][0];
	b=w;
	t=1;
	while(a>0)
	{
		if(mp[x][a]==fa[x])
		{
			a--;
			continue;
		}
		if(t==1)
		{
			for(i=0;i<=size[mp[x][a]]&&i<=b;i++)
			if(g11[x][a-1][b-i]==1&&(f0[mp[x][a]][size[mp[x][a]]-i]==1||f1[mp[x][a]][size[mp[x][a]]-i]==1))
			{
				if(f0[mp[x][a]][size[mp[x][a]]-i]==1)
				get0(mp[x][a],size[mp[x][a]]-i,!col);
				else
				get1(mp[x][a],size[mp[x][a]]-i,!col);
				a--;
				b=b-i;
				i=-1;
				break;
			}
			if(i==-1)
			continue;
			for(i=0;i<=size[mp[x][a]]&&i<=b;i++)
			if(g10[x][a-1][b-i]==1&&f0[mp[x][a]][i]==1)
			{
				get0(mp[x][a],i,col);
				a--;
				b=b-i;
				t=0;
				break;
			}
			continue;
		}
		for(i=0;i<=size[mp[x][a]]&&i<=b;i++)
		if(g10[x][a-1][b-i]==1&&(f0[mp[x][a]][size[mp[x][a]]-i]==1||f1[mp[x][a]][size[mp[x][a]]-i]==1))
		{
			if(f0[mp[x][a]][size[mp[x][a]]-i]==1)
			get0(mp[x][a],size[mp[x][a]]-i,!col);
			else
			get1(mp[x][a],size[mp[x][a]]-i,!col);
			a--;
			b=b-i;
			break;
		}
	}
}
main()
{
	scanf("%d%d",&n,&k);
	for(i=1;i<n;i++)
	{
		scanf("%d%d",&x[i],&y[i]);
		num[x[i]]++;
		num[y[i]]++;
	}
	for(i=1;i<=n;i++)
	{
		mp[i]=new int[num[i]+1];
		mp[i][0]=0;
	}
	for(i=1;i<n;i++)
	{
		mp[x[i]][0]++;
		mp[x[i]][mp[x[i]][0]]=y[i];
		mp[y[i]][0]++;
		mp[y[i]][mp[y[i]][0]]=x[i];
	}
	dfs(1);
	if(k==1)
	{
		printf("xwx");
		return 0;
	}
	if(k==2)
	{
		for(i=1;i<=n;i++)
		if(deep[i]%2==1)
		cnt++;
		if(cnt!=n/2)
		{
			printf("xwx");
			return 0;
		}
		for(i=1;i<=n;i++)
		val[i]=deep[i]%2;
		print();
	}
	if(k==3)
	{
		getans(1);
		if(f0[1][n/2]==0&&f1[1][n/2]==0)
		{
			printf("xwx");
			return 0;
		}
		if(f0[1][n/2]==1)
		get0(1,n/2,0);
		else
		get1(1,n/2,0);
		print();
	}
	for(i=1;i<=n;i++)
	if(deep[i]%2==1)
	cnt++;
	for(i=1;i<=n;i++)
	val[i]=deep[i]%2;
	for(i=1;i<=n;i++)
	num[i]=i;
	sort(1,n);
	for(i=1;i<=n;i++)
	{
		if(cnt==n/2)
		print();
		val[num[i]]=!val[num[i]];
		if(val[num[i]]==1)
		cnt++;
		else
		cnt--;
	}
}
```
:::
