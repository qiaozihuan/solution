不难发现是平均分。同时注意到 $a_i\ge a_{i+1}$，否则可以交换。

每次新加入限制时选前面最靠前的最小值加，同时后面最靠后的最大值可以减。

使用线段树优化这一过程，时间复杂度 $O(D\log V)$。

比较考验线段树二分基本功。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const ll mod=1e9+7;
const int N=1e6+5;
const int NN=1e6;
ll fpw(ll a,ll b,ll p){
	a=a%p;
	ll r=1;
	while(b){
		if(b&1)r=r*a%p;
		a=a*a%p;
		b>>=1;
	}
	return r%p;
}
struct DS1{
	struct node{
		ll sz,sum,z,pz;
		ll lsz,rsz;
	}tr[N*4];
	void pu(int u){
		tr[u].sz=tr[u<<1].sz+tr[u<<1|1].sz;
		tr[u].sum=(tr[u<<1].sum+tr[u<<1|1].sum)%mod;
		tr[u].lsz=tr[u<<1].lsz;
		tr[u].rsz=tr[u<<1|1].rsz;
	}
	void pd_(int u,int L,ll z,ll pz){
		if(z==-1)return ;
		tr[u].sz=z*L;
		tr[u].sum=pz*L%mod;
		tr[u].z=z;
		tr[u].pz=pz;
		tr[u].lsz=tr[u].rsz=z;
	}
	void pd(int u,int l,int r){
		int mid=l+((r-l)>>1);
		pd_(u<<1,mid-l+1,tr[u].z,tr[u].pz);
		pd_(u<<1|1,r-mid,tr[u].z,tr[u].pz);
		tr[u].z=-1;
	}
	void bld(int u,int l,int r){
		tr[u].z=-1;
		if(l==r)return ;
		int mid=l+((r-l)>>1);
		bld(u<<1,l,mid);
		bld(u<<1|1,mid+1,r);
		pu(u);
	}
	void upd_(int u,int l,int r,int ql,int qr,ll z,ll pz){
		if(ql<=l&&r<=qr){
			pd_(u,r-l+1,z,(z==0)?(0):(fpw(3,z-1,mod)));
			return ;
		}
		pd(u,l,r);
		int mid=l+((r-l)>>1);
		if(ql<=mid)upd_(u<<1,l,mid,ql,qr,z,pz);
		if(mid+1<=qr)upd_(u<<1|1,mid+1,r,ql,qr,z,pz);
		pu(u);
	}
	void upd(int u,int l,int r,int ql,int qr,ll z){
		upd_(u,l,r,ql,qr,z,(z==0)?(0):(fpw(3,z-1,mod)));
	}
	ll Qsz(int u,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return tr[u].sz;
		pd(u,l,r);
		int mid=l+((r-l)>>1);
		ll res=0;
		if(ql<=mid)res+=Qsz(u<<1,l,mid,ql,qr);
		if(mid+1<=qr)res+=Qsz(u<<1|1,mid+1,r,ql,qr);
		return res;
	}
	int findL(int u,int l,int r,int x,ll p,ll &rsum){
		if(r<=x){
			ll rr=rsum+tr[u].sz;
			int res=NN+1;
			if(tr[u].rsz*(x-r+1)-(rsum+tr[u].rsz)<=p){
				if(tr[u].lsz*(x-l+1)-(rsum+tr[u].sz)<=p)res=l;
				else{
					pd(u,l,r);
					int mid=l+((r-l)>>1);
					res=min(res,findL(u<<1|1,mid+1,r,x,p,rsum));
					res=min(res,findL(u<<1,l,mid,x,p,rsum));
				}
			}
			rsum=rr;
			return res;
		}
		if(x<l)return NN+1;
		pd(u,l,r);
		int mid=l+((r-l)>>1);
		int res=findL(u<<1|1,mid+1,r,x,p,rsum);
		return min(res,findL(u<<1,l,mid,x,p,rsum));
	}
	int findR(int u,int l,int r,int x,ll p,ll &lsum){
		if(x+1<=l){
			ll lt=lsum+tr[u].sz;
			int res=0;
			if(lsum+tr[u].lsz-tr[u].lsz*(l-x)<=p){
				if(lsum+tr[u].sz-tr[u].rsz*(r-x)<=p)res=r;
				else{
					pd(u,l,r);
					int mid=l+((r-l)>>1);
					res=max(res,findR(u<<1,l,mid,x,p,lsum));
					res=max(res,findR(u<<1|1,mid+1,r,x,p,lsum));
				}
			}
			lsum=lt;
			return res;
		}
		if(r<x+1)return 0;
		pd(u,l,r);
		int mid=l+((r-l)>>1);
		int res=findR(u<<1,l,mid,x,p,lsum);
		return max(res,findR(u<<1|1,mid+1,r,x,p,lsum));
	}
}tr;
int n;
void slv(int _csid,int _csi){
	tr.bld(1,1,NN);
	scanf("%d",&n);
	rep(_,1,n){
		int x;
		ll y;
		scanf("%d %lld",&x,&y);
		y=max(y-tr.Qsz(1,1,NN,1,x),0ll);
		if(x!=NN){
			ll p=min(y,tr.Qsz(1,1,NN,x+1,NN)),lsum=0;
			int res=tr.findR(1,1,NN,x,p,lsum);
			p-=tr.Qsz(1,1,NN,x+1,res)-tr.Qsz(1,1,NN,res,res)*(res-x);
			tr.upd(1,1,NN,x+1,res,tr.Qsz(1,1,NN,res,res));
			if(p){
				tr.upd(1,1,NN,x+1,res,tr.Qsz(1,1,NN,res,res)-p/(res-x));
				if(p%(res-x))tr.upd(1,1,NN,res-p%(res-x)+1,res,tr.Qsz(1,1,NN,res,res)-1);
			}
		}
		{
			ll p=y,rsum=0;
			int res=tr.findL(1,1,NN,x,p,rsum);
			p-=tr.Qsz(1,1,NN,res,res)*(x-res+1)-tr.Qsz(1,1,NN,res,x);
			tr.upd(1,1,NN,res,x,tr.Qsz(1,1,NN,res,res));
			if(p){
				tr.upd(1,1,NN,res,x,tr.Qsz(1,1,NN,res,res)+p/(x-res+1));
				if(p%(x-res+1))tr.upd(1,1,NN,res,res+p%(x-res+1)-1,tr.Qsz(1,1,NN,res,res)+1);
			}
		}
		printf("%lld\n",tr.tr[1].sum);
	}
}
void main(){
	int T=1,csid=0;
//	scanf("%d",&csid);
//	scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
