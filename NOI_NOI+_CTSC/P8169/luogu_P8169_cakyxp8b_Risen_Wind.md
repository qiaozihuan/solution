模拟赛 T3，本来想写个暴力骗分的谁知道骗了 100pts？

首先对于每个起点，我们肯定是越能确定这个起点越好对吧。所以我们可以非常自然的考虑到把这些起点通过某种方式划分成两组甚至多组起点然后再依次解决，在同一组内的起点它们就是无法区分的。

首先考虑怎么区分这样一组起点：我们可以让它们先在安全范围内随意走动，看看能不能走到哪个位置使得这组点当前所在位置的视野内的东西是不同的，这样我们就可以将它们区分开。这个显然可以扫一遍解决，比较那部分用哈希就可以。

如果这一组起点已经无法再分了，那么就考虑计算这一组起点的一条公共路径能经过的金币数。显然就是这几个起点的经过的点都合法时能经过的最多金币数。换句话说就是要让这几个起点能经过的点都合法时的连通块内的金币数。

时间复杂度就是 $T(S)=\sum T(X_i)+O(NMS)$，最坏情况下可以算出是 $O(NMS^2)$，虽然理论跑不过，不过 computers are fast nowadays 所以它过了。

讲起来有点抽象，感觉不如上代码。

（我还用的 dfs 实现的结果它过了）。

```cpp
const int N=406,M=1e4+6,S=66;
struct point{
	int x,y,id;
};
int n,m,cnt,ans[S],fx[4][2]={1,0,0,-1,-1,0,0,1},fx1[8][2]={1,0,0,-1,-1,0,0,1,1,1,1,-1,-1,1,-1,-1},id[M];
char mp[N][N];
bool vis[N<<1][N<<1],b[N<<1][N<<1];
vector<point>v[M];
int H(char c)
{
	if(c=='.'||c=='X'||c=='S')
	{
		return 0;
	}
	else if(c=='#')
	{
		return 1;
	}
	else
	{
		return 2;
	}
}
bool check(int x,int y,vector<point>&p)//检查能否区分
{
	vis[x+N][y+N]=true;
	for(int i=0;i<M;i++)
	{
		id[i]=0;
	}
	int cnt1=0;
	cnt=0;
	for(auto i:p)
	{
		int xx=i.x+x;
		int yy=i.y+y;
		int num=0;
		for(int j=0;j<8;j++)
		{
			int xa=xx+fx1[j][0];
			int ya=yy+fx1[j][1];
			num=num*3+H(mp[xa][ya]);
		}
		if(!id[num])
		{
			id[num]=++cnt;
			cnt1++;
		}
	}
	if(cnt1>1)
	{
		for(auto i:p)
		{
			int xx=i.x+x;
			int yy=i.y+y;
			int num=0;
			for(int j=0;j<8;j++)
			{
				int xa=xx+fx1[j][0];
				int ya=yy+fx1[j][1];
				num=num*3+H(mp[xa][ya]);
			}
			v[id[num]].push_back(i);
		}
		return true;
	}
	for(int i=0;i<4;i++)
	{
		int xx=x+fx[i][0];
		int yy=y+fx[i][1];
		if(vis[xx+N][yy+N])
		{
			continue;
		}
		bool fl=true;
		for(auto j:p)
		{
			if(j.x+xx<1||j.x+xx>n||j.y+yy<1||j.y+yy>m||mp[j.x+xx][j.y+yy]=='#'||mp[j.x+xx][j.y+yy]=='X')
			{
				fl=false;
				break;
			}
		}
		if(fl)
		{
			if(check(xx,yy,p))
			{
				return true;
			}
		}
	}
	return false;
}
int dfs(int x,int y,vector<point>&p)//搜索连通块内的金币数
{
	b[x+N][y+N]=true;
	int mx=0,mn=1e9;
	for(auto i:p)
	{
		mn=min(mn,ans[i.id]);
	}
	mx=max(mx,mn);
	for(int i=0;i<4;i++)
	{
		int xx=x+fx[i][0];
		int yy=y+fx[i][1];
		if(b[xx+N][yy+N])
		{
			continue;
		}
		bool fl=true;
		for(auto j:p)
		{
			if(j.x+xx<1||j.x+xx>n||j.y+yy<1||j.y+yy>m||mp[j.x+xx][j.y+yy]=='X'||mp[j.x+xx][j.y+yy]=='#')
			{
				fl=false;
				break;
			}
		}
		if(fl)
		{
			for(auto j:p)
			{
				if(mp[j.x+xx][j.y+yy]=='o')
				{
					ans[j.id]++;
				}
			}
			mx=max(mx,dfs(xx,yy,p));
		}
	}
	return mx;
}
int solve(vector<point>&p)//划分起点
{
	if(p.size()==1)
	{
		for(int i=0;i<N*2;i++)
		{
			for(int j=0;j<N*2;j++)
			{
				b[i][j]=false;
			}
		}
		return dfs(0,0,p);
	}
	for(int i=0;i<N*2;i++)
	{
		for(int j=0;j<N*2;j++)
		{
			vis[i][j]=false;
		}
	}
	for(int i=1;i<=cnt;i++)
	{
		v[i].clear();
	}
	cnt=0;
	if(check(0,0,p))
	{
		vector<vector<point>>vv;
		for(int i=1;i<=cnt;i++)
		{
			vv.push_back(v[i]);
		}
		int ans=1e9;
		for(auto i:vv)
		{
			ans=min(ans,solve(i));
		}
		return ans;
	}
	else
	{
		for(int i=0;i<N*2;i++)
		{
			for(int j=0;j<N*2;j++)
			{
				b[i][j]=false;
			}
		}
		return dfs(0,0,p);
	}
}
signed main()
{
	n=read(),m=read();
	int cnt=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			cin>>mp[i][j];
		}
	}
	vector<point>p;
	int num=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			if(mp[i][j]=='S')
			{
				p.push_back((point){i,j,++num});
			}
		}
	}
	write(solve(p));
	return 0;
}
```

我说这真的有紫吗？
