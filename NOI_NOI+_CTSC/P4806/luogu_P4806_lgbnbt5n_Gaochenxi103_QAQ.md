### 做法
>题意大概是给一个图，保证所有的点联通。你可以选择一条边将它的代价优化 $D$，最小优化至为 $0$。然后你需要考虑将原先给出的 $n-1$ 条边形成的生成树在最后是 MST 的前提下（不同优化边权方案之中最小的 MST），使得边在前 $n-1$ 个输入的边尽可能多的，最后输出不在前 $n-1$ 个输入的边的数量。

然后首先对于部分分 $D=0$ 就是一条边都不能优化。那么我们之间跑 MST，统计最小修改次数。

那么对于 $D>0$，我们分类讨论。当最原先的 MST 中最大的边 $ms>=D$，说明可以直接对答案优化 $D$。在最后总花费最小的前提下一定最优。（**花费是指生成树中边权之和**）当 $mx<D$ 时，可能 MST 中最大只能优化 $mx$ 的花费，但其他边权大于 $mx$ 的可以优化更多的值。

这里我的做法是依次尝试优化每个边，并且将优化的这条边连起来。那么分两种情况，第一种：这条边是原先的MST 中的，那么不会出现环的情况之间更新最值就可以了；如果不是原先 MST 中的，用 LCA 找到环上除自己以外的最大边计算花费，计算是不是能够更新总花费。在于当前最优花费相同的情况下再看看是不是这个被删掉的最大花费边是不是一定是前 $n-1$ 个输入的边，看看会不会增加不在前 $n-1$ 个的数量。

细节可以自己推一下，整体类似于严格次小生成树。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
int n,m,d,fa[N];
bool vis[N];
int find(int x)
{
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
struct S{
	int u,v,w,id;
}; 
vector<S>g,f;
bool cmp(S x,S y)
{
	if(x.w==y.w)return x.id<y.id;
	return x.w<y.w;
}
vector<pair<int,int> >G[N];
int dp[N][35],dep[N],stok[N][35];
bool stgk[N][35];
map<int,int> mp;
void dfs(int u,int fa)
{
	dep[u]=dep[fa]+1;
	for(auto V:G[u])
	{
		int v=V.first;
		int id=V.second;
		if(v==fa)continue;
		dp[v][0]=u;
		stok[v][0]=g[id].w;
//		cout<<"u: "<<u<<" v: "<<v<<" id: "<<id<<"\n";
		if(mp[id]<=n-1)stgk[v][0]=1;
		for(int i=1;i<=30;i++)dp[v][i]=dp[dp[v][i-1]][i-1];
		for(int i=1;i<=30;i++)
		{
			stok[v][i]=max(stok[v][i-1],stok[dp[v][i-1]][i-1]);
			if(stok[v][i-1]==stok[dp[v][i-1]][i-1]) stgk[v][i]=0;
			else
			{
				if(stok[v][i-1]<stok[dp[v][i-1]][i-1]) stgk[v][i]=stgk[dp[v][i-1]][i-1];
				else stgk[v][i]=stgk[v][i-1];
			}
		}
		dfs(v,u);
	}
}
int D(int x,int y)
{
	if(dep[x]<dep[y])swap(x,y);
//	cout<<"x: "<<x<<" y: "<<y<<" LCA: ";
	int cnt=dep[x]-dep[y];
	int res=0;//最大边长度
	bool flag=true;//是否必须为初始选边 
	for(int i=30;i>=0;i--)
	{
		if(cnt>=(1<<i))
		{
			if(res<stok[x][i])
			{
				res=stok[x][i];
				flag=stgk[x][i];
			}
			else if(res==stok[x][i])
			{
				flag&=stgk[x][i];
			}
			x=dp[x][i];
			cnt-=(1<<i);
		}
	}
	if(x==y)
	{
//		cout<<x<<"\n";
		if(flag)return -res;
		else return res;
	}
	for(int i=30;i>=0;i--)
	{
		if(dp[x][i]!=dp[y][i])
		{
			if(res<stok[x][i])
			{
				res=stok[x][i];
				flag=stgk[x][i];
			}
			else if(res==stok[x][i])
			{
				flag&=stgk[x][i];
			}
			if(res<stok[y][i])
			{
				res=stok[y][i];
				flag=stgk[y][i];
			}
			else if(res==stok[y][i])
			{
				flag&=stgk[y][i];
			}
			x=dp[x][i];
			y=dp[y][i];
		}
	}
	int i=0;
	if(res<stok[x][i])
	{
		res=stok[x][i];
		flag=stgk[x][i];
	}
	else if(res==stok[x][i])
	{
		flag&=stgk[x][i];
	}
	if(res<stok[y][i])
	{
		res=stok[y][i];
		flag=stgk[y][i];
	}
	else if(res==stok[y][i])
	{
		flag&=stgk[y][i];
	}
//	cout<<dp[x][0]<<"\n";
	if(flag)return -res;
	else return res;
}
signed main()
{
//	freopen("energy50.in","r",stdin);
//	freopen("energy.out","w",stdout);
    ios::sync_with_stdio(0);
    cout.tie(0);
    cin.tie(0);
	cin>>n>>m>>d;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;
		cin>>u>>v>>w;
		g.push_back({u,v,w,i});
	}
	int ans=n-1;
	sort(g.begin(),g.end(),cmp);
	int mx=0;
	int W=0;
	for(int i=1;i<=n;i++)fa[i]=i;
	int cnt=n-1;
	for(int i=0;i<m&&cnt>0;i++)
	{
		int u=g[i].u;
		int v=g[i].v;
		if(find(u)==find(v))continue;
		fa[find(v)]=find(u);
		G[u].push_back({v,i});
		G[v].push_back({u,i});
		mp[i]=g[i].id;
//		cout<<"u: "<<u<<" v: "<<v<<"\n";
		vis[g[i].id]=true;
		if(g[i].id<=n-1)ans--;
		cnt--;
		W+=g[i].w;
		mx=max(mx,g[i].w);
	}
//	cout<<ans<<"\n";
//	cout<<"W: "<<W<<"\n";
	if(mx>=d) cout<<ans;	
	else
	{
		dfs(1,0);
		int res=W;//最小花费 
		int buff=ans; 
//		cout<<res<<"\n";
		for(auto R:g)
		{
			int u=R.u;
			int v=R.v;
			int id=R.id;
			int w=R.w;
			int val=D(u,v);//负数表示最大边是前n-1个输入的，会原先修改次数
			//为什没有判断是不是在原先 MST 中？因为这里计算出的 val 是一个合法且在环上是最小的，对答案没有影响
			int va=W+max(0LL,w-d)-abs(val);
//			cout<<"u: "<<u<<" v: "<<v<<" w: "<<w<<" val: "<<val<<"\n";
//			cout<<va<<" "<<res<<" id: "<<id<<"\n";
			if(va<res)
			{
				res=va;
				if(val<0 && id>n-1)
				{
					buff=ans+1;
				}
				else if(val<0 || id>n-1)
				{
					buff=ans;
				}
				else
				{
					buff=ans-1;
				}
			}
			else if(va==res)
			{
				if(val<0 && id>n-1)
				{
					buff=min(buff,ans+1);
				}
				else if(val<0 || id>n-1)
				{
					buff=min(buff,ans);
				}
				else
				{
					buff=ans-1;
				}
			}
		}
//		cout<<res<<"\n";
		cout<<buff<<"\n";
	}
    return 0;
}
```
