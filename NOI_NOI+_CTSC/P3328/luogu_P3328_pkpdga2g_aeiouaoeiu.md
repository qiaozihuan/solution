先处理 $F$ 的递推，用矩阵加速即可。

$$
\begin{bmatrix}
F_n&F_{n-1}&1
\end{bmatrix}
\begin{bmatrix}
1&1&0\\
a&0&0\\
b&0&1
\end{bmatrix}=
\begin{bmatrix}
F_{n+1}&F_n&1
\end{bmatrix}
$$

设乘上的这个矩阵是 $M$，初始矩阵 $B=\begin{bmatrix}F_2&F_1&1\end{bmatrix}$，则 $F_n=(B\times M^{n-2})_{0,0}$。手动消元可以得到 $F_{n}\to F_{n-1}$ 时乘上的矩阵，设为 $S$。

然后处理 $F_{A_{i-1}+1}\times F_{A_{i+1}-1}$，一个原则是不能将矩阵拆开来，否则难以维护，思考如何在矩阵基础上得到这个东西。经过尝试，将上文矩阵转置过来是一种可行的方法。设 $R=(B\times M^{A_{i-1}-1})^T\times(B\times M^{A_{i+1}-3})=((M^T)^{A_{i-1}-1}\times B^T)\times(B\times M^{A_{i+1}-3})$，则 $R_{0,0}=F_{A_{i-1}+1}\times F_{A_{i+1}-1}$。只需让 $R\leftarrow M^T\times R\times M$，即可表示 $A_{i-1}\leftarrow A_{i-1}+1,A_{i+1}\leftarrow A_{i+1}+1$。减 $1$ 同理，把 $M$ 改为 $S$ 即可。

