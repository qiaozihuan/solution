显然把工人和机器的关系视作一个二分图。

考虑这个二分图合法必然满足任意匹配都可以得到一组完美匹配。

考虑什么样的二分图是合法的。

可以发现必须每个连通块都满足两部分点数相同且是完全二分图。

充分性显然，必要性考虑反证，假设存在一个不符合我们上面条件的二分图但是合法。

我们在一个连通块 $G$ 内找两个没有直接连边的左部点和右部点 $u,v$ 。

考虑去掉这两个点后的图。

如果还有完美匹配，直接用这个匹配，此时 $u,v$ 均无法匹配，爆掉了；

否则根据 Hall 定理，去掉 $u,v$ 时左侧必然存在一个点集 $S$ 使得和它相邻的右部点集 $S'$ 大小比它小，由于 $G$ 联通，$S'$ 中必然有点和 $S$ 外的点相邻，直接将这样的点和 $S$ 外点匹配掉 $S$ 就爆掉了。

好的现在我们再来看题目要我们做什么。

原来有连边的部分必须分在一起，即你有一些左右部点数对 $(a_i,b_i)$，你需要把它们拼成左右部点数相同的点对，代价是单边点数的平方和减去边数。

此时直接开搜，对剩下点数对记忆化，每次暴力枚举一些集合合成一个左右部点数相同的点对即可。

可以发现本质不同状态数是少的，最坏 $43008$ 个，可以通过。

参考代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define un unsigned
#define INF 214748364719260817ll
using namespace std;
ll T,n;
string s[26];
ll f[55];
ll find(ll x)
{
	return x==f[x]?x:f[x]=find(f[x]);
}
ll val[26][26];
bool vis[51];
vector<pair<ll,ll>>to;
vector<ll>c;
map<vector<ll>,ll>res;
ll dfs(vector<ll>nc);
ll done(ll nw,ll l,ll r,vector<ll>xs)
{
	if(nw==xs.size())
	{
		if(!l&&!r)return INF;
		if(l==r)return dfs(xs)+l*l;
		return INF;
	}
	ll res=INF;
	for(ll i=0;i<=xs[nw];++i)
	{
		xs[nw]-=i;
		res=min(res,done(nw+1,l+i*to[nw].first,r+i*to[nw].second,xs));
		xs[nw]+=i;
	}
	return res;
}
ll dfs(vector<ll>nc)
{
	if(res.count(nc))return res[nc];
	bool ko=1;
	for(auto it:nc)ko&=(it==0);
	if(ko)return 0;
	return res[nc]=done(0,0,0,nc);
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	for(ll sb=1;sb<=T;++sb)
	{
		res.clear();
		cin>>n;
		for(ll i=1;i<=n;++i)cin>>s[i],s[i]=" "+s[i];
		for(ll i=1;i<=2*n;++i)f[i]=i;
		ll cot=0;
		for(ll i=1;i<=n;++i)
			for(ll j=1;j<=n;++j)
				if(s[i][j]-'0')
				f[find(i)]=find(j+n),++cot;
		memset(vis,0,sizeof(vis));
		memset(val,0,sizeof(val));
		ll sum=0;
		for(ll i=1;i<=2*n;++i)
		{
			if(find(i)!=i)continue;
			ll cnt[2]={0,0};
			for(ll j=1;j<=2*n;++j)
			if(find(j)==i)++cnt[j>n];
			if(cnt[0]==cnt[1])sum+=cnt[0]*cnt[0];
			else ++val[cnt[0]][cnt[1]];
		}
		to.clear();c.clear();
		for(ll i=0;i<=n;++i)
			for(ll j=0;j<=n;++j)
			if(val[i][j])to.emplace_back(make_pair(i,j)),c.emplace_back(val[i][j]);
		cout<<"Case #"<<sb<<": "<<sum+dfs(c)-cot<<'\n';
	}
}
```
