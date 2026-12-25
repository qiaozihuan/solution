似乎能说是一道比较水的题（？）

#### 题意

给定一张满足 $u<v$ 的 DAG，有两个棋子，两个棋子的编号在任意时刻都要满足绝对值不超过 $l$，且每次操作可以选择一个棋子移动到它能到达的一个点，也可以对于两个棋子同时移动到他们都能到的一个点，设两个棋子的所到点的并是 $S$，最大化 $\sum_{i\in S} a_i$。

### 题解

会发现 $l\le 12$，所以如果我们确定了一个点的位置我们另一个点的取值范围是很小的，如果两个点经过一个点权值 $a_x$ 能算两次的话我们直接记录两个点的坐标去 DP 就可以了，但是现在有一些点可能会因为两个点都走过算重，会发现由于保证了 $u<v$ 所以两个点都是不断变大的，所以对于两个点 $x,y$，会发现他们一个点走过一个点没走过且可能走到的点的编号一定要在 $\left[x+1,y-1\right]$ 之间，然后由于差值很小所以可以直接状压，设 $f_{i,j,s}$ 表示两个点分别在 $i$ 和 $i-j$ 的情况下 $\left[i-j+1,i-1\right]$ 中哪些点是 $i$ 走过了但是 $i-j$ 没走过的，转移就按照题意能走的方案再去判断一下到的点以前权值算没算过没算过就再加一次即可。时间复杂度 $O(m\times 2^l\times l)$，似乎不太能通过，发现这个状态的 $(j,s)$ 满足 $s\le 2^{j-1}$，所以这种合法的点对数只有 $\sum_{j=1}^{l} 2^{j-1}+1=2^l$ 个（其中这个 $+1$ 是加上 $j=0$ 的点对 $(0,0)$），所以直接只枚举这些点对就可以做到 $O(m\times 2^l)$。

#### Code

```
#include<bits/stdc++.h>
using namespace std;
int f[5005][4105],p1[4105],p2[4105],a[5005],p[15][4105];
bool vis[5005][5005];
vector<int>v[5005];
const int inf=-1e9;
int main()
{
	int n,m,l;
	cin>>n>>m>>l;
	int tot=0;
	for(int i=l;i>=1;i--)
	{
		for(int j=0;j<(1<<(i-1));j++)
		{
			p1[++tot]=i;
			p2[tot]=j;
			p[i][j]=tot;
		}
	}
	tot++;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
	}
	for(int i=1;i<=m;i++)
	{
		int x,y;
		cin>>x>>y;
		vis[x][y]=1;
		v[x].emplace_back(y);
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=tot;j++)
		{
			f[i][j]=inf;
		}
	}
	p[0][0]=tot;
	f[1][tot]=a[1];
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=tot;j++)
		{
			if(f[i][j]==inf) continue;
			int pos=i-p1[j];
			for(auto k:v[i])
			{
				if(k-pos<=l)
				{
					int pos2=p2[j];
					if(p1[j]) pos2|=(1<<(p1[j]-1));
					int id=p[k-pos][pos2];
					f[k][id]=max(f[k][id],f[i][j]+a[k]);
				}
				if(vis[pos][k])
				{
					f[k][tot]=max(f[k][tot],f[i][j]+a[k]);
				}
			}
			for(auto k:v[pos])
			{
				if(k<=i)
				{
					int pos2=(p2[j]>>(k-pos)),val=0;
					if(!(p2[j]&(1<<(k-pos-1)))&&k!=i) val=a[k];
					int id=p[i-k][pos2];
					f[i][id]=max(f[i][id],f[i][j]+val);
				}
				else
				{
					if(k-i>l) continue;
					int id=p[k-i][0];
					f[k][id]=max(f[k][id],f[i][j]+a[k]);
				}
			}
		}
	}
	if(f[n][tot]==inf) cout<<-1;
	else cout<<f[n][tot];
	return 0;
}

```

[记录](https://www.luogu.com.cn/record/311351136)
