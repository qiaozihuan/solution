~~这道题真的很好欸，但是为什么没什么人来写啊！~~

看到递推式和数据范围就知道需要用矩阵来优化递推的式子。那就先考虑递推的矩阵。

下式为原本的列矩阵：
$$
\begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix}
$$
而转移矩阵为下式：
$$
\begin{bmatrix} 1 & a & b \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}
$$
就是直接考虑题目给的式子转移就好，最后用快速幂算出来 $F_i$ 就好了。

然后考虑如何加减，若是加 $1$，就是上面的式子；而如果是减 $1$，就考虑上面矩阵的逆矩阵。所以可以把 $F_i$ 的式子移个项，就像下面：
$$
F_{i+2}=F_{i+1}+a\times F_i+b
\\
F_i=(F_{i+2}-F_{i+1}-b)\div a
$$
这样子做完了以后，也可以把减 $1$ 的矩阵写出来：

若 $a$ 不等于 $0$，则：
$$
\begin{bmatrix} 0 & 1 & 0 \\ a^{-1} & -a^{-1} & -b\times a^{-1} \\ 0 & 0 & 1 \end{bmatrix}
$$
若 $a$ 等于 $0$，则：
$$
\begin{bmatrix} 0 & 1 & 0 \\ 0 & 1 & -b \\ 0 & 0 & 1 \end{bmatrix}
$$
这样就把操作的矩阵列出来了。

但是写完以后，就要考虑答案怎么算出来了。因为只需要算出矩阵的 $(1,1)$ 位的答案，所以 $F_i\times F_j$ 的答案与 $F_i\times F_j^T$ 的答案是相同的。

因为矩阵是没有交换律的，所以这里是一个很 trick 的想法。

考虑 $F_i\times F_j^T$，则乘上转移矩阵 $mul$ 时，就是这样：
$$
(mul\times F_i)\times(mul\times F_j)^T=mul\times F_i\times F_j^T\times mul^T
$$
这样就可以直接乘了，因为中间的 $F_i\times F_j^T$ 是已经算出来的，所以可以直接用线段树转移了。

一些实现的细节就放到代码里了，题目拜拜！
```cpp
#include<bits/stdc++.h>
#define pl p<<1
#define pr p<<1|1
#define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
using namespace std;
constexpr int N=300000+10,inf=0x3f3f3f3f3f3f3f3f,base=46313246,mod=1e9+7;
struct mat{
	int a[3][3]{};
	inline void init(){
		memset(a,0,sizeof a);
		a[0][0]=a[1][1]=a[2][2]=1;
	}
	inline mat operator*(const mat &_)const{
		mat x;
		for(int i=0;i<3;i++){
			for(int k=0;k<3;k++){
				for(int j=0;j<3;j++){
					x.a[i][j]=x.a[i][j]+a[i][k]*_.a[k][j]%mod;
					if(x.a[i][j]>mod) x.a[i][j]-=mod;
				}
			}
		}
		return x;
	}
	inline mat operator+(const mat &_)const{
		mat x;
		for(int i=0;i<3;i++){
			for(int j=0;j<3;j++){
				x.a[i][j]=a[i][j]+_.a[i][j];
				if(x.a[i][j]>mod) x.a[i][j]-=mod;
			}
		}
		return x;
	}
	inline bool operator!=(const mat &_)const{
		for(int i=0;i<3;i++){
			for(int j=0;j<3;j++) if(a[i][j]!=_.a[i][j]) return 1;
		}
		return 0;
	}
	inline mat trans(){
		mat x;
		for(int i=0;i<3;i++){
			for(int j=0;j<3;j++) x.a[i][j]=a[j][i];
		}
		return x;
	}
}inv,mul,invT,mulT,tr[N<<2],tag1[N<<2],tag2[N<<2],tmp,f,fT;
inline mat ksm(mat x,int a){
	mat mul; mul.init();
	while(a){
		if(a&1) mul=mul*x;
		x=x*x; a>>=1;
	}
	return mul;
}
inline int ksm(int x,int a){
	int mul=1;
	while(a){
		if(a&1) mul=mul*x%mod;
		x=x*x%mod; a>>=1;
	}
	return mul;
}
int n,q,A,B,a[N];
inline void pushup(int p){tr[p]=tr[pl]+tr[pr];}
inline void build(int p,int L,int R){
	tag1[p].init(); tag2[p].init();
	if(L==R){
		tr[p]=ksm(mul,a[L-1]-1)*f;
		tr[p]=tr[p]*fT*ksm(mulT,a[L+1]-3);
		return;
	}
	int mid=(L+R)>>1;
	build(pl,L,mid); build(pr,mid+1,R);
	pushup(p);
}
inline void Tag(int p,mat k1,mat k2){
	tag1[p]=k1*tag1[p]; tag2[p]=tag2[p]*k2;
	tr[p]=k1*tr[p]*k2;
}
inline void pushdown(int p){
	if(tag1[p]!=tmp||tag2[p]!=tmp){//这里优化会快很多
		Tag(pl,tag1[p],tag2[p]);
		Tag(pr,tag1[p],tag2[p]);
		tag1[p].init(); tag2[p].init();
	}
}
inline void update(int p,int L,int R,int l,int r,mat k1,mat k2){
	if(r<L||l>R) return; 
	if(l<=L&&R<=r){
		Tag(p,k1,k2);
		return;
	}
	pushdown(p);
	int mid=(L+R)>>1;
	if(l<=mid) update(pl,L,mid,l,r,k1,k2);
	if(r>mid) update(pr,mid+1,R,l,r,k1,k2);
	pushup(p);
}
inline int query(int p,int L,int R,int l,int r){
	if(r<L||l>R) return 0;
	if(l<=L&&R<=r) return tr[p].a[0][0];
	pushdown(p);
	int mid=(L+R)>>1,res=0;
	if(l<=mid) res+=query(pl,L,mid,l,r);
	if(r>mid) res+=query(pr,mid+1,R,l,r);
	if(res>mod) res-=mod;
	return res;
}
signed main(){
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q>>A>>B;
	for(int i=1;i<=n;i++) cin>>a[i];
	f.a[0][0]=2; f.a[1][0]=f.a[2][0]=1;
	fT=f.trans();
	mul.a[0][0]=1; mul.a[1][0]=1;
	mul.a[0][1]=A;
	mul.a[0][2]=B;                mul.a[2][2]=1;
	if(A){
		               inv.a[1][0]=ksm(A,mod-2); 
		inv.a[0][1]=1; inv.a[1][1]=mod-ksm(A,mod-2);
		               inv.a[1][2]=mod-B*ksm(A,mod-2)%mod; inv.a[2][2]=1;
	}else{
		inv.a[0][1]=inv.a[1][1]=inv.a[2][2]=1;
		inv.a[1][2]=mod-B;
	}
	mulT=mul.trans(); invT=inv.trans();
	tmp.init();
	build(1,2,n-1);
	while(q--){
		string opt; cin>>opt;
		int l,r; cin>>l>>r;
		if(opt=="plus"){
			update(1,2,n-1,l+1,r+1,mul,tmp);
			update(1,2,n-1,l-1,r-1,tmp,mulT);
		}else if(opt=="minus"){
			update(1,2,n-1,l+1,r+1,inv,tmp);
			update(1,2,n-1,l-1,r-1,tmp,invT);
		}else cout<<query(1,2,n-1,l+1,r-1)<<"\n";
	}
	return 0;
}
```
