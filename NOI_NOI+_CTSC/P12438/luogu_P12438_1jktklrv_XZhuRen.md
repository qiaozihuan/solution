$h_i=\min\{premx_i,sufmx_i\}-a_i$，求 $\sum_{i=1}^{i=n}{h_i}$。

楼房重建维护 $premx,sufmx$，从区间最大值处断开，则维护 $\sum{len\times premx}$ 即可，正反两棵线段树。

```cpp

#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
template<typename T>
void in(T &n){
    n=0;char c=getchar();bool flag=0;
    for(;c<'0'||c>'9';c=getchar()) if (c=='-') flag=1;
    for(;c>='0'&&c<='9';c=getchar()) (n*=10)+=(c^48);
    if (flag) n=-n;
}
int wlsk[45];int wltp;
template<typename T>
void out(T n,char c=0){
    if (n==0){putchar('0');if (c)putchar(c);return ;}
    if (n<0) putchar('-'),n=-n;
    while(n) wlsk[++wltp]=(n%10),n/=10;
    while(wltp) putchar(wlsk[wltp--]^48);
    if (c) putchar(c);
}
const int N=5e5+5;
const int M=1.5e6+5;
const int inf=1e9+7;
#define pri pair<int,int>
#define mkp make_pair
#define fir first
#define sec second
ll1 a[N];
int n,q;
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
namespace sgt1{
	int L[M],R[M];
	pri mx[M];
	ll1 sm[M],tag[M];
	void pushup(int o){mx[o]=max(mx[ls],mx[rs]);sm[o]=sm[ls]+sm[rs];}
	void Add(int o,ll1 x){
		sm[o]+=(R[o]-L[o]+1)*x;
		mx[o].fir+=x;tag[o]+=x;
	}
	void pushdown(int o){
		if(tag[o])Add(ls,tag[o]),Add(rs,tag[o]);
		tag[o]=0;
	}
	void build(int o,int l,int r){
		L[o]=l,R[o]=r,tag[o]=sm[o]=0;
		if(l==r){
			mx[o]=mkp(a[l],l);sm[o]=a[l];
			return;
		}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(o);
	}
	void add(int o,int lt,int rt,int x){
		int l=L[o],r=R[o];
		if(l>=lt&&r<=rt){Add(o,x);return;}
		pushdown(o);
		if(lt<=mid)add(ls,lt,rt,x);
		if(rt>mid)add(rs,lt,rt,x);
		pushup(o);
	}
	pri qmx(int o,int lt,int rt){
		int l=L[o],r=R[o];
		if(l>=lt&&r<=rt)return mx[o];
		pushdown(o);
		pri res=mkp(-inf,-inf);
		if(lt<=mid)res=max(res,qmx(ls,lt,rt));
		if(rt> mid)res=max(res,qmx(rs,lt,rt));
		return res;
	}
	ll1 qsm(int o,int lt,int rt){
		int l=L[o],r=R[o];
		if(l>=lt&&r<=rt)return sm[o];
		pushdown(o);
		ll1 res=0;
		if(lt<=mid)res=res+qsm(ls,lt,rt);
		if(rt> mid)res=res+qsm(rs,lt,rt);
		return res;
	}
}
struct Node{
	pri st,mx;
	ll1 cnts;
	friend Node operator +(const Node &lf,const Node &rf){
		if(lf.st.sec==0)return rf;
		if(rf.st.sec==0)return lf;
		return (Node){lf.st,rf.mx,lf.cnts+rf.cnts+1ll*(rf.st.sec-lf.mx.sec)*lf.mx.fir};
	}
	void operator +=(const ll1 x){
		if(!st.sec)return;
		st.first+=x,mx.first+=x;
		cnts+=(mx.sec-st.sec)*x;
	}
};
struct SGT{
	Node tr[M],trr[M];
	ll1 tag[M];
	void Add(int o,int x){
		tr[o]+=x,trr[o]+=x;
		tag[o]+=x;
	}
	void pushdown(int o){
		if(tag[o])
			Add(ls,tag[o]),Add(rs,tag[o]);
		tag[o]=0;
	}
	Node getfir(int lmx,int o){//!!!!!!!!
		if(tr[o].mx.fir<lmx)return (Node){mkp(-inf,0),mkp(-inf,0),0};
		if(tr[o].st.fir>=lmx)return tr[o];
		pushdown(o);
		if(tr[ls].mx.fir>=lmx)return getfir(lmx,ls)+trr[o];
		return getfir(lmx,rs);
	}
	void pushup(int o){
		pushdown(o);
		trr[o]=getfir(tr[ls].mx.fir,rs);
		tr[o]=tr[ls]+trr[o];
	}
	void build(int o,int l,int r){
		tag[o]=0;
		if(l==r){
			tr[o]=(Node){mkp(a[l],l),mkp(a[l],l),0};
			trr[o]=(Node){mkp(-inf,0),mkp(-inf,0),0};
			return;
		}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(o);
	}
	void add(int o,int l,int r,int lt,int rt,ll1 x){
		if(l>=lt&&r<=rt){Add(o,x);return;}
		pushdown(o);
		if(lt<=mid)add(ls,l,mid,lt,rt,x);
		if(rt>mid)add(rs,mid+1,r,lt,rt,x);
		pushup(o);
	}
	Node res;
	void qry(int o,int l,int r,int lt,int rt){
		if(l>=lt&&r<=rt){
			if(res.st.sec==0)res=tr[o];
			else res=res+getfir(res.mx.fir,o);
			return;
		}
		pushdown(o);
		if(lt<=mid)qry(ls,l,mid,lt,rt);
		if(rt>mid)qry(rs,mid+1,r,lt,rt);
	}
	ll1 Qry(int l,int r){
		res=(Node){mkp(-inf,0),mkp(-inf,0),0};
		qry(1,1,n,l,r);
		return res.cnts;
	}
}sgtp,sgts;
#undef ls
#undef rs
#undef mid
void Ads(int l,int r,int x){
	sgt1::add(1,l,r,x);
	sgtp.add(1,1,n,l,r,x);
	sgts.add(1,1,n,n-r+1,n-l+1,x);
}
ll1 Query(int l,int r){
	pri mx=sgt1::qmx(1,l,r);
	ll1 sm=sgt1::qsm(1,l,r);
	int mid=mx.sec;
	ll1 res=sgtp.Qry(l,mid)+sgts.Qry(n-r+1,n-mid+1)+mx.fir-sm;
	return res;
}
int TT=0;
void work(){
	sgt1::build(1,1,n);
	sgtp.build(1,1,n);
	reverse(a+1,a+1+n);
	sgts.build(1,1,n);
	ll1 Ans=0;
	ll1 opt,l,r,x;
	Ans=Query(1,n);
	printf("%lld\n",Ans);
	while(q--){
		in(l),in(r);
		Ads(l,r,1);
		Ans=Query(1,n);
		printf("%lld\n",Ans);
	}
}
int main(){
	in(n),in(q);
	for(int i=1;i<=n;i++)in(a[i]);
	work();
	return 0;
}
```
