原来已经这么多人习惯用矩阵了，这里给我[关于矩阵和线段树的博客](https://www.cnblogs.com/he-qwq/p/19071987)打个广告，给从来没听说过矩阵和线段树的人看看。

来看这个题，把询问差分离线后就变成了区间历史和，这是一个可以用矩阵维护的经典问题，其他题解已经把懒标记形式介绍的很清楚了，注意一下每次操作也要给不在操作区间内的区间打懒标记，用来更新历史和。

说一下用矩阵的好处~~其实好处也没那么多~~，在草稿纸上设计出矩阵后，写代码的运算时只需要无脑写个矩阵运算上去就好了，不用考虑运算顺序什么的（注意没有交换律），这样你就不用担心运算的代码写错（矩阵乘的代码很好检查吧），别人要对着一大坨的懒标记调，你只需要确保你设计的矩阵没问题就好了，而且对于不同形式的懒标记可以封装不同的赋值函数，这样也不用一堆乱七八糟的变量名，只需要一个懒标记数组就可以了。

缺点也很明显，最原始的写法常数太大，其实这个也很好解决，手动模拟运算过程，只记不为常数的位置就好了。

放一个自我感觉实现还行的代码。
```cpp
#include<bits/stdc++.h>
#define pb push_back
#define vt vector<int>
#define ll long long
#define pp pair<int,ll>
#define N 50005
#define ull unsigned long long
#define se second
#define fi first
#define ls x<<1
#define rs x<<1|1
using namespace std;
const int Maxn=(1<<20);
const ll Minn=1e3;
const int M=1e9+7;
const int inf=1e9+10;
const ll INF=1e18;
void add(ll &x,ll y) { 
	if((x+=y)>=M) x-=M; 
	if(x<0) x+=M;
}
void add(ll &x,ll y,ll z) { x=(x+y*z%M)%M; }
void del(ll &x,ll y) { if((x-=y)<0) x+=M; }
ll qm(ll x,ll y=M-2) {
    ll res=1;
    for(;y;x=x*x%M,y/=2) if(y&1) res=res*x%M;
    return res;
}
int gcd(int x,int y) { return (y==0)?x:gcd(y,x%y); }
ll mi(ll x,ll y) { return (x<y)?x:y; }
struct node{ int l,r,k,id; };
vector<node> cz[N];
int n,m,q;
int L[N],R[N];
struct tag{
	ll d[4][4];
	void mem() {
		for(int i=0;i<4;i++) {
			for(int j=0;j<4;j++) d[i][j]=0;
			d[i][i]=1;
		} 
	} void qk() {
		for(int i=0;i<4;i++) 
			for(int j=0;j<4;j++) d[i][j]=0;
	} 
	void fz1(ll c) { //区间加
		mem();
		d[0][1]=c;d[0][2]=c*c%M;d[0][3]=c*c%M;
		d[1][2]=2*c%M;d[1][3]=2*c%M;d[2][3]=1;
	} void fz2() { mem();d[2][3]=1; } //更新版本和
	tag operator*(tag& p) {
		tag s;s.qk();
		for(int k=0;k<4;k++)
			for(int i=0;i<4;i++)
				for(int j=0;j<4;j++) add(s.d[i][j],d[i][k]*p.d[k][j]%M);
		return s;
	}
}D[N<<2];
struct zhi{
	ll b[4];
	void mem() {
		for(int i=0;i<4;i++) b[i]=0;
	} zhi operator*(tag& p) {
		zhi s;s.mem();
		for(int i=0;i<4;i++) 
			for(int j=0;j<4;j++) add(s.b[i],p.d[j][i]*b[j]%M);
		return s;
	} zhi operator+(zhi &p) {
		zhi s;s.mem();
		for(int i=0;i<4;i++) add(s.b[i],p.b[i]),add(s.b[i],b[i]);
		return s;
	}
}B[N<<2];
ll a[N],val[N],ans[N];
void tg(int x,tag c) { B[x]=B[x]*c;D[x]=D[x]*c; } 
void pud(int x) { tg(ls,D[x]);tg(rs,D[x]);D[x].mem(); }
void mg(int x) { B[x]=B[ls]+B[rs]; }
void build(int x,int l,int r) {
	D[x].mem();B[x].mem();
	if(l==r) {
		B[x].b[0]=1;B[x].b[1]=a[l];B[x].b[2]=a[l]*a[l]%M;B[x].b[3]=a[l]*a[l]%M;
		return ;
	} int mid=(l+r)>>1;
	build(ls,l,mid);build(rs,mid+1,r);mg(x);
}
void update(int x,int l,int r,int s,int t,tag c) {
	if(l>r) return ;
	if(s>=l&&t<=r) {
		tg(x,c);
		return ;
	} int mid=(s+t)>>1; pud(x);
	if(l<=mid) update(ls,l,r,s,mid,c);
	if(r>mid) update(rs,l,r,mid+1,t,c);mg(x);
}
ll query(int x,int l,int r,int s,int t) {
	if(s>=l&&t<=r) return B[x].b[3];
	int mid=(s+t)>>1;pud(x);ll res=0;
	if(l<=mid) res=query(ls,l,r,s,mid);
	if(r>mid) add(res,query(rs,l,r,mid+1,t));
	return res;
}
void solve() {
	cin>>n>>m>>q;int l,r,x,y;ll c;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>L[i]>>R[i]>>val[i];
	for(int i=1;i<=q;i++) {
		cin>>l>>r>>x>>y; 
		if(x!=0) cz[x-1].pb({l,r,-1,i});
		cz[y].pb({l,r,1,i});
	} build(1,1,n);
	for(node v:cz[0]) add(ans[v.id],v.k*(query(1,v.l,v.r,1,n)%M));
	for(int i=1;i<=m;i++) {
		l=L[i];r=R[i];c=val[i];
		tag p;p.fz1(c);
		update(1,l,r,1,n,p);p.fz2();
		update(1,1,l-1,1,n,p);update(1,r+1,n,1,n,p);
		for(node v:cz[i]) add(ans[v.id],v.k*(query(1,v.l,v.r,1,n)%M));
	} for(int i=1;i<=q;i++) printf("%lld\n",ans[i]);
} 
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);int t=1;
    while(t--) { solve(); }
    return 0;
}

```
