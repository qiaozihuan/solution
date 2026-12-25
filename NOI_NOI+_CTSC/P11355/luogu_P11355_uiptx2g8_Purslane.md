# Solution

第一遍读题（其实是开题解之前）我一直以为疲劳值是所有操作的疲劳值之和……然后发现这个东西完全不可做，红温开题解，发现看错题了，变得更加红温。

一些分析：
1. B 的移动可以被当做 A 的移动，正确性显然。因此我们要进行 $2k$ 次移动。
2. 假设位置是 $c_{1,2,\cdots,2k}$，那么 $\Delta = 2 \sum (-1)^i c_i$，价值是 $\max |f_i-f_{2k-i+1}|$。因此可以变为每次能加 $c_i-c_j$，只能用一个区间内的传送带。
3. 考虑裴蜀定理，可以算出是否有解。一个显然的充要条件是区间差分 $\gcd$ 为 $\Delta=B-A$ 的因子。

因此先把差分求出来（根据 $f$ 排序）。考虑二分答案（显然只有 $O(n)$ 种可能，也是 $f$ 的差分）

找出区间所有 $f_{i+1}-f_i \le v$（$v$ 是二分）的位置，计算 $\gcd(c_{i+1}-c_i)$。随便整体二分即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e4+10;
int n,q,f[MAXN],c[MAXN],tot,lsh[MAXN],ans[MAXN];
namespace DS {
	int g[MAXN<<2];
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	void modify(int k,int l,int r,int pos,int v) {
		if(l==r) return g[k]=v,void();
		if(pos<=mid) modify(lson,l,mid,pos,v);
		else modify(rson,mid+1,r,pos,v);
		return g[k]=__gcd(g[lson],g[rson]),void();
	}
	int query(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return g[k];
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return __gcd(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));
	}
};
struct QR {int delta,l,r,id;};
struct UPD {int pos,df,c;};
void solve(int l,int r,vector<UPD> upd,vector<QR> qr) {
	if(l==r) {
		for(auto pr:qr) ans[pr.id]=lsh[l];
		for(auto pr:upd) DS::modify(1,1,n,pr.pos,pr.c);
		return ;
	}
	vector<UPD> ul,ur;
	vector<QR> ql,qrr;
	
	for(auto pr:upd) if(pr.df<=lsh[mid]) DS::modify(1,1,n,pr.pos,pr.c),ul.push_back(pr);
	else ur.push_back(pr);
	
	for(auto pr:qr) if(DS::query(1,1,n,pr.l,pr.r)&&pr.delta%DS::query(1,1,n,pr.l,pr.r)==0) ql.push_back(pr);
	else qrr.push_back(pr);	
	for(auto pr:ul) DS::modify(1,1,n,pr.pos,0);
	solve(l,mid,ul,ql);
	solve(mid+1,r,ur,qrr);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	vector<pair<int,int>> pr;
	ffor(i,1,n) cin>>c[i];	
	ffor(i,1,n) cin>>f[i],pr.push_back({f[i],c[i]});
	sort(pr.begin(),pr.end());
	ffor(i,0,n-1) f[i+1]=pr[i].first,c[i+1]=pr[i].second;
	vector<QR> qr;
	vector<UPD> upd;
	ffor(i,1,n-1) upd.push_back({i,f[i+1]-f[i],abs(c[i+1]-c[i])}),lsh[++tot]=f[i+1]-f[i];
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,n-1) DS::modify(1,1,n,i,abs(c[i]-c[i+1]));
	ffor(i,1,q) {
		int A,B,L,R;
		cin>>A>>B>>L>>R;
		if((A-B)%2) {ans[i]=-1;continue ;}
		int dt=(A-B)/2;
		L=lower_bound(f+1,f+n+1,L)-f,R=upper_bound(f+1,f+n+1,R)-f-1;
		if(L>=R||!DS::query(1,1,n,L,R-1)||(dt)%DS::query(1,1,n,L,R-1)) {ans[i]=-1;continue ;}
		qr.push_back({abs(dt),L,R-1,i});
	}
	memset(DS::g,0,sizeof(DS::g));
	solve(1,tot,upd,qr);
	ffor(i,1,q) cout<<ans[i]<<' ';
	return 0;
}
```
