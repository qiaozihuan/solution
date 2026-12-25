唐题。


#### 思路分析

每个篮球高度关于时间 $t$ 的表达式均可以写成形如 $-\frac{g}{2}t^2+bt+c$ 的形式，具体地，根据题目中所给的公式，有：


$$-\frac{g}{2}(t-l)^2+v(t-l)+a=-\frac{g}{2}t^2+(gl+v)t+(-\frac{g}{2}l^2-vl+a)$$


由于对于所有篮球和同一 $t$，二次项不变，因此只需维护后面那个一次函数，于是变为李超树的模板了。



#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=1e6+10;
const int M=31;
const db inf=1e8;
const int mod=1e9+7;
const db eps=1e-12;
const db A=-4.9;
const db G=9.8;
struct seg{
	db b,c;
};
bool cmp(seg a,seg b,db x){
//	cout<<a.b<<' '<<a.c<<' '<<b.b<<' '<<b.c<<' '<<x<<' '<<(a.b*x+eps+a.c>b.b*x+b.c)<<'\n';
	return a.b*x+eps+a.c>b.b*x+b.c;
}
struct node{
	int l,r;
	seg T; 
}tr[N<<2];
db x[N]; 
int m,n;
string op[N];
db a[N],v[N],l[N],r[N];
void build(int l,int r,int p){
	tr[p].l=l,tr[p].r=r;
	tr[p].T={-inf,-inf};
	if (l==r) return;
	int mid=(l+r)>>1;
	build(l,mid,ls(p));
	build(mid+1,r,rs(p)); 
} 
void update(int l,int r,int p,seg g){
//	cout<<g.b<<' '<<g.c<<'\n'; 
	if (l<=tr[p].l && tr[p].r<=r){
		int mid=(tr[p].l+tr[p].r)>>1;
		if (abs(tr[p].T.b+inf)<=eps){
			tr[p].T=g;
			return;
		}
		if (cmp(g,tr[p].T,x[tr[p].l]) && cmp(g,tr[p].T,x[tr[p].r])){
			swap(g,tr[p].T);
//			cout<<l<<' '<<r<<' '<<tr[p].l<<' '<<tr[p].r<<' '<<tr[p].T.b<<' '<<tr[p].T.c<<"GFSDF\n";
			return;
		}
		if (!cmp(g,tr[p].T,x[tr[p].l]) && !cmp(g,tr[p].T,x[tr[p].r])){
			return;
		}
		if (cmp(g,tr[p].T,x[mid])){
			swap(g,tr[p].T);
		}
		if (tr[p].l==tr[p].r) return;
		if (cmp(g,tr[p].T,x[tr[p].l])){
			update(l,r,ls(p),g);
		}
		if (cmp(g,tr[p].T,x[tr[p].r])){
			update(l,r,rs(p),g); 
		}
	}
	else{
		int mid=(tr[p].l+tr[p].r)>>1;
		if (l<=mid) update(l,r,ls(p),g);
		if (mid+1<=r) update(l,r,rs(p),g);
	}
}
db query(int p,int pos){
//	cout<<"L R: "<<tr[p].l<<' '<<tr[p].r<<' '<<pos<<"  ";
	if (tr[p].l==tr[p].r){
		if (abs(tr[p].T.b+inf)<=eps) return -inf*inf;
		return tr[p].T.b*x[pos]+tr[p].T.c;
	}
	db ans=tr[p].T.b*x[pos]+tr[p].T.c;
//	cout<<ans<<'\n';
	if (abs(tr[p].T.b+inf)<=eps) ans=-inf*inf;
	int mid=(tr[p].l+tr[p].r)>>1;
	if (pos<=mid) return max(ans,query(ls(p),pos));
	else return max(ans,query(rs(p),pos));
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>m;
	F(i,1,m){
		cin>>op[i];
		if (op[i][0]=='a'){
			cin>>a[i]>>v[i]>>l[i]>>r[i];
			n++;
			x[n]=l[i];
			n++;
			x[n]=r[i];
		}
		else{
			cin>>a[i];
			n++;
			x[n]=a[i];
		}
	} 
	sort(x+1,x+1+n);
	build(1,n,1);
	F(i,1,m){
		if (op[i][0]=='a'){
			int ll=lower_bound(x+1,x+1+n,l[i]-eps)-x;
			int rr=upper_bound(x+1,x+1+n,r[i]+eps)-x-1;
//			cout<<ll<<' '<<rr<<' ';
			seg g={(G*l[i]+v[i]),(A*l[i]*l[i]-v[i]*l[i]+a[i])};
			update(ll,rr,1,g);
		}
		else{
//			int x=1;
			int xx=lower_bound(x+1,x+1+n,a[i]-eps)-x;
//			cout<<xx<<' ';
			db ans=query(1,xx);
			if (abs(ans+inf*inf)<=eps){
				cout<<"Undefined\n";
			}
			else{
				cout<<fixed<<setprecision(7)<<ans+A*a[i]*a[i]<<'\n';
			}
		}
	}
	return 0;
}
```
