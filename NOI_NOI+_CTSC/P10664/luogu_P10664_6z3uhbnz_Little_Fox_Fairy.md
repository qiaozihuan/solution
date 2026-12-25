单位根反演。

推式子。

$$ \sum\limits_{i=0}^{\lfloor \frac{n}{k} \rfloor} \begin{pmatrix}
   n \\
   ik
\end{pmatrix} F_{ik} \\ 

 = \sum\limits_{i=0}^{n} \begin{pmatrix}
   n \\
   i
\end{pmatrix} F_{i} [k | i]  \\ 

 = \sum\limits_{i=0}^{n} \begin{pmatrix}
   n \\
   i
\end{pmatrix} F_{i} \dfrac{1}{k} \sum\limits_{j=0}^{k-1} \omega_{k}^{ij} \\

 = \dfrac{1}{k} \sum\limits_{j=0}^{k-1} \sum\limits_{i=0}^{n} \begin{pmatrix}
   n \\
   i
\end{pmatrix} F_{i} \omega_{k}^{ij} $$

对于这个斐波那契数列你可以用矩阵快速幂求，然后后面那一坨就可以直接二项式定理了。

令 $ mat $ 表示求斐波那契数列的初始矩阵，$ I $ 表示单位矩阵，则有：

$$ = \dfrac{1}{k} \sum\limits_{j=0}^{k-1} ((mat \omega_k^j + I)^n)_{1,1}
$$

总时间复杂度 $ O(Tk \log n) $。

Code:

```cpp
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO
} using namespace fast_IO;
typedef unsigned long long ull;
const int N=2e5+10;
struct FastMod {
    ull u,MOD;
    inline void init(int iMOD) {
    	MOD=iMOD;
    	u=((__int128)(1)<<64)/MOD;
	}
	template<typename T>
	inline int f(T x) {
		ull q=(ull)(((__int128)(x)*u)>>64);
		ull r=x-q*MOD;
		return (r>=MOD?r-MOD:r);
	}
}mod;

int n,k,e[N];
int P;
inline int qpow(int x,int y=P-2) {
	int res=1;
	while (y) {
		if (y&1) res=mod.f(res*x);
		x=mod.f(x*x),y>>=1;
	}
	return res;
}
int p[N],len;
int getg() {
	int x=P-1;
	len=0;
	for (int i=2;i*i<=x;i++) if (x%i==0) {
		p[++len]=i;
		while (x%i==0) x/=i;
	}
	if (x>1) p[++len]=x;
	for (int i=2;;i++) {
		bool can=1;
		rep(j,1,len) {
			if (qpow(i,(P-1)/p[j])==1) {
				can=0;
				break;
			}
		}
		if (can) return i;
	}
}
struct Matrix {
	int a[2][2];
	void init() {
		a[0][0]=a[1][1]=1;
		a[0][1]=a[1][0]=0;
		return ;
	}
	void Init() {
		a[0][0]=a[0][1]=a[1][0]=a[1][1]=0;
		return ;
	}
	inline friend Matrix operator + (const Matrix &x,const Matrix &y) {
		Matrix res;
		rep(i,0,1) rep(j,0,1) res.a[i][j]=x.a[i][j]+y.a[i][j];
		return res;
	}
	inline friend Matrix operator * (const Matrix &x,const Matrix &y) {
		Matrix res;res.Init();
		rep(i,0,1) rep(j,0,1) rep(k,0,1) res.a[i][j]=mod.f(res.a[i][j]+mod.f(x.a[i][k]*y.a[k][j]));
		return res;
	}
};
inline Matrix qpow(Matrix x,int y) {
	Matrix res;res.init();
	while (y) {
		if (y&1) res=res*x;
		x=x*x,y>>=1;
	}
	return res;
}
void solve() {
	cin>>n>>k>>P;
	mod.init(P);
	const int invk=qpow(k);
	const int g=getg();
	const int gen=qpow(g,(P-1)/k);
	int res=0;
	rep(j,0,k-1) {
		Matrix mat,I;I.init();
		const int now=qpow(gen,j);
		mat.a[0][0]=mat.a[0][1]=mat.a[1][0]=now;
		mat.a[1][1]=0;
		mat=mat+I;
		res=mod.f(res+qpow(mat,n).a[0][0]);
	}
	res=mod.f(res*invk);
	cout<<res<<endl;
	return ;
}
signed main() {
	int _;cin>>_;
	while (_--) solve();
	return (0-0);
}
```