根据矩阵乘法、加法的分配律，可以使用线段树维护整个过程。总时间复杂度 $\mathcal{O}(n(d^3+\log n)+qd^3\log n)$，其中 $d=3$。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mp make_pair
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=300007,ee=1e18,p=1e9+7;
ll n,q,A,iA,B;
void ups(ll &a,ll b){a=(a+b>=p)?(a+b-p):(a+b);}
ll madd(ll a,ll b){return (a+b>=p)?(a+b-p):(a+b);}
ll qpow(ll a,ll b){ll E=1; for(;b;b>>=1,a=a*a%p)if(b&1) E=E*a%p; return E;}
struct Mat{
	ll a[3][3],n,m;
	Mat(ll _n,ll _m){
		n=_n,m=_m;
		for(ll i=0;i<n;i++)for(ll j=0;j<m;j++) a[i][j]=0;
	}
	Mat(void){
		n=m=3;
		for(ll i=0;i<n;i++)for(ll j=0;j<m;j++) a[i][j]=0;
	}
	Mat(bool flg){
		n=m=3;
		for(ll i=0;i<n;i++)for(ll j=0;j<m;j++) a[i][j]=0;
		for(ll i=0;i<n;i++) a[i][i]=1;
	}
	Mat operator*(Mat o){
		assert(m==o.n);
		Mat res(n,o.m);
		for(ll i=0;i<n;i++)for(ll j=0;j<o.m;j++){
			for(ll k=0;k<m;k++){
				ups(res.a[i][j],a[i][k]*o.a[k][j]%p);
			}
		}
		return res;
	}
	Mat operator+(Mat o){
		assert(n==o.n&&m==o.m);
		Mat res(n,o.m);
		for(ll i=0;i<n;i++)for(ll j=0;j<m;j++){
			res.a[i][j]=madd(a[i][j],o.a[i][j]);
		}
		return res;
	}
	void rotate(void){
		for(ll i=0;i<3;i++){
			for(ll j=i+1;j<3;j++) swap(a[i][j],a[j][i]);
		}
		swap(n,m);
	}
}add,sub,bas,addT,subT,basT;
Mat M[10007],MT[10007],S[10007],ST[10007],a[maxn],aT[maxn];
Mat mapow(Mat a,ll b){
	Mat E=a;
	for(b--;b;b>>=1,a=a*a)if(b&1) E=E*a;
	return E;
}
struct BIT{
	ll val[maxn];
	void add(ll x,ll k){for(;x<=n;x+=x&(-x)) val[x]+=k;}
	void upd(ll l,ll r,ll k){
		if(l>r) return;
		add(l,k),add(r+1,-k);
	}
	ll qry(ll x){ll E=0; for(;x;x-=x&(-x)) E+=val[x]; return E;}
}tr1;
struct Tree{
	Mat R[maxn<<2];
	ll tadd[maxn<<2],tsub[maxn<<2];
	void pushup(ll rt){R[rt]=R[rt<<1]+R[rt<<1|1];}
	void pushdown(ll rt){
		if(tadd[rt]>=tsub[rt]) tadd[rt]-=tsub[rt],tsub[rt]=0;
		else tsub[rt]-=tadd[rt],tadd[rt]=0;
		if(tadd[rt]){
			tadd[rt<<1]+=tadd[rt],tadd[rt<<1|1]+=tadd[rt];
			R[rt<<1]=MT[tadd[rt]]*R[rt<<1]*M[tadd[rt]];
			R[rt<<1|1]=MT[tadd[rt]]*R[rt<<1|1]*M[tadd[rt]];
			tadd[rt]=0;
		}
		if(tsub[rt]){
			tsub[rt<<1]+=tsub[rt],tsub[rt<<1|1]+=tsub[rt];
			R[rt<<1]=ST[tsub[rt]]*R[rt<<1]*S[tsub[rt]];
			R[rt<<1|1]=ST[tsub[rt]]*R[rt<<1|1]*S[tsub[rt]];
			tsub[rt]=0;
		}
	}
	void build(ll l,ll r,ll rt){
		tadd[rt]=tsub[rt]=0;
		if(l==r){
			R[rt]=a[l-1]*add,R[rt].rotate();
			R[rt]=R[rt]*a[l+1]*sub;
			return;
		}
		ll mid=(l+r)>>1;
		build(l,mid,rt<<1),build(mid+1,r,rt<<1|1);
		pushup(rt);
	}
	void insert(ll l,ll r,ll x,Mat &z,ll rt){
		if(l==r) return R[rt]=z,void();
		pushdown(rt); ll mid=(l+r)>>1;
		if(x<=mid) insert(l,mid,x,z,rt<<1);
		else insert(mid+1,r,x,z,rt<<1|1);
		pushup(rt);
	}
	void upd1(ll l,ll r,ll x,ll y,ll rt){
		if(x<=l&&r<=y) return R[rt]=MT[1]*R[rt]*M[1],tadd[rt]++,void();
		pushdown(rt); ll mid=(l+r)>>1;
		if(x<=mid) upd1(l,mid,x,y,rt<<1);
		if(mid<y) upd1(mid+1,r,x,y,rt<<1|1);
		pushup(rt);
	}
	void upd2(ll l,ll r,ll x,ll y,ll rt){
		if(x<=l&&r<=y) return R[rt]=ST[1]*R[rt]*S[1],tsub[rt]++,void();
		pushdown(rt); ll mid=(l+r)>>1;
		if(x<=mid) upd2(l,mid,x,y,rt<<1);
		if(mid<y) upd2(mid+1,r,x,y,rt<<1|1);
		pushup(rt);
	}
	Mat qry(ll l,ll r,ll x,ll y,ll rt){
		if(r<x||l>y||x>y) return Mat();
		if(x<=l&&r<=y) return R[rt];
		pushdown(rt); ll mid=(l+r)>>1;
		return qry(l,mid,x,y,rt<<1)+qry(mid+1,r,x,y,rt<<1|1);
	}
}tree;
void updP(ll i){
	if(i<=1||i>=n) return;
	ll x=tr1.qry(i-1),y=tr1.qry(i+1);
	Mat tx,ty;
	if(x>=-1) tx=MT[x+1]*aT[i-1];
	else tx=ST[-x-1]*aT[i-1];
	if(y>=1) ty=a[i+1]*M[y-1];
	else ty=a[i+1]*S[-y+1];
	tx=tx*ty;
	tree.insert(2,n-1,i,tx,1);
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    cin>>n>>q>>A>>B,iA=qpow(A,p-2);
    add.a[0][0]=add.a[0][1]=add.a[2][2]=1;
    add.a[1][0]=A,add.a[2][0]=B;
    sub.a[1][0]=sub.a[2][2]=1;
    if(A==0) sub.a[1][1]=1,sub.a[2][1]=p-B;
    else sub.a[0][1]=iA,sub.a[1][1]=p-iA,sub.a[2][1]=(p-iA)*B%p;
    addT=add,subT=sub,addT.rotate(),subT.rotate();
    bas.n=1,bas.a[0][0]=2,bas.a[0][1]=bas.a[0][2]=1; //[f2,f1,1]
    for(ll i=1,x;i<=n;i++){
    	cin>>x;
    	aT[i]=a[i]=bas*mapow(add,x-2);
    	aT[i].rotate();
    }
    M[0]=MT[0]=S[0]=ST[0]=Mat(1);
    for(ll i=1;i<=q;i++){
    	M[i]=M[i-1]*add,MT[i]=addT*MT[i-1];
    	S[i]=S[i-1]*sub,ST[i]=subT*ST[i-1];
    }
    tree.build(2,n-1,1);
    string op;
    for(ll i=1,x,y;i<=q;i++){
    	cin>>op>>x>>y;
    	if(op[0]=='p'){
    		tr1.upd(x,y,1);
    		updP(x),updP(x-1),updP(y),updP(y+1);
    		tree.upd1(2,n-1,x+1,y-1,1);
    	}else if(op[0]=='m'){
    		tr1.upd(x,y,-1);
    		updP(x),updP(x-1),updP(y),updP(y+1);
    		tree.upd2(2,n-1,x+1,y-1,1);
    	}else cout<<tree.qry(2,n-1,x+1,y-1,1).a[0][0]<<"\n";
    }
    return 0;
}
```
:::
