这道题目和 [P8314](https://www.luogu.com.cn/problem/P8314) 简直一模一样，改一下输入方式就好了。

拿到题目，我们需要知道放完消防站之后节点到消防站最大值最小是多少，看到这个描述，立马想到要二分 ~~（其实也可以用标签来想到）~~。

考虑二分答案，考虑该距离为 $$mid$$ 时，从叶子节点往上爬。用 $$nxt_{u}$$ 来表示节点 $$u$$ 到距离最近的消防站的距离，用 $$d_{u}$$ 来表示该点到最深的未被消防站覆盖的子孙的距离。

如果 $$d_{u}+nxt_{u}\le mid$$ 则不必在意，它的所有子孙肯定会被覆盖，直接给 $$d_{u}$$ 赋值 $$inf$$。

如果该点是根节点或者它父亲如果是消防站也无法覆盖它最深的儿子，那么它就只能是消防站了。

这样，我们就轻松地切了一道**紫题**！！！

放个代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 200010
#define pii pair<int,long long>
#define mp make_pair
#define fi first
#define se second
#define pb push_back
using namespace std;
const ll inf=1e18;
int n,m,cnt,sum,vis[N];
ll d[N],nxt[N],l,r,ans;
vector<pii>g[N];
void dfs(ll mid,int u,int fa,ll dis){
	nxt[u]=inf;
	d[u]=0;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i].fi;
		ll w=g[u][i].se;
		if(v!=fa){
			dfs(mid,v,u,w);
			nxt[u]=min(nxt[u],nxt[v]+w);
			d[u]=max(d[u],d[v]+w);		
		}
	}
	if(d[u]+nxt[u]<=mid){
		d[u]=-inf;
	}
	if(d[u]!=-inf){
		if(fa==0||d[u]+dis>mid){
			d[u]=-inf;
			nxt[u]=0;
			cnt++;
		}
	}
}
bool check(ll mid){
    cnt=0;
   	dfs(mid,1,0,0);
    if(cnt<=m){
    	return 1;
	}
    return 0;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=2;i<=n;i++){
		int u=i,v;
		ll w;
		scanf("%d%lld",&v,&w);
		g[u].pb(mp(v,w));
		g[v].pb(mp(u,w));
	}
	l=0;
	r=inf;
	while(l<=r){
		ll mid=(l+r)>>1;
		if(check(mid)){
			ans=mid;
			r=mid-1;
		}else{
			l=mid+1;
		}
	}
	printf("%lld",ans);
	return 0;
}
```
