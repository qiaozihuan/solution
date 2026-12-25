本文将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/22819267)。

[题面](https://www.luogu.com.cn/problem/P17307)

贪心题，感觉我贪心太烂了。

首先我们将跳的过程看做一步一步跳，但是跳的步数上限是 $k$，这样会好搞一些。

我们考虑从当前点跳到下一个点时的情况，假设当前我还有 $step$ 步可以走，那么显然下一个点就有 $step-1$ 步可以走，但是我们可以选择先走到一个白点再走回来。显然选择最近的那个白点肯定更优，记 $dis_i$ 表示离第 $i$ 个点最近的白点与 $i$ 的距离，那么我们就可以算出第二种情况下的 $step$ 可以更新为 $k-dis_i$。

如果在进行了上面两轮更新后发现走到下一个点时的 $step$ 等于 $0$ 了，显然我们只能强制落地一次，那就将这次落地做的贡献算上就行了。

思路还是比较简单的，只是第一步转化有点难想。

代码：

```cpp
const int N=5e5+6;
int n,k,a[N],dis[N],ans[N];
vector<int>v[N];
void bfs()
{
	queue<int>q;
	for(int i=1;i<=n;i++)
	{
		dis[i]=1e18;
		if(!a[i])
		{
			dis[i]=0;
			q.push(i);
		}
	}
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
		for(auto i:v[u])
		{
			if(dis[i]>dis[u]+1)
			{
				dis[i]=dis[u]+1;
				q.push(i);
			}
		}
	}
}
void dfs(int x,int fa,int s,int cnt,int ex)
{
	ans[x]=cnt+ex;
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		int ns=s-1;
		int num=cnt;
		int e=a[i];
		if(dis[i]<=ns)
		{
			ns=max(ns,k-dis[i]);
		}
		if(ns==0)
		{
			if(a[i])
			{
				num=cnt+1;
			}
			ns=k;
			e=0;
		}
		dfs(i,x,ns,num,e);
	}
}
signed main()
{
	int T=read();
	while(T--)
	{
		n=read(),k=read();
		for(int i=1;i<=n;i++)
		{
			char c;
			cin>>c;
			a[i]=(c-'0')^1;
		}
		for(int i=1,x,y;i<n;i++)
		{
			x=read(),y=read();
			v[x].push_back(y);
			v[y].push_back(x);
		}
		bfs();
		dfs(1,0,k,0,0);
		write(ans+2,ans+n+1);
		putchar('\n');
		for(int i=1;i<=n;i++)
		{
			v[i].clear();
		}
	}
	return 0;
}
```
