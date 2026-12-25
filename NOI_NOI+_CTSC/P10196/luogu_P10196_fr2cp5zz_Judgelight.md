[传送门](https://www.luogu.com.cn/problem/P10196)

---

真勾巴绷不住了会 $m_i$ 递增不会这个题。

我们先考虑 $m_i$ 递增，本质上就是每次在末尾多添一个限制。如果这个限制已经满足了，那么我们就不管它；如果这个限制不满足，我们就去找前面测试用例数量最少的那些天去增加，这么做是最优的因为对于 $a>b,3^{a+1}-3^a>3^{b+1}-3^b$。

然后就有一个很傻逼的 $O(\log^2 n)$ 的做法，因为测试用例数量是无序的。但是真的是无序的吗，其实让测试用例递减一定是优的，因为这样能满足的限制更多，所以我们就得到了一个 $O(\log n)$ 的做法。

然后我们考虑如果 $m_i$ 不递增，那么对于 $[1,m_i]$ 部分我们要做的事情是不变的；对于 $[m_i+1,n]$，我们要做的是减少一部分的测试用例数量，因为前面增加了一些，那我们减少肯定也是先减大的，所以我们做一个和前面类似的操作即可，复杂度也是 $O(\log n)$ 的。

所以我们最后复杂度是 $O(d\log n)$ 的，因为我傻逼所以写的 $O(D\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define eb emplace_back
#define mk make_pair
#define N 1000009
using namespace std;
const int mod=1e9+7,n=1000001,inf=1e18;
int ksm(int a,int b){
	if(b<0)return 0;
	int ans=1;
	while(b){
		if(b&1)ans=1ll*ans*a%mod;
		a=1ll*a*a%mod,b>>=1;
	}
	return ans;
}
int d;
struct Node{int l,r,s[2],cov,mn,mx;}tr[N*4];
inline void pushup(int u){
	tr[u].s[0]=tr[u<<1].s[0]+tr[u<<1|1].s[0];
	tr[u].s[1]=tr[u<<1].s[1]+tr[u<<1|1].s[1],(tr[u].s[1]>=mod)&&(tr[u].s[1]-=mod);
	tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx),tr[u].mn=min(tr[u<<1].mn,tr[u<<1|1].mn);
}
inline void eval(Node &t,int cov){
	t.s[0]=(t.r-t.l+1)*cov,t.s[1]=(t.r-t.l+1)*ksm(3,cov-1)%mod;
	t.mn=t.mx=t.cov=cov;
}
inline void pushdown(int u){if(~tr[u].cov)eval(tr[u<<1],tr[u].cov),eval(tr[u<<1|1],tr[u].cov),tr[u].cov=-1;}
void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r,tr[u].cov=-1;
	if(l==r)return ;
	int mid=(l+r)>>1;build(u<<1,l,mid),build(u<<1|1,mid+1,r);
	pushup(u);
}
void mdf(int u,int l,int r,int x){
	if(l>r)return ;
	if(tr[u].l>=l&&tr[u].r<=r){eval(tr[u],x);return ;}
	pushdown(u);int mid=(tr[u].l+tr[u].r)>>1;
	if(l<=mid)mdf(u<<1,l,r,x);if(r>mid)mdf(u<<1|1,l,r,x);
	pushup(u);
}
int qry(int u,int l,int r){
	if(l>r)return 0;
	if(tr[u].l>=l&&tr[u].r<=r)return tr[u].s[0];
	pushdown(u);int mid=(tr[u].l+tr[u].r)>>1;
	if(r<=mid)return qry(u<<1,l,r);if(l>mid)return qry(u<<1|1,l,r);
	return qry(u<<1,l,r)+qry(u<<1|1,l,r);
}
int qryp(int u,int l,int r,int x){
	pushdown(u);
	if(tr[u].l>=l&&tr[u].r<=r){
		if(tr[u].mx<=x)return tr[u].l;if(tr[u].mn>x)return tr[u].r+1;
		if(tr[u<<1].mn>x)return qryp(u<<1|1,l,r,x);
		else return qryp(u<<1,l,r,x);
	}
	int mid=(tr[u].l+tr[u].r)>>1;
	if(r<=mid)return qryp(u<<1,l,r,x);if(l>mid)return qryp(u<<1|1,l,r,x);
	if(tr[u<<1].mn>x)return qryp(u<<1|1,l,r,x);
	else return qryp(u<<1,l,r,x);
}
int qrys(int u,int l,int r,int x){
	pushdown(u);
	if(tr[u].l>=l&&tr[u].r<=r){
		if(tr[u].mn>=x)return tr[u].r;if(tr[u].mx<x)return tr[u].l-1;
		if(tr[u<<1|1].mx<x)return qrys(u<<1,l,r,x);
		else return qrys(u<<1|1,l,r,x);
	}
	int mid=(tr[u].l+tr[u].r)>>1;
	if(r<=mid)return qrys(u<<1,l,r,x);if(l>mid)return qrys(u<<1|1,l,r,x);
	if(tr[u<<1|1].mx<x)return qrys(u<<1,l,r,x);
	else return qrys(u<<1|1,l,r,x);
}
signed main(){
	scanf("%lld",&d);
	build(1,1,n);
	for(int i=1,x,y;i<=d;i++){
		scanf("%lld%lld",&x,&y);
		int dt=y-qry(1,1,x);
		if(dt<=0){printf("%lld\n",tr[1].s[1]);continue;}
		int l=0,r=1e12;
		while(l<r){
			int mid=(l+r+1)>>1;int pos=qryp(1,1,x,mid);
			if(mid*(x-pos+1)-qry(1,pos,x)<=dt)l=mid;
			else r=mid-1;
		}
		int pos=qryp(1,1,x,l),res=l*(x-pos+1)-qry(1,pos,x);
		mdf(1,pos,pos+(dt-res)-1,l+1),mdf(1,pos+(dt-res),x,l);
		if(y!=tr[1].s[0]){
			if(qry(1,x+1,n)<=dt){mdf(1,x+1,n,0);goto end;}
			l=0,r=1e12;
			while(l<r){
				int mid=(l+r)>>1;int pos=qrys(1,x+1,n,mid);
				if(qry(1,x+1,pos)-mid*(pos-x)<=dt)r=mid;
				else l=mid+1;
			}
			pos=qrys(1,x+1,n,l),res=qry(1,x+1,pos)-l*(pos-x);
			mdf(1,pos-(dt-res)+1,pos,l-1),mdf(1,x+1,pos-(dt-res),l);
		}
		end:;
		printf("%lld\n",tr[1].s[1]);
	}
	return 0;
}
```
