[题目链接](/problem/P17427)
## 思路
这道题显然需要一些性质。  
为了方便表述，我们定义 $dfn_i$ 为第 $i$ 个点的拓扑序，$dist(u,v,l)$ 表示从 $u$ 到 $v$ 的重量和模 $k$ 的值为 $l$ 时的获得的最大价值，$Edge$ 表示所以边的集合。

### 性质1
> 当存在一条边 $(u,v)$ 时，对于每一个 $x$ 满足 $u$ 可达 $x$，$x$ 可达 $v$，有 $dfn_u<dfn_x<dfn_v$。

:::info[证明]
原图是 DAG，有可达关系 $a\to b$，则 $dfn_a<dfn_b$。

因为 $u$ 可达 $x$，$x$ 可达 $v$，所以有$dfn_u<dfn_x<dfn_v$。
:::

### 性质2
> 当点 $x$ 被删除时，答案为 $\max\limits_{(u,v)\in Edge,dfn_u<dfn_x<dfn_v}dist(1,u,l)+dist(v,n,(t-l)\mod k)$。

:::info[证明]
一条路径不经过 $x$，则这条路径由 $dfn$ 组成的序列一定不含有 $dfn_x$。因为任何路径的 $dfn$ 都单调递增，所以一定存在边 $(u,v)$ 满足 $dfn_u<dfn_x<dfn_v$。
:::

有了上面的性质以后这道题就很简单了。  
我们用两次拓扑计算出 $dist(1,i)$ 和 $dist(i,n)$，枚举 $Edge$ 的元素 $(u,v)$，把答案覆盖到所有 $x(dfn_u<dfn_x<dfn_v)$ 上。这里是一个区间改，单点查，用线段树维护即可。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define debug(x,y) cout<<"Debug  "<<x<<'='<<y<<'\n';
#define int long long
#define PII pair<int,int>
#define fi first
#define se second
#define OvO
#define mid ((l+r)/2)
int T,n,m,k,t,dl,dr,tot,in[100005],in2[100005],use[100005],dfn[100005];
PII a[100005],dp[100005][105],f[100005][105],seg[400005],tag[400005],md;
vector<int>ls[100005],lu[100005];vector<PII>lins;
const int mod=1e9+7;
PII mg(PII x,PII y){return x.fi==y.fi?PII(x.fi,(x.se+y.se)%mod):(x.fi>y.fi?x:y);}
void topu(){
	for(int i=1;i<=n;i++)for(int j=0;j<k;j++)dp[i][j]={-1e18,0},use[i]=0;
	dp[1][a[1].se%k]={a[1].fi,1};queue<int>q;tot=0;
	for(int i=1;i<=n;i++)if(!in[i])q.push(i),dfn[i]=++tot;
	while(q.size()){
		int u=q.front();q.pop();
		for(int&v:ls[u]){
			use[v]++;
			for(int i=0;i<k;i++)if(dp[u][i].fi>-1e17)
				dp[v][(i+a[v].se)%k]=mg(dp[v][(i+a[v].se)%k],{dp[u][i].fi+a[v].fi,dp[u][i].se});
			if(use[v]==in[v])q.push(v),dfn[v]=++tot;
		}
	}
}void topu2(){
	for(int i=1;i<=n;i++)for(int j=0;j<k;j++)f[i][j]={-1e18,0},use[i]=0;
	f[n][a[n].se%k]={a[n].fi,1};queue<int>q;
	for(int i=1;i<=n;i++)if(!in2[i])q.push(i);
	while(q.size()){
		int u=q.front();q.pop();
		for(int&v:lu[u]){
			use[v]++;
			for(int i=0;i<k;i++)if(f[u][i].fi>-1e17)
				f[v][(i+a[v].se)%k]=mg(f[v][(i+a[v].se)%k],{f[u][i].fi+a[v].fi,f[u][i].se});
			if(in2[v]==use[v])q.push(v);
		}
	}
}void pushdown(int rt){
	seg[rt*2]=mg(seg[rt*2],tag[rt]);tag[rt*2]=mg(tag[rt*2],tag[rt]);
	seg[rt*2+1]=mg(seg[rt*2+1],tag[rt]);tag[rt*2+1]=mg(tag[rt*2+1],tag[rt]);
	tag[rt]={-1e18,0};
}void build(int l,int r,int rt){
	seg[rt]={-1e18,0};tag[rt]={-1e18,0};if(l==r)return OvO;
	build(l,mid,rt*2);build(mid+1,r,rt*2+1);
}void update(int l,int r,int rt){
	if(dl<=l&&r<=dr)seg[rt]=mg(seg[rt],md),tag[rt]=mg(tag[rt],md);
	else{
		pushdown(rt);if(dl<=mid)update(l,mid,rt*2);
		if(dr>mid)update(mid+1,r,rt*2+1);
		seg[rt]=mg(seg[rt*2],seg[rt*2+1]);
	}
}PII query(int l,int r,int rt){
	if(l==r)return seg[rt];
	pushdown(rt);if(dl<=mid)return query(l,mid,rt*2);
	else return query(mid+1,r,rt*2+1);
}signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>T;while(T--){
		cin>>n>>m;for(int i=1;i<=n;i++)cin>>a[i].se>>a[i].fi,ls[i].clear(),lu[i].clear();
		lins.clear();for(int i=1;i<=n;i++)dfn[i]=0,in[i]=0,in2[i]=0;
		while(m--){
			int u,v;cin>>u>>v;
			ls[u].push_back(v);
			lu[v].push_back(u);
			lins.push_back({u,v});
			in[v]++;in2[u]++;
		}cin>>k>>t;topu();topu2();build(1,n,1);
		for(auto&it:lins){
			int u=it.first,v=it.second;
			dl=dfn[u]+1,dr=dfn[v]-1,md={-1e18,0};
			if(dl>dr)continue;
			for(int j=0;j<k;j++)md=mg(md,{dp[u][j].fi+f[v][(t+k-j)%k].fi,dp[u][j].se*f[v][(t+k-j)%k].se%mod});
			update(1,n,1);
		}
		md=dp[n][t];
		if(dfn[1]>1){dl=1;dr=dfn[1]-1;update(1,n,1);}
		if(dfn[n]<n){dl=dfn[n]+1;dr=n;update(1,n,1);}
		for(int i=1;i<=n;i++){
			dl=dfn[i];PII ans=query(1,n,1);
			if(ans.fi>0)cout<<ans.fi<<' '<<ans.se<<'\n';
			else cout<<-1<<'\n';
		}
	}return 0;
}
```
