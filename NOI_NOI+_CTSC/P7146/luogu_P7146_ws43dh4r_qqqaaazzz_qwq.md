另一个做法。

因为图随机而且边数**特别少**，所以猜测连通块大小不会很大，或许直接 $2^{|V|}$ 就草过去了？

这是错的。事实证明可以有大小为 $2000$ 的连通块。

那，我猜测它是广义串并联图，直接 DP？

呃，看其他题解是这么说的，但是感觉代码不好写。

**我们猜测每个连通块特别接近一棵树。** 打个表验证一下发现非树边数量有 $99.99\%$ 的概率小于等于 $5$ 条。 所以直接枚举非树边两侧的点的颜色，然后跑树形 DP 就行了。

复杂度 $\Theta(能过)$，luogu 最大点 < 100ms。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
using namespace std;
/*
by qqqaaazzz
*/
int n,m;
int x[500010],y[500010],a[500010],z[500010];
const int q = 101,b = 137,p = 1000000007;
vector<pair<int,int> > v[500010];
int vis[500010];
int cnt;

vector<pair<pair<int,int>,int> > no;
vector<int> dai;
int is[500010],dpt[500010];
int have[500010];

void dfs(int d,int fa){
	have[d] = -1;//无限制 
	
	dpt[d] = dpt[fa]+1;
	vis[d] = 1;
	
	for (auto i : v[d]){
		if(i.first!=fa){
			if(vis[i.first]==0) dfs(i.first,d);
			else if(dpt[i.first]<dpt[d]){
				//ok 1 个 
				no.push_back({{i.first,d},i.second});
				is[i.first] = is[d] = 1;
			}
		}
	}
	if(is[d]) dai.push_back(d);
}
int f[500010][2];

void check(int d){
	f[d][0] = f[d][1] = 0;
	if(have[d]==0) f[d][1] = -1e18;
	if(have[d]==1) f[d][0] = -1e18;
	for (auto i : v[d]){
		if(dpt[i.first]==dpt[d]+1){
			check(i.first);
			f[d][1] += max(f[i.first][0],f[i.first][1]-i.second);
			f[d][0] += max(f[i.first][0],f[i.first][1]);
		}
	}
	f[d][1] += a[d];
}
int final;

void find(int cur,int rt){
	if(cur==dai.size()){
		check(rt);
		int qaq = max(f[rt][1],f[rt][0]);
		for (auto f : no) if(have[f.first.first]&&have[f.first.second]) qaq -= f.second;
		final = max(final,qaq);
		return;
	}
	have[dai[cur]] = 1;
	find(cur+1,rt);
	have[dai[cur]] = 0;
	find(cur+1,rt);
}
map<pair<int,int>,int> mp;

signed main()
{
	cin >> n >> m >> x[0] >> y[0] >> a[0] >> z[0];
	for (int i=1;i<=n;i++) a[i] = (a[i-1]*q+b)%p;
	for (int i=1;i<=m;i++) x[i] = (x[i-1]*q+b)%p;
	for (int i=1;i<=m;i++) y[i] = (y[i-1]*q+b)%p;
	for (int i=1;i<=m;i++) z[i] = (z[i-1]*q+b)%p;
	
	for (int i=1;i<=m;i++){
		x[i] = x[i]%n+1;
		y[i] = y[i]%n+1;
		if(x[i]>y[i]) swap(x[i],y[i]);
		if(mp.find({x[i],y[i]})!=mp.end()||x[i]==y[i]) continue;
		mp[{x[i],y[i]}] = 1;
		
		v[x[i]].push_back({y[i],z[i]});
		v[y[i]].push_back({x[i],z[i]});
	}
	int ans = 0;
	for (int i=1;i<=n;i++){
		if(!vis[i]){
			no.clear();
			dai.clear();
			
			dfs(i,0);
			final = 0;
			find(0,i);
			ans += final;
		}
	}
	cout << ans;
	return 0;
}
```
