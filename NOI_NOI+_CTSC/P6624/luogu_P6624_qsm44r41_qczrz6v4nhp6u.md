### Solution

生成树相关的计数，考虑 Matrix-Tree 定理。

然而这个 $\gcd$ 很烦。考虑消掉 $\gcd$，自然想到莫反。

$$\begin{aligned}
&\sum(\sum_{i=1}^{n-1}w_{e_i})\times\gcd(w_{e_1},w_{e_2},\cdots,w_{e_{n-1}})\\
=&\sum(\sum_{i=1}^{n-1}w_{e_i})\times(\sum _{\mathclap{d|\gcd(w_{e_1},w_{e_2},\cdots,w_{e_{n-1}})}}\varphi(d))\\
=&\sum_{d}\varphi(d)\sum[d|w_{e_1}\land d|w_{e_2}\land\cdots\land d|w_{e_{n-1}}]\sum_{i=1}^{n-1} w_{e_i}
\end{aligned}$$

枚举 $d$，将满足 $d|w_e$ 的边加入到图中，再统计所有生成树的边权和。

但是 Matrix-Tree 定理的适用范围是元素的集合 $\mathcal S$，元素的加法 $+$、乘法 $\times$ 构成的代数结构 $({\mathcal S},+,\times)$ 是交换环。$({\mathbb Z},+,+)$ 显然不是交换环，我们需要另外构造一个交换环。

我们用一个二元组 $(a,b)$ 表示，其中 $a$ 是生成树边权和，$b$ 是生成树个数。则我们可以定义加法、乘法及其单位元：

- $(a,b)+(c,d)=(a+c,b+d)$。

- $(a,b)\times (c,d)=(ad+bc,bd)$。

- 加法单位元 $0=(0,0)$。

- 乘法单位元 $1=(0,1)$。

设 ${\mathcal N}=\{(a,b)|a,b\in \mathbb Z\}$，则 $({\mathcal N},+,\times)$ 是交换环，其中对于任意 $(a,b)$，存在加法逆元 $(-a,-b)$；对于 $b\ne 0$，$(a,b)$ 存在乘法逆元 $(-\frac{a}{b^2},\frac{1}{b})$。

至于证明，将 $(a,b)$ 写成矩阵的形式就随便证了。

然而复杂度是 $O(n^3w)$ 的，T 飞。我们只在加入的边数大于等于 $n-1$ 时求行列式，这样的复杂度是 $O(n^3\times \frac 1n\sum d(w))\le O(n^4\max d(w))$ 的，加上跑不满，可以通过。

### Code

跑得飞快，目前是次优解。

