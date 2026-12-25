感觉会了 $l_1=r_1,l_2=r_2$ 就会正解了啊，为什么只放了 $5$ 分？？？

## Solution

本文中的关于 $x$ 的多项式运算均定义在 ${}\bmod (x^m-1)$ 意义下，关于 $y$ 的多项式运算均定义在 ${}\bmod y^2$ 下。为方便定义 $F(S)=\prod_{i\in S}(1+x^{a_i}+x^{b_i})$。

观察一下本题中的背包运算有哪些性质：首先由于运算定义在 ${}\bmod (x^m-1)$ 意义下，一个多项式不一定存在逆元，也就不能删除；合并是 $O(m^2)$ 的，还不能（至少不容易）插值优化，大概是没救了；但加入、查两个多项式合并的单点系数、对位加均是 $O(m)$ 的。考虑以 $O(m)$ 的操作为切入点设计算法。

不妨先考虑 $l_1=r_1,l_2=r_2$ 的部分。既然无法删除，一个思考方向就是分治。设分治区间 $[l,r)$ 与其分治子区间 $[l,m),[m,r)$ 满足 $r_1\in[l,m),l_2\in[m,r)$。维护两个东西：

- $U_{l,r,i}(x)=F\big([1,r)\setminus\{i\}\big)$（$i\in[l,r)$）；
- $V_{l,r,i}(x)=F\big([l,n]\setminus\{i\}\big)$（$i\in[l,r)$）。

那么我们要算的就是 $[x^0]U_{l,m,r_1}(x)\times V_{m,r,l_2}(x)$。由于只用算单项系数所以是 $O(m)$ 的，且 $U_{l,m,r_1},V_{m,r,l_2}$ 可以分别对 $[l,m),[m,r)$ 做一次缺一分治算出来，所以这部分可以做到 $O(nm\log^2 n+qm)$。

然后考虑拓展到没有限制的情况。注意到信息是可差分的，我们将 $[l_1,r_1]$ 差分为 $[1,r_1]-[1,l_1)$，$[l_2,r_2]$ 差分为 $[l_2,n]-(r_2,n]$，这样就转化为了一个 $l_1=1,r_2=n$ 的问题。考虑增设一元 $y$ 描述当前不选的（这里的不选指题面中在 $S$ 中去除）已经有多少个，再记 $G(S)=\prod_{i\in S}(y+1+x^{a_i}+x^{b_i})$，维护：

- $P_{l,r,i}(x,y)=G\big([1,i]\big)F\big((i,r)\big)$（$i\in[l,r)$）；
- $Q_{l,r,i}(x,y)=F\big([l,i)\big)G\big([i,n]\big)$（$i\in[l,r)$）。

那么最终答案即为 $[x^0]\Big([y^1]P_{l,m,r_1}(x,y)\Big)\times\Big([y^1]Q_{m,r,l_2}(x,y)\Big)$。不难发现刚刚的算法仍然成立，于是本题就做完了，复杂度 $O(nm\log^2 n+qm)$。

## Code

