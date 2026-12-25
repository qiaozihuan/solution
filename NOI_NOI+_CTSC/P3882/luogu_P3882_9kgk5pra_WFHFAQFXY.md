# 前置知识
二分图匹配（这里用的是匈牙利算法）
# 主体思路
观察题面。

### 现在是预处理原图

发现每一个已有的点之间不用管会不会攻击，只需要关注新放的位置即可。

观察后我们发现，如果正着枚举每一个点后再看是否会和原来的冲突很麻烦，不如反着来看，原来的点被新放的攻击了，也就可以看成原来的点都是斜着攻击的，被攻击的地方不能放新的棋子。

而且每个原棋子之间的攻击范围也会被原本有的棋子挡住。

总共细节也就这么多了，我这里把原棋子位置和能否可以放点用两个不同的数组存下来。

### 接下来是二分图建图

发现每一个点要么被左上到右下覆盖，要么被左下到右上的覆盖，否则这个位置就可以放一个新的棋子，会更优。

那么我们就可以预处理出每一个能放的点会被哪两个东西覆盖（编号），然后跑二分图匹配即可。

# AC 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define sn 1000005
using namespace std;
int vt[sn],mat[sn],n,m,ans,mpu[1050][1050],mpd[1050][1050],cnt,tnc,hor[8][2]={{2,1},{-2,1},{2,-1},{-2,-1},{-1,2},{1,2},{-1,-2},{1,-2}};
char gt[1050][1050];
bool put[1050][1050],vis[1005][1005];
vector<int> gr[sn];
bool dfs(int nw,int tg)
{
	if(vt[nw]==tg)
	{
		return false;
	}
	vt[nw]=tg;
	for(auto i:gr[nw])
	{
		if(!mat[i]||dfs(mat[i],tg))
		{
			mat[i]=nw;
			return true;
		}
	}
	return false;
}
void solve();
signed main(){
	solve();
	return 0;
}
void solve()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			cin>>gt[i][j];
		}
	}
	for(int i=0;i<=n+1;i++)
	{
		for(int j=0;j<=m+1;j++)
		{
			if(i==0||i==n+1||j==0||j==m+1||gt[i][j]!='.')
			{
				put[i][j]=true;
				vis[i][j]=true;
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(vis[i][j])
			{
				for(int k=1;;k++)
				{
					put[i-k][j-k]=true;
					if(vis[i-k][j-k])
					{
						break;
					}
				}
				for(int k=1;;k++)
				{
					put[i+k][j-k]=true;
					if(vis[i+k][j-k])
					{
						break;
					}
				}
				for(int k=1;;k++)
				{
					put[i-k][j+k]=true;
					if(vis[i-k][j+k])
					{
						break;
					}
				}
				for(int k=1;;k++)
				{
					put[i+k][j+k]=true;
					if(vis[i+k][j+k])
					{
						break;
					}
				}
				if(gt[i][j]=='K')
				{
					put[i-1][j]=true;
					put[i+1][j]=true;
					put[i][j-1]=true;
					put[i][j+1]=true;
				}
				if(gt[i][j]=='N')
				{
					for(int k=0;k<=7;k++)
					{
						int dx=i+hor[k][0];
						int dy=j+hor[k][1];
						if(dx<=n&&dy<=m&&dx>=1&&dy>=1)
						{
							put[dx][dy]=true;
						}
					}
				}
				if(gt[i][j]=='P')
				{
					put[i+1][j-1]=true;
					put[i+1][j+1]=true;
				}
				if(gt[i][j]=='R')
				{
					for(int k=i+1;;k++)
					{
						put[k][j]=true;
						if(vis[k][j])
						{
							break;
						}
					}
					for(int k=j+1;;k++)
					{
						put[i][k]=true;
						if(vis[i][k])
						{
							break;
						}
					}
					for(int k=i-1;;k--)
					{
						put[k][j]=true;
						if(vis[k][j])
						{
							break;
						}
					}
					for(int k=j-1;;k--)
					{
						put[i][k]=true;
						if(vis[i][k])
						{
							break;
						}
					}
				}
				if(gt[i][j]=='Q')
				{
					for(int k=i+1;;k++)
					{
						put[k][j]=true;
						if(vis[k][j])
						{
							break;
						}
					}
					for(int k=j+1;;k++)
					{
						put[i][k]=true;
						if(vis[i][k])
						{
							break;
						}
					}
					for(int k=i-1;;k--)
					{
						put[k][j]=true;
						if(vis[k][j])
						{
							break;
						}
					}
					for(int k=j-1;;k--)
					{
						put[i][k]=true;
						if(vis[i][k])
						{
							break;
						}
					}
				}
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(!vis[i][j])
			{
				if(vis[i-1][j-1])
				{
					tnc++;
					mpd[i][j]=tnc;
				}
				else
				{
					mpd[i][j]=mpd[i-1][j-1];
				}
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(!vis[i][j])
			{
				if(vis[i-1][j+1])
				{
					cnt++;
					mpu[i][j]=cnt;
				}
				else
				{
					mpu[i][j]=mpu[i-1][j+1];
				}
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(!put[i][j])
			{
				gr[mpu[i][j]].push_back(mpd[i][j]);
			}
		}
	}
	for(int i=1;i<=cnt;i++)
	{
		if(dfs(i,i))
		{
			ans++;
		}
	}
	cout<<ans;
}
```

# 类似题目

（只是方法类似）

[10945](https://www.luogu.com.cn/problem/P10945)

[6062](https://www.luogu.com.cn/problem/P6062)

[2825](https://www.luogu.com.cn/problem/P2825)
