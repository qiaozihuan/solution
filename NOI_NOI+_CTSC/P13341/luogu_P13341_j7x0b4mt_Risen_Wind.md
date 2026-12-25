本文章将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/22432140)。

[题面](https://www.luogu.com.cn/problem/P13341)

诡异构造题。

我们很容易注意到如果存在 $S_i,S_j$，满足 $x\isin(S_i\cap S_j)$ 且 $\forall k\not=i\land k\not=j,S_k\subseteq(S_i\cup S_j-\{x\})$，那么显然 $S_i$ 和 $S_j$ 可以同时结束，此时不成立。

因此我们可以想到一种构造方法：假设我有 $d$ 个数，我将这 $d$ 个数的所有大小为 $12$ 的子集全部取出作为答案，此时必然不存在两个集合满足上面的条件。

我们可以把这个东西扩大一点：假设我有 $d$ 个集合，每个集合的大小为 $k$，那么我们需要将这 $d$ 个集合的所有大小为 $\frac{12}{k}$ 的子集全部取出作为答案一样成立。此时取出的答案数量必然是 $\binom{d}{\frac{12}{k}}$。

所以我们可以考虑按照上面的方法进行构造。但是我们没法保证 $n$ 一定可以被表示成一个组合数的形式，所以我们可以将多个组合数拼在一起，这样在构造时我们只要不取到相同的数就行了。

代码：

```cpp
const int N=56;
int id;
pair<int,int>f[N][N];
int C(int x,int y)
{
	int ans=1;
	for(int i=1;i<=y;i++)
	{
		ans=ans*(x-i+1)/i;
		if(ans>(int)(1e9))
		{
			return -1;
		}
	}
	return ans;
}
void init()
{
	for(int i=0;i<N;i++)
	{
		for(int j=0;j<N;j++)
		{
			f[i][j]=make_pair(-1,-1);
		}
	}
	f[0][0]=make_pair(0,0);
	for(int k=1;k<=12;k++)
	{
		if(12%k)
		{
			continue;
		}
		for(int d=1;d*k<=50;d++)
		{
			int c=C(d,12/k);
			if(c==-1)
			{
				continue;
			}
			for(int i=0;i+d*k<=50;i++)
			{
				for(int j=0;j+c<=50;j++)
				{
					if(f[i][j].first==-1)
					{
						continue;
					}
					if(f[i+d*k][j+c].first!=-1)
					{
						continue;
					}
					f[i+d*k][j+c]=make_pair(d,k);
				}
			}
		}
	}
}
void solve(int d,int k)
{
	vector<int>v[N];
	for(int i=0;i<d*k;i++)
	{
		v[i/k].push_back(id++);
	}
	for(int s=0;s<(1<<d);s++)
	{
		if(__builtin_popcount(s)!=12/k)
		{
			continue;
		}
		for(int i=0;i<d;i++)
		{
			if((s>>i)&1)
			{
				write(v[i]);
			}
		}
		putchar('\n');
	}
}
signed main()
{
	init();
	int n=read();
	int x=0,y=0;
	for(int i=0;i<=50;i++)
	{
		if(f[i][n].first!=-1)
		{
			x=i,y=n;
			break;
		}
	}
	while(y)
	{
		int d=f[x][y].first,k=f[x][y].second;
		solve(d,k);
		x-=d*k,y-=C(d,12/k);
	}
	return 0;
}
```