一个比较不精细的实现。

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=1e4+5,QN=1e6+5,mod=1e9+7;
inline ll add(ll x,ll y){return (x+=y)>=mod&&(x-=mod),x;}
inline ll Add(ll &x,ll y){return x=add(x,y);}
inline ll sub(ll x,ll y){return (x-=y)<0&&(x+=mod),x;}
inline ll Sub(ll &x,ll y){return x=sub(x,y);}
inline ll qpow(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1)res=res*a%mod;
	return res;
}
int n,m,q,a[N],b[N];ll ans[QN];
using poly=vector<ll>;
inline int madd(int x,int y){return (x+=y)>=m&&(x-=m),x;}
inline int mAdd(int &x,int y){return x=madd(x,y);}
inline int msub(int x,int y){return (x-=y)<0&&(x+=m),x;}
inline int mSub(int &x,int y){return x=msub(x,y);}
inline poly operator +(const poly &f,const poly &g){
	static poly h;h.resize(m);
	for(int i=0;i<m;i++)h[i]=add(f[i],g[i]);
	return h;
}
inline poly ins(const poly &f,int x){
	static poly h;h=f;
	for(int i=0;i<m;i++)Add(h[madd(i,a[x])],f[i]);
	for(int i=0;i<m;i++)Add(h[madd(i,b[x])],f[i]);
	return h;
}
inline ll qry(const poly &f,const poly &g){
	ll res=0;
	for(int i=0;i<m;i++)Add(res,f[i]*g[msub(0,i)]%mod);
	return res;
}
struct Poly{
	poly p0,p1;
	Poly(){}
	Poly(const poly &_p0,const poly &_p1){p0=_p0,p1=_p1;}
};
inline Poly operator +(const Poly &f,const Poly &g){
	return Poly(f.p0+g.p0,f.p1+g.p1);
}
inline Poly insF(const Poly &f,int x){
	return Poly(ins(f.p0,x),ins(f.p1,x));
}
inline Poly insG(const Poly &f,int x){
	return Poly(ins(f.p0,x),f.p0+ins(f.p1,x));
}
inline ll qry(const Poly &f,const Poly &g){
	return qry(f.p1,g.p1);
}
#define dep(p) __lg(p)
struct node{
	int x,y,id;
	node(){x=y=id=0;}
	node(int _x,int _y,int _id){x=_x,y=_y,id=_id;}
};
vector<node> T[N<<2];int pos[N];
void build(int l,int r,int p=1){
	if(l+1==r){
		pos[l]=p;
		return;
	}
	int mid=(l+r)>>1;
	build(l,mid,p<<1);
	build(mid,r,p<<1|1);
}
inline int lca(int p,int q){
	p=pos[p],q=pos[q];
	while(p!=q){
		if(dep(p)<dep(q))swap(p,q);
		p>>=1;
	}
	return p;
}
Poly func[N];
void solveP(int l,int r,const Poly &_P){
	if(l+1==r){
		func[l]=insG(_P,l);
		return;
	}
	int mid=(l+r)>>1;
	Poly P;
	P=_P;
	for(int i=mid;i<r;i++)P=insF(P,i);
	solveP(l,mid,P);
	P=_P;
	for(int i=l;i<mid;i++)P=insG(P,i);
	solveP(mid,r,P);
}
void solveQ(int l,int r,const Poly &_Q){
	if(l+1==r){
		func[l]=insG(_Q,l);
		return;
	}
	int mid=(l+r)>>1;
	Poly Q;
	Q=_Q;
	for(int i=mid;i<r;i++)Q=insG(Q,i);
	solveQ(l,mid,Q);
	Q=_Q;
	for(int i=l;i<mid;i++)Q=insF(Q,i);
	solveQ(mid,r,Q);
}
void Solve(int l,int r,const Poly &_L,const Poly &_R,int p=1){
	if(l+1==r)return;
	int mid=(l+r)>>1;
	Poly L,R;
	L=_L,R=_R;
	for(int i=mid;i<r;i++)R=insG(R,i);
	Solve(l,mid,L,R,p<<1),solveP(l,mid,L);
	L=_L,R=_R;
	for(int i=l;i<mid;i++)L=insG(L,i);
	Solve(mid,r,L,R,p<<1|1),solveQ(mid,r,R);
	for(const auto &o:T[p]){
		ll res=qry(func[o.x],func[o.y]);
		if(o.id>0)Add(ans[o.id],res);
		else Sub(ans[-o.id],res);
	}
}
#undef dep
bool Med;
int main(){
	cerr<<abs(&Mst-&Med)/1048576.0<<endl;
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++)cin>>a[i]>>b[i];
	build(1,n+1);
	for(int i=1;i<=q;i++){
		int l1,r1,l2,r2;
		cin>>l1>>r1>>l2>>r2,--l1,++r2;
		T[lca(r1,l2)].emplace_back(r1,l2,i);
		if(l1>=1)
			T[lca(l1,l2)].emplace_back(l1,l2,-i);
		if(r2<=n)
			T[lca(r1,r2)].emplace_back(r1,r2,-i);
		if(l1>=1&&r2<=n)
			T[lca(l1,r2)].emplace_back(l1,r2,i);
	}
	static Poly eps(poly(m,0),poly(m,0));eps.p0[0]=1;
	Solve(1,n+1,eps,eps);
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
