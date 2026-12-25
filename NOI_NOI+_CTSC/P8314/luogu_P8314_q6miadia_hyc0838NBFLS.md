注意到这道题目和 [P15472](https://www.luogu.com.cn/problem/P15472) 也是十分之像好吧。~~所以我是不是捡了两个题解？~~

这两道题不同的地方就在于是否要把选择的点给输出来。

选择点的过程就是按照答案再跑一遍 dfs，求出 $$nxt_{u}=0$$ 的点。跑完之后选的点个数不够就继续补选。

至于如何计算答案，看到“最大值最小”这一表述，我们就能够猜到要二分了。对于二分出来的 $$mid$$，用 $$nxt_{u}$$ 来表示节点 $$u$$ 到距离它最近的被选点的距离，用 $$d_{u}$$ 来表示该点到最深的未被一个被选中点覆盖的子孙的距离。

如果 $$d_{u}+nxt_{u}\le mid$$，则它的所有子孙肯定会被覆盖，直接给 $$d_{u}$$ 赋值 $$inf$$。

如果该点是根节点，或者它父亲如果被选择也无法覆盖它最深的儿子，那么它就只被选择了。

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
	for(int i=1;i<n;i++){
		int u,v;
		ll w;
		scanf("%d%d%lld",&u,&v,&w);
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
	printf("%lld\n",ans);
	dfs(ans,1,0,0);
	for(int i=1;i<=n;i++){
		if(nxt[i]==0){
			printf("%d ",i);
			vis[i]=1;
			sum++;
		}
	}
	if(sum<m){//这里如果点的个数还没到 m 个，要挑几个给它补齐
		for(int i=1;i<=n;i++){
			if(!vis[i]){
				printf("%d ",i);
				sum++;
			}if(sum>=m){
				break;
			}
		}
	}
	return 0;
}
```
