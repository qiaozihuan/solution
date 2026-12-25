这蓝题有点困难。

考虑从 $(1,1,1,\dots,1)$ 走到 $(p_1,p_2,\dots,p_n)$。有些维度可能先到，那么它可以在某条边上来回跳，即在一张图上，如果 $n$ 条边可达，那么 $n+2$ 条边也可达。

那么一个点需要分别处理一下到这个点的走奇/偶条边的最短路。边权都是 $1$，BFS 即可。第 $k$ 张图第 $x$ 个点的走奇数条边的最短路记为 $o_{x,k}$，偶数记为 $e_{x,k}$。

从 $(1,1,1,\dots,1)$ 走到 $(p_1,p_2,\dots,p_n)$ 的最短路可以表示为这个：
$$
\min\{\max\{o_{p_i,i}\},\max\{e_{p_i,i}\}\} \\
=\max\{o_{p_i,i}\} + \max\{e_{p_i,i}\}-\max\{\max\{o_{p_i,i}\},\max\{e_{p_i,i}\}\}\\
= \max\{o_{p_i,i}\} + \max\{e_{p_i,i}\} - \max\{\max\{o_{p_i,i},e_{p_i,i}\}\}\\
$$

现在变成三个只和点权的 $\max$ 有关的东西了。而对于这种，只需要按照点权排序，加入第 $i$ 个点时的答案就是其余的图已经加入的点的数量的乘积。这个维护起来显然是简单的。三次点权分别是 $o,e,\max\{o,e\}$。

复杂度可以线性，只是我逆元懒得线性处理。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll,ll> pii;
const ll mod=1e9+7,inf=1e18;
ll k,v,uu,vv,prod,ans,cntpos,lstcnt,n[50005],m[50005];
ll inv[200005];
ll cnt[50005],dis[200005][2];
ll w[200005],gr[200005];
ll p[200005];
vector<ll> son[200005];
bool vis[200005][2];
bool cmp(ll x,ll y){return w[x]<w[y];}
ll qpow(ll x,ll y){ll res=1;while(y){if(y&1)res=res*x%mod;y>>=1;x=x*x%mod;}return res;}
void dij(ll x)
{
	for(int i=x;i<=v;i++) dis[i][0]=inf,dis[i][1]=inf;
	dis[x][0]=0;
	queue<pii> q;
	q.push({x,0});
	vis[x][0]=true;
	while(!q.empty())
	{
		pii nd=q.front();
		q.pop();
		for(int i=0;i<son[nd.first].size();i++)
			if(!vis[son[nd.first][i]][nd.second^1])
			{
				dis[son[nd.first][i]][nd.second^1]=dis[nd.first][nd.second]+1; 
				vis[son[nd.first][i]][nd.second^1]=true;
				q.push({son[nd.first][i],(nd.second^1)});
			}
	}
}
ll cac()
{
	ll res=0;
	prod=0,cntpos=0,lstcnt=0;
	for(int i=1;i<=k;i++) cnt[i]=0;
	for(int i=1;i<=v;i++) p[i]=i;
	sort(p+1,p+v+1,cmp);
	for(int i=1;i<=v;i++)
	{
		lstcnt=cntpos;
		ll tt=prod*inv[cnt[gr[p[i]]]]%mod;
		if(!cnt[gr[p[i]]]) cntpos++;
		cnt[gr[p[i]]]++;
		if(cntpos==k&&lstcnt<k)
		{
			prod=1;
			for(int j=1;j<=k;j++) prod=prod*cnt[j]%mod;
			tt=prod;
		}
		if(w[p[i]]<inf) res=(res+w[p[i]]*tt)%mod;
		prod=prod*inv[cnt[gr[p[i]]]-1]%mod*cnt[gr[p[i]]]%mod;
	}
	return res;
}
int main()
{
	inv[0]=1; 
	for(int i=1;i<=200000;i++) inv[i]=qpow(i,mod-2);
	scanf("%lld",&k);
	for(int i=1;i<=k;i++)
	{
		scanf("%lld%lld",&n[i],&m[i]);
		for(int j=v+1;j<=v+n[i];j++) gr[j]=i;
		for(int j=1;j<=m[i];j++)
		{
			scanf("%lld%lld",&uu,&vv);
			son[uu+v].push_back(vv+v);
			son[vv+v].push_back(uu+v);
		}
		v+=n[i];
		dij(v-n[i]+1);
	}
	for(int i=1;i<=v;i++) w[i]=dis[i][0];
	ans+=cac();
	for(int i=1;i<=v;i++) w[i]=dis[i][1];
	ans+=cac();
	for(int i=1;i<=v;i++) w[i]=max(dis[i][0],dis[i][1]);
	ans-=cac();
	printf("%lld\n",(ans%mod+mod)%mod);
	return 0;
}
```
