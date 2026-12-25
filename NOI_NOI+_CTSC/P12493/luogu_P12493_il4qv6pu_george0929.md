考虑 $l1=r1,l2=r2$ 怎么做，假如只有 $l1,r1$，可以做缺一分治，但是现在有两个数。

我们不能涉及任何和 $q$ 有关的背包合并，否则复杂度 $O(qm^2)$ 不可接受。其次，循环卷积不能撤销。

但是查询两个背包合并后某个点的值可以做到 $O(m)$。

考虑猫树分治，询问离线挂在 $[L,M],[M+1,R]$ 上，维护序列前后缀背包 $pre,suf$。

将 $[L,M]$ 以 $pre_{L-1}$ 为初值做缺一分治，$[M+1,R]$ 同理，可以做到 $O(nm\log^2 n+qm)$。

推广，还是猫树分治，问题是我们要查两个区间，不一定存在 $[L,M],[M+1,R]$ 使得区间被分在两侧。如果两个区间不被分在两侧，分治结构完全失效。

考虑差分，本题询问本质上是矩形求和，将其差分为 2-side 矩形，变为形如 $[1,l],[r,n]$ 的询问。

设 $l\in [L,M],r\in [M+1,R]$，维护 $pre_{V,0/1}$ 表示前缀是否有数已经不选的背包，$suf$ 同理。

对于 $l$，处理没选物品不在 $[L,M]$ 的情况，$pre_{V,1}$ 卷上 $[L,M]$ 即可，$r$ 同理，这部分是简单的。

没选物品在 $[L,M]$ 的情况，还是以 $pre_{L-1,0}$ 为初值缺一分治，若到达叶子节点 $x$，对于 $l\geq x$ 的询问都有贡献，在次位置记录背包，然后做前缀和即可，前缀和方法就是背包对位相加。

$[M+1,R]$ 同理。

最后还是两个背包合并，查询 $0$ 处点值，时间复杂度 $O(nm\log^2 n+qm)$，空间 $O(nm+q)$。

由于评测机差异，我的代码在洛谷无法通过，但是在 [QOJ](https://qoj.ac/submission/1832001) 可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=1e9+7;
ll n,m,q,a[10005],b[10005];
ll pre[10005][205][2],suf[10005][205][2];
ll ans[1000005];
struct qry{
	ll l,r,id,fl;
};
struct node{
	ll l,r;
}t[100005];
void build(ll p,ll l,ll r){
	t[p].l=l,t[p].r=r;
	if(l==r) return;
	ll mid=(l+r)/2;
	build(p*2,l,mid);
	build(p*2+1,mid+1,r);
}
vector<qry> Q[100005];
void apply(ll l,ll r,ll id,ll fl,ll p=1){
	ll mid=(t[p].l+t[p].r)/2;
	if((l<=mid)!=(r<=mid)){
		Q[p].push_back({l,r,id,fl});
		return;
	}
	if(l<=mid) apply(l,r,id,fl,p*2);
	else apply(l,r,id,fl,p*2+1);
}
ll dp[205],tmp[205],tdp[40005][205];
ll res[10005][205];
void upd(ll &x,ll y){
	x+=y;
	if(x>=mod) x-=mod;
}
void add_dp(ll i){
	for(ll j=0;j<m;j++) tmp[j]=0;
	for(ll j=0;j<m;j++){
		upd(tmp[j],dp[j]);
		upd(tmp[(j+a[i])%m],dp[j]);
		upd(tmp[(j+b[i])%m],dp[j]);
	}
	for(ll j=0;j<m;j++) dp[j]=tmp[j],tmp[j]=0;
}
void _solve(ll p,ll l,ll r){
	if(l==r){
		for(ll j=0;j<m;j++) upd(res[l][j],dp[j]);
		return;
	}
	ll mid=(l+r)/2;
	for(ll j=0;j<m;j++) tdp[p][j]=dp[j];
	for(ll i=l;i<=mid;i++) add_dp(i);
	_solve(p*2,mid+1,r);
	for(ll j=0;j<m;j++) dp[j]=tdp[p][j];
	for(ll i=mid+1;i<=r;i++) add_dp(i);
	_solve(p*2+1,l,mid);
}
void solve(ll p){
	if(t[p].l==t[p].r) return;
	solve(p*2),solve(p*2+1);
	if(!Q[p].size()) return;
	
	ll L=t[p].l,R=t[p].r,M=(t[p].l+t[p].r)/2;
	for(ll i=L;i<=R;i++){
		for(ll j=0;j<m;j++) res[i][j]=0;
	}
	
	for(ll j=0;j<m;j++) dp[j]=pre[L-1][j][0];
	_solve(p*2,L,M);
	for(ll j=0;j<m;j++) dp[j]=pre[L-1][j][1];
	for(ll i=L;i<=M;i++) add_dp(i);
	for(ll j=0;j<m;j++) upd(res[L][j],dp[j]);
	
	for(ll j=0;j<m;j++) dp[j]=suf[R+1][j][0];
	_solve(p*2+1,M+1,R);
	for(ll j=0;j<m;j++) dp[j]=suf[R+1][j][1];
	for(ll i=R;i>=M+1;i--) add_dp(i);
	for(ll j=0;j<m;j++) upd(res[R][j],dp[j]);
	
	for(ll i=L+1;i<=M;i++){
		for(ll j=0;j<m;j++){
			upd(res[i][j],res[i-1][j]);
		}
	}
	for(ll i=R-1;i>=M+1;i--){
		for(ll j=0;j<m;j++){
			upd(res[i][j],res[i+1][j]);
		}
	}
	
	for(auto qr:Q[p]){
		ll l=qr.l,r=qr.r,id=qr.id,fl=qr.fl;
		ll sum=0;
		for(ll j=0;j<m;j++){
			upd(sum,res[l][j]*res[r][(m-j)%m]%mod);
		}
		upd(ans[id],sum*(mod+fl)%mod);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>q;
	for(ll i=1;i<=n;i++){
		cin>>a[i]>>b[i];
	}
	build(1,1,n);
	for(ll i=1;i<=q;i++){
		ll l1,r1,l2,r2;
		cin>>l1>>r1>>l2>>r2;
		apply(r1,l2,i,1);
		if(l1!=1) apply(l1-1,l2,i,-1);
		if(r2!=n) apply(r1,r2+1,i,-1);
		if(l1!=1&&r2!=n) apply(l1-1,r2+1,i,1);
	}
	pre[0][0][0]=1;
	for(ll i=1;i<=n;i++){
		for(ll j=0;j<m;j++){
			for(ll t=0;t<=1;t++){
				upd(pre[i][j][t],pre[i-1][j][t]);
				upd(pre[i][(j+a[i])%m][t],pre[i-1][j][t]);
				upd(pre[i][(j+b[i])%m][t],pre[i-1][j][t]);
			}
			upd(pre[i][j][1],pre[i-1][j][0]);
		}
	}
	suf[n+1][0][0]=1;
	for(ll i=n;i>=1;i--){
		for(ll j=0;j<m;j++){
			for(ll t=0;t<=1;t++){
				upd(suf[i][j][t],suf[i+1][j][t]);
				upd(suf[i][(j+a[i])%m][t],suf[i+1][j][t]);
				upd(suf[i][(j+b[i])%m][t],suf[i+1][j][t]);
			}
			upd(suf[i][j][1],suf[i+1][j][0]);
		}
	}
	solve(1);
	
	for(ll i=1;i<=q;i++) cout<<ans[i]<<"\n";
}
```
