# Solution

这种题真不难的。

你先考虑暴力咋算。考虑容斥，记 $S(u,l,r)$ 表示 $u$ 的子树中，有多少个点的编号在 $(l,r)$ 之间。答案就是：

$$
\frac{1}{2} (S(u,l,r)^2 - \sum_{v \in \text{son}_u} S(v,l,r)^2-1)
$$

当 $\text{sze}_u \le \sqrt n$ 的时候，暴力算就好了。

若 $\text{sze}_v \ge \sqrt n$，也可以暴力做。这时候相当于对 $(\text{dfn},id)$ 平面进行二维数点。使用值域分块可以把复杂度平衡到 $O(n \sqrt n)$。

若 $\text{sze}_v < \sqrt n$，本质不同的 $(l,r)$ 应当只有 $O(sze_v^2)$ 个。而这样的 $v$ 互相不构成祖孙关系，故 $\sum_v sze_v\le n$，因此 $\sum_v sze_v^2 \le n \sqrt n$。使用值域分块可以把复杂度平衡到 $O(n \sqrt n)$。

总体复杂度 $O(n \sqrt n)$，哎哎。

第一种情况询问数可以高达 $O(q \sqrt n)$，存不下来。注意到矩形的横坐标只和它挂在哪个点上有关，所以扫描线的时候可以以点为主体。且不同的查询横坐标不交，也就是说你每个时刻每个询问维护的信息大小都为 $O(1)$，可以做到空间复杂度 $O(n)$。

