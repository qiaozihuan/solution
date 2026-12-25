::::info[AI 使用披露]
matrix 结构体是 GPT 帮我写的。
::::

我们发现经过若干次操作后，对于最终的任意一个 $a'_x$ 其一定满足： 

$$
a'_x=\prod_{i=1}^n a_i^{p_{i,x}}
$$

考虑直接维护 $p_i$，优点是不需要再去写一个离散对数。

构造一个矩阵 $M$ 使得 $M_{i,j}=p_{i,j}$ 易知初始状态即为单位矩阵，操作复合即为 $(+,\times)$ 矩阵乘法，因为是指数所以注意对 $998244352$ 取模。

考虑 $O(m)$ 次操作直接做矩阵乘法肯定不行，但是这个操作比较简单，第 $j$ 个操作对矩阵的影响就是对于每个 $i\in[1,n]\cap \Z,M_{i,x_j}\gets M_{i,u_j}+M_{i,v_j}$，所以单次操作可以做到 $O(n)$。

记做完 $m$ 次操作后的矩阵为 $A$，则询问要求的即为 $A^k$，直接快速幂求这个是 $O(n^3\log k)$ 的，但是只要记录所有 $A^{2^x}$，然后用答案向量依次复合上需要用到的矩阵即可降到 $O(n^2\log k\log V)$，具体见代码里的 calc 函数。

但这样很可能会被卡常，而你发现预处理和查询十分不平衡，所以使用 32 进制快速幂即可。

由于这题认为 $0^0=1$，所以需要特判一下指数真实值是否是 $0$，我的实现是在 Modint 里加了一个变量来专门表示。

时间复杂度 $O(nm+n^3p\log_pk+qn^2\log_pk\log V)$，其中 $p=32$。

```
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
#define popc(x) __builtin_popcount(x)
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using ld=long double;
const int N=205,M=205,mod=998244353;
template<int mod> struct Modint{
	int val;bool z;
	static int norm(const int& x){return x<0?x+mod:x; }
	Modint(ll x=0,bool _z=1){z=(!x)&&_z,val=norm(x%mod);}
	Modint inv()const{
		assert(val);
		int a=val,b=mod,u=1,v=0,t;
		while(b>0)	t=a/b,swap(a-=t*b,b),swap(u-=t*v,v);
		assert(a==1);
		return Modint(u);
	}
	friend Modint operator+(Modint x,Modint y){return Modint(x.val+y.val,x.z&&y.z);}
	friend Modint operator-(Modint x,Modint y){return Modint(x.val-y.val);}
	friend Modint operator*(Modint x,Modint y){return Modint(1ll*x.val*y.val,x.z|y.z);}
	friend Modint operator/(Modint x,Modint y){return Modint(1ll*x.val*y.inv().val);}
	void operator+=(Modint y){*this=*this+y;}
	void operator-=(Modint y){*this=*this-y;}
	void operator*=(Modint y){*this=*this*y;}
	void operator/=(Modint y){*this=*this/y;}
	bool operator==(Modint y){return val==y.val;}
	bool operator==(int y){return val==y;}
	bool operator!=(Modint y){return val!=y.val;}
	bool operator!=(int y){return val!=y;}
	Modint operator=(ll x){return (*this=Modint(x));}
	friend istream& operator>>(istream& in,Modint& x){
		ll tmp;
		return in>>tmp,x=tmp,in;
	}
	friend ostream& operator<<(ostream& out,Modint x){return out<<x.val;}
};
#define MI Modint<mod>
struct matrix{
	int n;
	vector<Modint<mod-1>>m;
	matrix(int n=0,bool identity=0):n(n),m(n*n,0){
		if(identity){
			for(int i=0;i<n;i++)	(*this)[i][i]=1;
		}
	}
	Modint<mod-1>* operator[](int i){return m.data()+i*n;}
	const Modint<mod-1>* operator[](int i)const{return m.data()+i*n;}
	friend matrix operator+(const matrix& a, const matrix& b) {
		assert(a.n==b.n);
		int n=a.n;
		matrix c(n);
		for(int i=0;i<n*n;i++)	c.m[i]=a.m[i]+b.m[i];
		return c;
	}
	friend matrix operator*(const matrix& a, const matrix& b) {
		assert(a.n==b.n);
		int n=a.n;
		matrix c(n);
		for(int i=0;i<n;i++){
			for(int k=0;k<n;k++){
				if(a[i][k].z)	continue;
				for(int j=0;j<n;j++)	c[i][j]=c[i][j]+a[i][k]*b[k][j];
			}
		}
		return c;
	}
	matrix& operator*=(const matrix& b){return *this=*this*b;}
	matrix& operator+=(const matrix& b){return *this=*this+b;}
	void print()const{
		for(int i=0;i<n;i++){
			for(int j=0;j<n;j++)	cout<<(*this)[i][j]<<" ";
			cout<<'\n';
		}
		cout<<'\n';
	}
}st,mtx,P[4][33];
MI q_pow(MI x,ll b){
	MI c=1;
	while(b){
		if(b&1)	c*=x;
		x*=x;b>>=1;
	}
	return c;
}
int n,m,q;
MI a[N],val[N];
void calc(MI* x,MI* y,matrix& P){
	for(int i=0;i<n;i++)	y[i]=1;
	for(int j=0;j<n;j++){
		for(int i=0;i<n;i++){
			if(x[i].z&&!P[i][j].z){
				y[j]=0;
				break;
			}
			y[j]*=q_pow(x[i],P[i][j].val);
		}
	}
	for(int i=0;i<n;i++)	swap(x[i],y[i]);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
	freopen("code.in","r",stdin);
	freopen("code.out","w",stdout);
#endif
	cin>>n>>m>>q;st=matrix(n,1);
	for(int i=1,x,y,z;i<=m;i++){
		cin>>x>>y>>z;x--,y--,z--;
		for(int j=0;j<n;j++)	st[j][x]=st[j][y]+st[j][z];
	}
	P[0][0]=P[1][0]=P[2][0]=P[3][0]=matrix(n,1);
	for(int i=1;i<=32;i++)	P[0][i]=P[0][i-1]*st;
	for(int i=1;i<=32;i++)	P[1][i]=P[1][i-1]*P[0][32];
	for(int i=1;i<=32;i++)	P[2][i]=P[2][i-1]*P[1][32];
	for(int i=1;i<=32;i++)	P[3][i]=P[3][i-1]*P[2][32];
	for(int i=1,k;i<=q;i++){
		cin>>k;
		for(int j=0;j<n;j++)	cin>>a[j];
		matrix& p1=P[3][k>>15],&p2=P[2][(k>>10)&31],&p3=P[1][(k>>5)&31],&p4=P[0][k&31];
		calc(a,val,p1);calc(a,val,p2);calc(a,val,p3);calc(a,val,p4);
		for(int j=0;j<n;j++)	cout<<a[j]<<" ";
		cout<<"\n";
	}
}
```
