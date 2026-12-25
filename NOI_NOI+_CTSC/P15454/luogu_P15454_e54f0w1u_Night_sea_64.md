一眼考虑 dp。

发现合并一个点 $x$ 和它的儿子的子树时，若有一个儿子 $y$ 的子树里面有点没被照亮，那么目前最有可能照亮它的就是 $x$。原因很简单，因为在已知 $y$ 的子树里的操作没有照亮那个点的情况下，$x$ 在其他点里就是离那个点最近的点。而目前 $x$ 聚集了子树中所有的操作，所以它也一定是子树中最亮的点，所以用 $x$ 来照亮是最容易的。

所以说 dp 状态只需要记录 $f_{x,i,j}$ 表示 $x$ 的子树内，用了 $i$ 个操作（也代表 $x$ 这个点的亮度为 $i$），最远的没被点亮的点离 $x$ 距离为 $j-1$ 时的最小代价。$j=0$ 表示子树中没有没被点亮的点。

直接转移的话，发现需要给 $j$ 这一维取 max，那么不妨修改状态，直接维护在 $j$ 这一维上的前缀 min，即意义变为最远的没被点亮的点离 $x$ 距离不超过 $j$。

发现此时仍然是 $O(n^4)$ 的。不妨令子树中操作的数量不超过子树大小。不难发现如果只想照亮整个子树这是足够的，但是如果想顺便照亮子树外的点就不对了。但是这样的话可以在 dp 到子树外需要补的时候再补上来。实现时将输入的点权变为子树点权 min 即可。

时间复杂度 $O(n^3)$。空间复杂度如果为 $O(n^3)$ 就会爆，所以应该儿子向父亲传一个 vector 作为儿子的 dp 值，父亲转移完之后就能销毁掉它，于是空间复杂度降为 $O(n^2)$。

```cpp
#include<iostream>
#include<vector>
#define int long long
using namespace std;
int n;
const int nr=710,inf=1e18;
int a[nr];
vector<int>v[nr];
int sz[nr];
vector<vector<int>>dfs(int x,int last)
{
	sz[x]=0;
	vector<vector<int>>f;
	f.push_back(vector<int>(n+1,0));
	for(auto y:v[x])
		if(y!=last)
		{
			vector<vector<int>>g=dfs(y,x);
			a[x]=min(a[x],a[y]);
			for(int i=1;i<=sz[y];i++)f.push_back(vector<int>(n+1,inf));
			for(int i=sz[x];i>=0;i--)
			{
				for(int j=1;j<=sz[y];j++)
					for(int k=0;k<=n;k++)
						f[i+j][k]=min(f[i+j][k],f[i][k]+g[j][k]);
				//j=0
				for(int k=0;k<=n;k++)f[i][k]=min(inf,f[i][k]+g[0][k]);
			}
			sz[x]+=sz[y];
		}
	sz[x]++;
	f.push_back(vector<int>(n+1,inf));
	for(int i=0;i<=sz[x];i++)
	{
		for(int j=n;j>=1;j--)f[i][j]=f[i][j-1];
		f[i][0]=inf;
	}
	for(int i=0;i<sz[x];i++)
		for(int j=0;j<=n;j++)
			f[i+1][j]=min(f[i+1][j],f[i][j]+a[x]);
	for(int i=1;i<=sz[x];i++)
		for(int j=0;j<=i;j++)f[i][j]=f[i][i];
	return f;
}
signed main()
{
	cin>>n;
	for(int i=2;i<=n;i++)
	{
		int x;
		cin>>x;
		v[x].push_back(i);
	}
	for(int i=1;i<=n;i++)cin>>a[i];
	vector<vector<int>>f=dfs(1,0);
	int ans=inf;
	for(int i=0;i<=n;i++)ans=min(ans,f[i][0]);
	cout<<ans<<'\n';
	return 0;
}
```