随便交一发直接过了啊哈哈。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,B=450;
int n,m,tot,rt,sze[MAXN],dfn[MAXN],rev[MAXN];
vector<int> G[MAXN],T[MAXN];
ll ans[MAXN];
void dfs(int u,int f) {
	sze[u]=1,dfn[u]=++tot,rev[tot]=u;
	for(auto v:G[u]) if(v!=f) dfs(v,u),T[u].push_back(v),sze[u]+=sze[v];
	return ;
}
inline int f(const int u,const int l,const int r) { //u 的子树在计算 [l,r] 中有多少个节点 
	int cnt=0;
	ffor(i,dfn[u],dfn[u]+sze[u]-1) if(l<=rev[i]&&rev[i]<=r) cnt++;
	return cnt;
}
int get_ans(int u,int l,int r) {
	ll ans=0,val=f(u,l,r);
	ans=val*val-(l<=u&&u<=r);
	for(auto v:T[u]) val=f(v,l,r),ans=ans-val*val;
	return ans;
}
struct QR {int l,r,id;};
vector<QR> qq[MAXN],q1[MAXN];
int k,bel[MAXN],L[MAXN],R[MAXN];
void init(void) {
	k=n/B;
	ffor(i,1,k) L[i]=R[i-1]+1,R[i]=i*k;
	if(R[k]<n) ++k,L[k]=R[k-1]+1,R[k]=n;
	ffor(i,1,k) ffor(j,L[i],R[i]) bel[j]=i;
	return ;	
}
namespace DS1 {
	int sum1[MAXN],sum2[MAXN];
	//O(1) 修改 O(sqrt n) 查询前缀和
	void update(int pos,int v) {return sum1[pos]+=v,sum2[bel[pos]]+=v,void();}
	int query(int pos) {
		int ans=0;
		ffor(i,1,bel[pos]-1) ans+=sum2[i];
		ffor(i,L[bel[pos]],pos) ans+=sum1[i];
		return ans;	
	}
}
namespace DS2 {
	int ad1[MAXN],ad2[MAXN];
	//O(sqrt n) 修改 O(1) 查询前缀和
	void update(int pos,int v) {
		ffor(i,pos,R[bel[pos]]) ad1[i]+=v;
		ffor(i,bel[pos]+1,k) ad2[i]+=v;
		return ;
	}
	int query(int pos) {return ad1[pos]+ad2[bel[pos]];}
}
namespace DS3 {
	//树状数组
	int tr[MAXN];
	void update(int pos,int v) {while(pos<=n) tr[pos]+=v,pos+=pos&-pos;return ;}
	int query(int pos) {
		int ans=0;
		while(pos) ans+=tr[pos],pos-=pos&-pos;
		return ans;
	}
};
int val1[MAXN]; //val 1 是整体的二维数点
int tmp[MAXN]; //tmp 是做第二遍二维数点（用 DS2） 
vector<pair<int,int>> qu[MAXN],qr[MAXN]; 
int lsh[MAXN],cov[MAXN];
void solve(int u,int f) {
	for(auto v:T[u]) solve(v,u);
	tot=0;
	vector<int> light;
	for(auto v:T[u]) if(sze[v]>B) qr[dfn[v]-1].push_back({u,-1}),qr[dfn[v]+sze[v]-1].push_back({u,1});	
	else light.push_back(v);
	for(auto v:light) ffor(i,dfn[v],dfn[v]+sze[v]-1) lsh[++tot]=rev[i],cov[i]=v;	
	sort(lsh+1,lsh+tot+1);//,tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,tot) qu[i].clear();
	for(auto pr:qq[u]) {
		int l=pr.l,r=pr.r,id=pr.id;
		int lid=lower_bound(lsh+1,lsh+tot+1,l)-lsh;
		qu[lid].push_back({r,id});
	}
	roff(i,tot,1) {
		int nd=lsh[i],v=cov[dfn[nd]];
		ffor(j,dfn[v],dfn[v]+sze[v]-1) if(rev[j]>nd) DS1::update(rev[j],2);
		else if(rev[j]==nd) DS1::update(rev[j],1);
		for(auto pr:qu[i]) ans[pr.second]-=DS1::query(pr.first);	
	}
	roff(i,tot,1) {
		int nd=lsh[i],v=cov[dfn[nd]];
		ffor(j,dfn[v],dfn[v]+sze[v]-1) if(rev[j]>nd) DS1::update(rev[j],-2);
		else if(rev[j]==nd) DS1::update(rev[j],-1);
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>rt;
	ffor(i,1,n-1) {
		int u,v;
		cin>>u>>v,G[u].push_back(v),G[v].push_back(u);	
	}
	dfs(rt,0);
	ffor(i,1,m) {
		int u,l,r;
		cin>>l>>r>>u;
		if(sze[u]<=B) ans[i]=get_ans(u,l,r);	
		else qq[u].push_back({l,r,i}),q1[dfn[u]-1].push_back({l,r,-i}),q1[dfn[u]+sze[u]-1].push_back({l,r,i}),ans[i]-=(l<=u&&u<=r);
	}
	init();
	solve(rt,0);
	ffor(i,1,n) {
		DS3::update(rev[i],1);
		for(auto pr:q1[i]) {
			int l=pr.l,r=pr.r,id=pr.id;
			if(id>0) val1[id]+=DS3::query(r)-DS3::query(l-1);
			else val1[-id]-=DS3::query(r)-DS3::query(l-1);	
		}
	}
	ffor(i,1,m) ans[i]+=1ll*val1[i]*val1[i];
	ffor(i,1,n) {
		DS2::update(rev[i],1);
		for(auto pr:qr[i]) {
			int u=pr.first,op=pr.second;
			if(op<0) {
				for(auto tzr:qq[u]) {
					int l=tzr.l,r=tzr.r,id=tzr.id;
					tmp[id]=DS2::query(r)-DS2::query(l-1);
				}
			}
			else {
				for(auto tzr:qq[u]) {
					int l=tzr.l,r=tzr.r,id=tzr.id;
					tmp[id]=DS2::query(r)-DS2::query(l-1)-tmp[id];
					ans[id]-=1ll*tmp[id]*tmp[id];
				}
			}
		}
	}
	ffor(i,1,m) cout<<ans[i]/2<<'\n';
	return 0;
}
```
