由限制可知，若以 $1$ 为根，那么遍历到的点的深度是不降的。可以对于每一层 dp，其中第 $i$ 层表示深度为 $i$ 的点。$f_i$ 表示选择到第 $i$ 层且以 $i$ 结尾的方案数。

转移就是枚举相邻两层的点进行转移。可以预处理出层内转移 $K$ 需要的最小值，不符合条件可以直接输出 $0$，这样层内的转移不需要考虑了，乘上一个阶乘即可，$O(n^2q)$。

观察一下，发现同一层的 dp 值是相同的。这是因为若 $j$ 转移到 $i$，且 $j$ 在第 $i$ 层的 LCA 子树内，那么 $i,j$ 间的距离不会超过第 $i$ 层转移需要的距离，因此肯定合法；若在子树外，画图可以发现要么都能转移，要么都不能转移，因此 dp 值相同，可以优化一维转移，这样就是 $O(nq)$ 的。

然后把阶乘提出来可以发现，剩余的部分就是每一层能转移的点个数的乘积，因此离线下来双指针解决即可。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define N 500005
using namespace std;
int n,m,dep[N],sz[N],wc[N],top[N],f[N],fac[N],res[N],vis[N],inv[N];
vector<int>v[N],d[N];
vector<pair<int,int> >tmp;
pair<int,int>w[N];
void dfs1(int k,int fa)
{
	f[k]=fa;
	dep[k]=dep[fa]+1;
	sz[k]=1;
	d[dep[k]].push_back(k);
	for(int now:v[k])
	{
		if(now==fa) continue;
		dfs1(now,k);
		sz[k]+=sz[now];
		if(sz[now]>sz[wc[k]]) wc[k]=now;
	}
	return;
}
void dfs2(int k,int Top)
{
	top[k]=Top;
	if(wc[k]) dfs2(wc[k],Top);
	for(int now:v[k]) if(now!=f[k]&&now!=wc[k]) dfs2(now,now);
}
int LCA(int x,int y)
{
	while(top[x]!=top[y])
	{
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=f[top[x]];
	}
	if(dep[x]<dep[y]) return x;
	return y;
}
void solve()
{
	cin>>n>>m;
	for(int i=1;i<n;i++)
	{
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	dfs1(1,0);
	dfs2(1,0);
	int maxx=0,D=*max_element(dep+1,dep+n+1);
	for(int i=1;i<=n;i++)
	{
		if(d[i].empty()) break;
		int lca=d[i][0];
		for(int j:d[i]) lca=LCA(lca,j);
		maxx=max(maxx,i*2-dep[lca]*2);
	}
	for(int i=1;i<D;i++)
	{
		for(int j:d[i])
		{
			int k=d[i+1][0];
			tmp.push_back({dep[j]+dep[k]-2*dep[LCA(j,k)],i});
		}
	}
	int all=1;
	for(int i=2;i<=D;i++) all=1ll*all*fac[d[i].size()-1]%mod;
	for(int i=1;i<=m;i++) cin>>w[i].first,w[i].second=i;
	sort(w+1,w+m+1);
	sort(tmp.begin(),tmp.end());
	for(int i=1,j=-1,ans=1ll*all*d[D].size()%mod;i<=m;i++)
	{
		while(j+1<tmp.size()&&tmp[j+1].first<=w[i].first)
		{
			j++;
			if(vis[tmp[j].second]) ans=1ll*ans*inv[vis[tmp[j].second]]%mod;
			vis[tmp[j].second]++;
			ans=1ll*ans*vis[tmp[j].second]%mod;
		}
		res[w[i].second]=ans;
	}
	for(int i=1;i<=m;i++) if(w[i].first<maxx) res[w[i].second]=0;
	for(int i=1;i<=m;i++) cout<<res[i]<<" ";
	cout<<"\n";
	for(int i=1;i<=n;i++) v[i].clear(),d[i].clear(),wc[i]=vis[i]=0;
	tmp.clear();
	return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	fac[0]=1;
	for(int i=1;i<=500000;i++) fac[i]=1ll*fac[i-1]*i%mod;
	inv[1]=1;
	for(int i=2;i<=500000;i++) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
