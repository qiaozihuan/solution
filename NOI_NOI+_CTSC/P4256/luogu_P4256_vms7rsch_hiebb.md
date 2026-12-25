由于值域不超过 $100$，因此考虑对每个数进行质因数分解，则 $\text{lcm}$ 可以用区间指数 $\max$ 算出，$\gcd$ 和公因数个数可以用区间指数 $\min$。带修，因此可以用线段树维护。

但每个质数都开一棵线段树时空复杂度都会炸，因此我们可以用一个经典 trick：根号分治，即小于 $10$ 的质数就开线段树，大于 $10$ 的质数至多只有 $1$ 个，因此就可以用二进制压位了。

把 $10$ 以内质数的个数看作常数，则时间复杂度为 $O(m\log n)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5,K=4,inf=1e9;
int n,m,a[N];
int p[]={2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97};
struct Segment{
	int tag[N<<2],maxx[N<<2],minn[N<<2];
	void maketag(int k,int x){maxx[k]=minn[k]=tag[k]=x;}
	void pushdown(int k,int ls,int rs){if(~tag[k])maketag(ls,tag[k]),maketag(rs,tag[k]),tag[k]=-1;}
	void pushup(int k,int ls,int rs){maxx[k]=max(maxx[ls],maxx[rs]),minn[k]=min(minn[ls],minn[rs]);}
	void update(int k,int L,int R,int l,int r,int x){
		if(L>r||R<l) return ;
		if(l<=L&&R<=r){maketag(k,x);return ;}
		int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
		pushdown(k,ls,rs);
		update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
		pushup(k,ls,rs);
	}
	int querymax(int k,int L,int R,int l,int r){
		if(L>r||R<l) return -inf;
		if(l<=L&&R<=r) return maxx[k];
		int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
		pushdown(k,ls,rs);
		return max(querymax(ls,L,mid,l,r),querymax(rs,mid+1,R,l,r));
	}
	int querymin(int k,int L,int R,int l,int r){
		if(L>r||R<l) return inf;
		if(l<=L&&R<=r) return minn[k];
		int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
		pushdown(k,ls,rs);
		return min(querymin(ls,L,mid,l,r),querymin(rs,mid+1,R,l,r));
	}
}tr[4];
int tag[N<<2],And[N<<2],Or[N<<2];
void maketag(int k,int x){tag[k]=And[k]=Or[k]=x;}
void pushdown(int k,int ls,int rs){if(~tag[k])maketag(ls,tag[k]),maketag(rs,tag[k]),tag[k]=-1;}
void pushup(int k,int ls,int rs){And[k]=And[ls]&And[rs],Or[k]=Or[ls]|Or[rs];}
void update(int k,int L,int R,int l,int r,int x){
	if(L>r||R<l) return ;
	if(l<=L&&R<=r){maketag(k,x);return ;}
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	pushdown(k,ls,rs);
	update(ls,L,mid,l,r,x),update(rs,mid+1,R,l,r,x);
	pushup(k,ls,rs);
}
int queryand(int k,int L,int R,int l,int r){
	if(L>r||R<l) return (1<<26)-1;
	if(l<=L&&R<=r) return And[k];
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	pushdown(k,ls,rs);
	return queryand(ls,L,mid,l,r)&queryand(rs,mid+1,R,l,r);
}
int queryor(int k,int L,int R,int l,int r){
	if(L>r||R<l) return 0;
	if(l<=L&&R<=r) return Or[k];
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	pushdown(k,ls,rs);
	return queryor(ls,L,mid,l,r)|queryor(rs,mid+1,R,l,r);
}
void build(int k,int L,int R){
	tag[k]=-1;for(int i=0;i<4;i++)tr[i].tag[k]=-1;
	if(L==R){
		int x=a[L];
		for(int i=0;i<4;i++){
			int s=0;
			for(;x%p[i]==0;x/=p[i],s++);
			tr[i].maketag(k,s);
		}
		if(x!=1) maketag(k,1<<(lower_bound(p,p+25,x)-p));
		return ;
	}
	int mid=(L+R)>>1,ls=k<<1,rs=ls|1;
	build(ls,L,mid),build(rs,mid+1,R);
	pushup(k,ls,rs);for(int i=0;i<4;i++)tr[i].pushup(k,ls,rs);
}
void update(int l,int r,int x){
	for(int i=0;i<4;i++){
		int s=0;
		for(;x%p[i]==0;x/=p[i],s++);
		tr[i].update(1,1,n,l,r,s);
	}
	update(1,1,n,l,r,x==1?0:1<<(lower_bound(p,p+25,x)-p));
}
int querygcd(int l,int r,int mod){
	int s=1;
	for(int i=0;i<4;i++){
		int cnt=tr[i].querymin(1,1,n,l,r);
		while(cnt--) s=1ll*s*p[i]%mod;
	}
	int cnt=queryand(1,1,n,l,r);
	for(int i=0;i<25;i++) if((cnt>>i)&1) s=1ll*s*p[i]%mod;
	return s%mod;
}
int querylcm(int l,int r,int mod){
	int s=1;
	for(int i=0;i<4;i++){
		int cnt=tr[i].querymax(1,1,n,l,r);
		while(cnt--) s=1ll*s*p[i]%mod;
	}
	int cnt=queryor(1,1,n,l,r);
	for(int i=0;i<25;i++) if((cnt>>i)&1) s=1ll*s*p[i]%mod;
	return s%mod;
}
int querysum(int l,int r,int mod){
	int s=1;
	for(int i=0;i<4;i++) s=1ll*s*(tr[i].querymin(1,1,n,l,r)+1)%mod;
	if(queryand(1,1,n,l,r)) s=1ll*s*2%mod;
	return s%mod;
}
signed main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    build(1,1,n);
    while(m--){
    	char op;int l,r,x;
    	cin>>op>>l>>r>>x;
    	if(op=='L') cout<<querylcm(l,r,x)<<'\n';
    	else if(op=='G') cout<<querygcd(l,r,x)<<'\n';
    	else if(op=='C') update(l,r,x);
    	else cout<<querysum(l,r,x)<<'\n';
	}
	return 0;
}

```
:::
