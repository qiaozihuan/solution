我有一个和所以题解都不同的建立方体思路，但是绝对简单易懂

# 拆分问题

我们将问题拆成三部分：

- 如何输入？
- 如何建立立方体
- 如何求答案

# 输入问题

我们不知道每个块有多少相邻的块，但是我们可以直接读入一行，通过 `stringstream` 函数从字符串中读入数据。

# 建立方体

首先，我们找一个角块（只有三个相邻块），把它设为 $a_{1,1,1}$，将他三个相邻的块直接放入立方体与它相邻的位置（因为这三个块的顺序不会影响接下来的操作，顺序不同相当于这个立方体被旋转或者镜像，答案还是不变）并将这三个块入队。

接下来开始跑 bfs，我们每次枚举队头的块的相邻块，根据广搜逐层扩散的原理，设当前块为 $a_{x,y,z}$，他的未被放置的相邻块只会出现 $a_{x+1,y,z},a_{x,y+1,z},a_{x,y,z+1}$ 三个位置，我们枚举这些未被放置的相邻块能被放在哪个位置，如何判断呢？我们看这个位置周围已经摆放好的块，如果周围的块都有当前块作为相邻的边且块数 $>2$，那这个位置就能放，这也是为什么要把 $a_{1,1,1}$ 的相邻块单独处理的原因。

但是我们可以发现，有些位置周围只有一个块，无法判断怎么办？没关系，想想，三个位置中肯定有两个位置能确定，剩下这个位置也就能确定了。

# 计算答案

