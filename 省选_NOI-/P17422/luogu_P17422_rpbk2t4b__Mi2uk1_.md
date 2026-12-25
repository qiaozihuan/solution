考虑询问怎么做。不妨设 $y\geq x$，我们找到 $x$ 后第一个满足 $a_R>a_x$ 的 $R$，则 $x\sim R$ 内的点一定满足要求。对于 $y>R$，不难看出 $y$ 合法的充要条件是 $a_y$ 是 $a_x\sim a_y$ 的一个前缀最大值。

线段树二分查找 $R$，计算 $a_x\sim n$ 的前缀最大值数量即 [楼房重建](https://www.luogu.com.cn/problem/P4198)，可以使用单侧递归线段树完成。而本题实现与此题略有不同，在于前缀最大值可以相等。

对于 $y<x$ 可以同理操作。视 $n,m$ 同阶，总复杂度 $O(n\log^2n)$。

注意询问边界的讨论。

:::info[Code]
```c++
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define i28 __int128 
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fir first
#define INF (1e15) 
#define sec second
#define pb push_back
#define eb emplace_back

const int N=1e5+9,M=100+9;
const int MOD=1e9+7;
const double eps=1e-9;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret; 
}

int n,m,a[N];
struct node{
	ll mx,add,asi; 
	int cpre,csuf;
} tre[N<<2];
void asi(int u,int l,int r,ll d){
	tre[u].mx=tre[u].asi=d; tre[u].add=0; 
	tre[u].cpre=tre[u].csuf=r-l+1;
}
void adi(int u,int l,int r,ll d){
	tre[u].mx+=d; tre[u].add+=d; 
}
void push_down(int u,int l,int r){
	int mid=l+r>>1;
	if(tre[u].asi!=0){
		ll d=tre[u].asi;
		asi(u<<1,l,mid,d);
		asi(u<<1|1,mid+1,r,d);
		tre[u].asi=0; 
	}
	if(tre[u].add!=0){
		ll d=tre[u].add;
		adi(u<<1,l,mid,d);
		adi(u<<1|1,mid+1,r,d);
		tre[u].add=0;
	}
}
int calc_pre(int u,int l,int r,ll limit){
	if(tre[u].mx<limit) return 0; 
	if(l==r) return 1;
	int mid=l+r>>1; push_down(u,l,r); 
	if(tre[u<<1].mx<limit) return calc_pre(u<<1|1,mid+1,r,limit);
	else return calc_pre(u<<1,l,mid,limit)+tre[u].cpre-tre[u<<1].cpre; 
} 
int calc_suf(int u,int l,int r,ll limit){
	if(tre[u].mx<limit) return 0;
	if(l==r) return 1;
	int mid=l+r>>1; push_down(u,l,r); 
	if(tre[u<<1|1].mx<limit) return calc_suf(u<<1,l,mid,limit);
	else return calc_suf(u<<1|1,mid+1,r,limit)+tre[u].csuf-tre[u<<1|1].csuf; 
} 
void push_up(int u,int l,int r){
	int mid=l+r>>1;
	tre[u].mx=max(tre[u<<1].mx,tre[u<<1|1].mx);
	tre[u].cpre=tre[u<<1].cpre+calc_pre(u<<1|1,mid+1,r,tre[u<<1].mx);
	tre[u].csuf=tre[u<<1|1].csuf+calc_suf(u<<1,l,mid,tre[u<<1|1].mx);
}
void build(int u,int l,int r){
	tre[u].add=tre[u].asi=0; 
	if(l==r){
		tre[u].mx=a[l];
		tre[u].cpre=tre[u].csuf=1;
		return ;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	push_up(u,l,r); 
} 
void modify(int u,int l,int r,int L,int R,ll d){
	if(L<=l && r<=R){
		adi(u,l,r,d);
		return ; 
	} 
	int mid=l+r>>1; push_down(u,l,r);
	if(L<=mid) modify(u<<1,l,mid,L,R,d);
	if(R>mid) modify(u<<1|1,mid+1,r,L,R,d);
	push_up(u,l,r);
}
void assign(int u,int l,int r,int L,int R,ll d){
	if(L<=l && r<=R){
		asi(u,l,r,d);
		return ;
	}
	int mid=l+r>>1; push_down(u,l,r);
	if(L<=mid) assign(u<<1,l,mid,L,R,d);
	if(R>mid) assign(u<<1|1,mid+1,r,L,R,d);
	push_up(u,l,r);
}
ll query(int u,int l,int r,int L,int R){
	if(L<=l && r<=R) return tre[u].mx;
	int mid=l+r>>1; ll ret=0; push_down(u,l,r);
	if(L<=mid) chkmax(ret,query(u<<1,l,mid,L,R));
	if(R>mid) chkmax(ret,query(u<<1|1,mid+1,r,L,R));
	return ret; 
} 
int findl(int u,int l,int r,int L,int R,ll d){
	if(R<l || r<L || tre[u].mx<=d) return -1; 
	if(l==r) return l; push_down(u,l,r);
	int mid=l+r>>1; 
	if(R>mid){
		int res=findl(u<<1|1,mid+1,r,L,R,d);
		if(res!=-1) return res; 
	}
	if(L<=mid) return findl(u<<1,l,mid,L,R,d);
	return -1;
}
int findr(int u,int l,int r,int L,int R,ll d){
	if(R<l || r<L || tre[u].mx<=d) return -1;
	if(l==r) return l; push_down(u,l,r);
	int mid=l+r>>1;
	if(L<=mid){
		int res=findr(u<<1,l,mid,L,R,d);
		if(res!=-1) return res; 
	}
	if(R>mid) return findr(u<<1|1,mid+1,r,L,R,d);
	return -1;
}
pair<int,ll> query_pre(int u,int l,int r,int L,int R,ll d){
	if(L<=l && r<=R) return {calc_pre(u,l,r,d),max(d,tre[u].mx)}; 
	int mid=l+r>>1; push_down(u,l,r);
	if(R<=mid) return query_pre(u<<1,l,mid,L,R,d);
	if(L>mid) return query_pre(u<<1|1,mid+1,r,L,R,d);
	auto resL=query_pre(u<<1,l,mid,L,R,d);
	auto resR=query_pre(u<<1|1,mid+1,r,L,R,resL.sec);
	return {resL.fir+resR.fir,resR.sec}; 
} 
pair<int,ll> query_suf(int u,int l,int r,int L,int R,ll d){
	if(L<=l && r<=R) return {calc_suf(u,l,r,d),max(d,tre[u].mx)}; 
	int mid=l+r>>1; push_down(u,l,r);
	if(R<=mid) return query_suf(u<<1,l,mid,L,R,d);
	if(L>mid) return query_suf(u<<1|1,mid+1,r,L,R,d);
	auto resR=query_suf(u<<1|1,mid+1,r,L,R,d);
	auto resL=query_suf(u<<1,l,mid,L,R,resR.sec);
	return {resL.fir+resR.fir,resL.sec}; 
} 
void Mian(int TestCase){
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>a[i];
	build(1,1,n);
	while(m--){
		int op,l,r; cin>>op>>l>>r;
		if(op==1){
			ll d; cin>>d; 
			modify(1,1,n,l,r,d);
		}
		if(op==2){
			ll d; cin>>d;
			assign(1,1,n,l,r,d);
		}
		if(op==3){
			int pos,ans=0,ql,qr; cin>>pos;
			ll val=query(1,1,n,pos,pos);
			int L=0,R=n+1;
			if(pos<n){
				int res=findr(1,1,n,pos+1,n,val);
				if(res!=-1) R=res;
			}
			if(pos>1){
				int res=findl(1,1,n,1,pos-1,val);
				if(res!=-1) L=res;
			}
			
			ql=max(l,pos),qr=r;
			if(ql<=qr){
				if(R>=qr) ans+=(qr-ql+1);
				else{
					if(R>=ql){
						ans+=(R-ql+1);
						ans+=query_pre(1,1,n,R,qr,-INF).fir-1;
					}else{
						ll vv=query(1,1,n,R,ql-1);
						ans+=query_pre(1,1,n,ql,qr,vv).fir;
					}
				}
			}
			ql=l,qr=min(pos,r);
			if(ql<=qr){
				if(L<=ql) ans+=(qr-ql+1);
				else{
					if(L<=qr){
						ans+=(qr-L+1);
						ans+=query_suf(1,1,n,ql,L,-INF).fir-1;
					}else{
						ll vv=query(1,1,n,qr+1,L);
						ans+=query_suf(1,1,n,ql,qr,vv).fir;
					}
				}
			}
			if(l<=pos && pos<=r) --ans; 
			cout<<ans<<'\n';
		}
	}
}
void Mianclr(){
	
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);     
	
	//freopen("grid.in","r",stdin);
	//freopen("grid.out","w",stdout);
	
    int c=0,T=1; cin>>T;
    while(T--){
		Mian(c);
		Mianclr();
	}
}
```
:::