```cpp
bool _Start;
#include<bits/stdc++.h>
#define Tp template<typename T>
#define Ts template<typename T,typename... _T>
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
char ibuf[1<<20],*p1=ibuf,*p2=ibuf,obuf[1<<20],*p3=obuf,*p4=obuf+(1<<20);
#define getchar() (p1==p2&&(p2=ibuf+fread(p1=ibuf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define flush() (fwrite(obuf,1,p3-obuf,stdout),p3=obuf)
#define putchar(c) (*p3++=c,p3==p4&&flush())
struct IO{~IO(){flush();}}_;
Tp inline void read(T &x){
	x=0;static char c;static bool f;
	c=getchar(),f=0;
	for(;c<48||c>57;c=getchar())f|=c=='-';
	for(;c>47&&c<58;c=getchar())x=x*10+(c^48);
	if(c=='.'){
		static long double s;s=0.1;
		for(c=getchar();c>47&&c<58;c=getchar(),s/=10)x+=s*(c^48);
	}
	f&&(x=-x);
}
Ts inline void read(T &x,_T&... y){read(x),read(y...);}
Tp inline void write_uns(const T &x){
	if(x>9)write_uns(x/10);
	putchar(x%10^48);
}
Tp inline void write(const T &x){
	if(x<0)putchar('-'),write_uns(~x+1);
	else write_uns(x);
}
Tp inline void writesp(const T &x){write(x),putchar(' ');}
Tp inline void writeln(const T &x){write(x),putchar('\n');}
Ts inline void writesp(const T &x,const _T&... y){writesp(x),writesp(y...);}
Ts inline void writeln(const T &x,const _T&... y){writesp(x),writeln(y...);}
Tp inline void assign(T *a,int n,const T &b){while(n--)*a++=b;}
Tp inline void copy(T *a,const T *b,int n){while(n--)*a++=*b++;}
Tp inline T min(const T &a,const T &b){return a<b?a:b;}
Tp inline T max(const T &a,const T &b){return b<a?a:b;}
Ts inline T min(const T &a,const T &b,const _T&... c){return min(min(a,b),c...);}
Ts inline T max(const T &a,const T &b,const _T&... c){return max(max(a,b),c...);}
Tp inline T abs(const T &a){return max(a,-a);}
Tp inline T gcd(const T &a,const T &b){return !a?b:(!b?a:gcd(b,a%b));}
Tp inline T lcm(const T &a,const T &b){return a*b/gcd(a,b);}
Ts inline T gcd(const T &a,const T &b,const _T&... c){return gcd(gcd(a,b),c...);}
Ts inline T lcm(const T &a,const T &b,const _T&... c){return lcm(lcm(a,b),c...);}
Tp inline void ckmin(T &a,const T &b){b<a&&(a=b);}
Tp inline void ckmax(T &a,const T &b){a<b&&(a=b);}
constexpr int N=35,M=N*N+5,W=2e5+5,mod=998244353,imod=mod-2;
ll qpow(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=a*a%mod)
		if(b&1)res=res*a%mod;
	return res; 
}
struct Mat{
	ll a,b;
	Mat(){a=b=0;}
	Mat(ll _a,ll _b){a=_a,b=_b;}
	friend Mat operator +(const Mat &u,const Mat &v){
		return Mat((u.a+v.a)%mod,(u.b+v.b)%mod);
	}
	friend Mat operator -(const Mat &u,const Mat &v){
		return Mat((u.a-v.a+mod)%mod,(u.b-v.b+mod)%mod);
	}
	friend Mat operator *(const Mat &u,const Mat &v){
		return Mat((u.a*v.b+u.b*v.a)%mod,u.b*v.b%mod);
	}
	friend Mat operator /(const Mat &u,const Mat &v){
		ll id=qpow(v.b,imod);
		return Mat((u.a*v.b-u.b*v.a%mod+mod)%mod*id%mod*id%mod,u.b*id%mod);
	}
	operator bool(){
		return b;
	}
};
const Mat zero=Mat(0,0),eps=Mat(0,1);
Mat mat[N][N];
// Mat of the Mat.
ll det(int n){
	Mat res=eps;
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++)
			if(mat[j][i]){
				std::swap(mat[i],mat[j]),i!=j&&(res=zero-res);
				break;
			}
		if(!mat[i][i])return 0;
		Mat inv=eps/mat[i][i];
		for(int j=i+1;j<=n;j++){
			Mat d=mat[j][i]*inv;
			for(int k=i;k<=n;k++)
				mat[j][k]=mat[j][k]-d*mat[i][k];
		}
		res=res*mat[i][i];
	}
	return res.a;
}
int p[W],plen,phi[W];bool v[W];
void sieve(int n){
	phi[1]=1;
	for(int i=2;i<=n;i++){
		if(!v[i])p[++plen]=i,phi[i]=i-1;
		for(int j=1;i*p[j]<=n;j++){
			v[i*p[j]]=1;
			if(i%p[j]==0){
				phi[i*p[j]]=phi[i]*p[j];
				break;
			}
			phi[i*p[j]]=phi[i]*(p[j]-1);
		}
	}
}
struct edge{
	int x,y,z;
	edge(){x=y=z=0;}
	edge(int _x,int _y,int _z){x=_x,y=_y,z=_z;}
};
edge e[M];
int n,m,cnt[W];
bool _End;
int main(){
	fprintf(stderr,"Static Memory = %.4lf MiB\n",abs(&_Start-&_End)/1048576.0);
	read(n,m);
	int w=0;
	for(int i=1;i<=m;i++){
		read(e[i].x,e[i].y,e[i].z);
		ckmax(w,e[i].z);
		for(int j=1;j*j<=e[i].z;j++)
			if(e[i].z%j==0){
				++cnt[j];
				if(j*j!=e[i].z)++cnt[e[i].z/j];
			}
	}
	sieve(w);
	ll ans=0;
	for(int d=1;d<=w;d++){
		if(cnt[d]<n-1)continue;
		for(int i=1;i<=m;i++){
			if(e[i].z%d)continue;
			int x=e[i].x,y=e[i].y;Mat z=Mat(e[i].z,1);
			mat[x][y]=mat[x][y]-z;
			mat[y][x]=mat[y][x]-z;
			mat[x][x]=mat[x][x]+z;
			mat[y][y]=mat[y][y]+z;
		}
		ans=(ans+phi[d]*det(n-1))%mod;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
				mat[i][j]=zero;
	}
	writeln(ans);
	return 0;
}
```