因为射线的方向只有 $6$ 个，发射器也最多只有 $8$ 个，我们完全可以爆搜枚举每个发射器的方向，在发射时我们把被找到的打上标记防止计算重复，在用打标记同样的方法删掉标记就好了。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=4e5+1,M=80,INF=0x7fffffffff;
int n,m,val[N],giver[M],f[N][7],vis[N],cnt[N],a[M][M][M],b[M][M][M],d[M],dx[]={-1,0,0},dy[]={0,-1,0},dz[]={0,0,-1},maxn=-INF,minn=INF;//giver是发射器的编号，val是美丽度，f[i][j]存i相邻的块，cnt[i]存i的相邻块数，a是立方体，b是标记
struct node{
	int x,y,z;
}block[N];
void print()
{
	cout<<"\n";
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			for(int k=1;k<=n;k++)
			{
				cout<<a[i][j][k]<<" ";
			}
			cout<<"\n";
		}
		cout<<"\n";
	}
}
bool check(int u,int x,int y,int z)
{
	if(x>n||y>n||z>n||a[x][y][z])return 0;
	int tot=0;
	for(int i=0;i<3;i++)
	{
		int xx=x+dx[i],yy=y+dy[i],zz=z+dz[i],v;
		v=a[xx][yy][zz];
		bool flag=0;
		if(!v)continue;
		for(int j=1;j<=cnt[v];j++)
		{
			if(f[v][j]==u)
			{
				flag=1;
				tot++;
				break;
			}
		}
		if(!flag)return 0;
	}
	return tot>1;
}
void build()
{
	queue<int>q;
	block[a[1][1][1]].x=block[a[1][1][1]].y=block[a[1][1][1]].z=vis[a[1][1][1]]=1;
	for(int i=1;i<=3;i++)
	{
		int xx=1-dx[i-1],yy=1-dy[i-1],zz=1-dz[i-1],v=f[a[1][1][1]][i];
		a[xx][yy][zz]=v;
		block[v].x=xx,block[v].y=yy,block[v].z=zz;
		q.push(v);
		vis[v]=1;
	}
	while(!q.empty())
	{
		int u=q.front(),x,y,z;
		x=block[u].x;
		y=block[u].y;
		z=block[u].z;
		// cout<<u<<" "<<x<<" "<<y<<" "<<z<<"\n";
		q.pop();
		for(int i=1;i<=cnt[u];i++)
		{
			int v=f[u][i];
			if(vis[v])
			{
				continue;
			}
			if(check(v,x+1,y,z))//判断位置能不能放
			{
				a[x+1][y][z]=v;
				block[v].x=x+1,block[v].y=y,block[v].z=z;
				vis[v]=1;
			}else if(check(v,x,y+1,z))
			{
				a[x][y+1][z]=v;
				block[v].x=x,block[v].y=y+1,block[v].z=z;
				vis[v]=1;
			}else if(check(v,x,y,z+1))
			{
				a[x][y][z+1]=v;
				block[v].x=x,block[v].y=y,block[v].z=z+1;
				vis[v]=1;
			}
			// cout<<u<<" "<<v<<" "<<block[v].x<<" "<<block[v].y<<" "<<block[v].z<<"\n";
			q.push(v);
		}
		for(int i=1;i<=cnt[u];i++)
		{
			int v=f[u][i];
			if(!vis[v])//找出剩下那个无法判断的位置
			{
				if(!a[x+1][y][z])
				{
					a[x+1][y][z]=v;
					block[v].x=x+1,block[v].y=y,block[v].z=z;
				}else if(!a[x][y+1][z])
				{
					a[x][y+1][z]=v;
					block[v].x=x,block[v].y=y+1,block[v].z=z;
				}else
				{
					a[x][y][z+1]=v;
					block[v].x=x,block[v].y=y,block[v].z=z+1;
				}
				vis[v]=1;
				break;
			}
		}
	}
}
void calc()
{
	int sum=0;
	for(int i=1;i<=m;i++)
	{
		int x=block[giver[i]].x,y=block[giver[i]].y,z=block[giver[i]].z;
		if(d[i]==1)
		{
			while(y<n)
			{
				sum+=(b[x][++y][z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}else if(d[i]==2)
		{
			while(y>1)
			{
				sum+=(b[x][--y][z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}else if(d[i]==3)
		{
			while(x<n)
			{
				sum+=(b[++x][y][z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}else if(d[i]==4)
		{
			while(x>1)
			{
				sum+=(b[--x][y][z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}else if(d[i]==5)
		{
			while(z<n)
			{
				sum+=(b[x][y][++z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}else 
		{
			while(z>1)
			{
				sum+=(b[x][y][--z]^1)*val[a[x][y][z]];
				b[x][y][z]=1;
			}
		}
	}
	maxn=max(maxn,sum),minn=min(minn,sum);
	for(int i=1;i<=m;i++)
	{
		int x=block[giver[i]].x,y=block[giver[i]].y,z=block[giver[i]].z;
		if(d[i]==1)
		{
			while(y<n)
			{
				b[x][++y][z]=0;
			}
		}else if(d[i]==2)
		{
			while(y>1)
			{
				b[x][--y][z]=0;
			}
		}else if(d[i]==3)
		{
			while(x<n)
			{
				b[++x][y][z]=0;
			}
		}else if(d[i]==4)
		{
			while(x>1)
			{
				b[--x][y][z]=0;
			}
		}else if(d[i]==5)
		{
			while(z<n)
			{
				b[x][y][++z]=0;
			}
		}else 
		{
			while(z>1)
			{
				b[x][y][--z]=0;
			}
		}
	}
	return;
}
void dfs(int k)
{
	if(k>m)
	{
		calc();
		return;
	}
	for(int i=1;i<=6;i++)
	{
		d[k]=i;
		dfs(k+1);
	}
}
signed main()
{
	cin>>n;
	string s;
	getchar();
	for(int i=1,x;i<=n*n*n;i++)
	{
		getline(cin,s);
		stringstream sin(s);
		sin>>val[i];
		char c;
		while(sin>>x)
		{
			f[i][++cnt[i]]=x;
		}
		if(cnt[i]==3)
		{
			a[1][1][1]=i;
		}
		if(!val[i])giver[++m]=i;
	}
	build();
	// print();
	dfs(1);
	if(minn==INF)cout<<"0 0";
	else cout<<minn<<" "<<maxn;
	return 0;
}

```
