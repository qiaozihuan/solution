考虑删去一个点后的路径计数：

![](https://cdn.luogu.com.cn/upload/image_hosting/3xpsd3ua.webp)

中间的点不能经过，但可以经过跨过该点的边 $(u,v)$。设从 $1$ 到 $u$ 且价值和为 $x$ 的路径条数为 $pre_{u,x}$，从 $v$ 到 $n$ 且价值和为 $x$ 的路径条数为 $suf_{v,x}$。这两个数组都可以通过拓扑排序预处理得到。于是，这条边对不能经过这个点的限制的贡献为 $\sum_x pre_{u,x}\times suf_{v,t-x}$。

若对每个点都找出这样的边再计算，显然难以实现。但换个角度，考虑每条边对点的贡献：它跨过的所有中间点都会获得上述方案数的贡献。于是问题转化为如何快速执行这种加贡献操作。观察图上的拓扑序，$(u,v)$ 跨过的中间节点的拓扑序一定位于 $u$ 和 $v$ 的拓扑序之间。以拓扑序为下标，这就变成了区间加、单点查询，用数据结构维护即可。

:::success[线段树]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10,mod=1e9+7;
int w[N],c[N],ind[N],oud[N],idx[N],ti=0,n,m,k,t;
pair<int,int> dp1[N][110],dp2[N][110];
vector<int> e[N],g[N];
pair<int,int> merge(pair<int,int> p,pair<int,int> q){
	if(p.first==q.first) return {p.first,(p.second+q.second)%mod};
	else return ((p.first>q.first)?p:q);
}
struct Sgt{
	pair<int,int> res[N<<2],flg[N<<2];
	void psu(int k){res[k]=merge(res[k<<1],res[k<<1|1]);}
	void mkt(int k,pair<int,int> nw){res[k]=merge(res[k],nw),flg[k]=merge(flg[k],nw);}
	void psd(int k){mkt(k<<1,flg[k]),mkt(k<<1|1,flg[k]),flg[k]={-1e18,0};}
	void build(int k,int l,int r){res[k]=flg[k]={-1e18,0};if(l==r){return;}int mid=(l+r)>>1;build(k<<1,l,mid),build(k<<1|1,mid+1,r);}
	void upd(int l,int r,int x,int y,int k,pair<int,int> s){
		if(x<=l&&r<=y){mkt(k,s);return;}
		int mid=(l+r)>>1;psd(k);
		if(x<=mid) upd(l,mid,x,y,k<<1,s);
		if(y>mid) upd(mid+1,r,x,y,k<<1|1,s);psu(k);
	}
	pair<int,int> qry(int l,int r,int pos,int k){
		if(l==r) return res[k];
		int mid=(l+r)>>1;psd(k);
		if(pos<=mid) return qry(l,mid,pos,k<<1);
		else return qry(mid+1,r,pos,k<<1|1);
	}
}sgt;
void tp1(){
	queue<int> q;dp1[1][w[1]%k]={c[1],1};
	for(int i=1;i<=n;i++) if(ind[i]==0) idx[i]=++ti,q.push(i);
	while(!q.empty()){
		int u=q.front();q.pop();
		for(auto v:e[u]){
			if(--ind[v]==0) idx[v]=++ti,q.push(v);
			for(int l=0;l<k;l++){
				int nl=(l+w[v])%k;
				dp1[v][nl]=merge(dp1[v][nl],{dp1[u][l].first+c[v],dp1[u][l].second});
			}
		}
	}
}
void tp2(){
	queue<int> q;dp2[n][w[n]%k]={c[n],1};
	for(int i=1;i<=n;i++) if(oud[i]==0) q.push(i);
	while(!q.empty()){
		int u=q.front();q.pop();
		for(auto v:g[u]){
			if(--oud[v]==0) q.push(v);
			for(int l=0;l<k;l++){
				int nl=(l+w[v])%k;
				dp2[v][nl]=merge(dp2[v][nl],{dp2[u][l].first+c[v],dp2[u][l].second});
			}
		}
	}
}
void solve(){
	cin>>n>>m;ti=0;
	for(int i=1;i<=n;i++){
		cin>>w[i]>>c[i];
		ind[i]=oud[i]=0,e[i].clear(),g[i].clear(),idx[i]=0;
		for(int j=0;j<=100;j++) dp1[i][j]=dp2[i][j]={-1e18,0};
	}sgt.build(1,1,n);
	for(int i=1;i<=m;i++){
		int u,v;cin>>u>>v;
		e[u].push_back(v),g[v].push_back(u),ind[v]++,oud[u]++;
	}cin>>k>>t;tp1(),tp2();
	for(int u=1;u<=n;u++){
		for(auto v:e[u]){
			if(idx[u]+1>idx[v]-1) continue;
			pair<int,int> nw={-1e18,0};
			for(int l=0;l<k;l++){
				int l1=(t-l+k)%k;
				pair<int,int> now={dp1[u][l].first+dp2[v][l1].first,(dp1[u][l].second*dp2[v][l1].second)%mod};
				nw=merge(nw,now);
			}sgt.upd(1,n,idx[u]+1,idx[v]-1,1,nw);
		}
	}if(idx[1]>1) sgt.upd(1,n,1,idx[1]-1,1,dp1[n][t]);
	if(idx[n]<n) sgt.upd(1,n,idx[n]+1,n,1,dp1[n][t]);
	for(int i=1;i<=n;i++){
		auto ans=sgt.qry(1,n,idx[i],1);
		if(ans.first<0) cout<<-1<<'\n';
		else cout<<ans.first<<" "<<ans.second<<'\n';
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int _;cin>>_;while(_--) solve();
	return 0;
}
```
:::
