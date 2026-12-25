## 题目简述

对于一个十进制数 $N$ ，计 $g(N)$ 等于 $N$ 的数位之和，$S_N$ 为 $g(x) \le N$ 且 $x$ 数位上的数大于 $0$ 的 $x$ 的集合，$f(x)$ 为属于 $S_x$ 中的数两两相乘的和，求 $f(x)$ 模 $10^6+3$ 的值。

## 解题思路

先简化一下题目，只考虑 $f(x)$ 的求解，设集合数组为 $x_i$ ，则
$$
f(x)=\Sigma_{i=1}^{n}\Sigma_{j=i+1}^{n}x_ix_j
$$
发现这样需枚举 $i$ 与 $j$ ，导致时间复杂度到了 $O(n^2)$ ，而发现这个式子可以转化一下，得到下面这个式子。
$$
f(x)=\frac{(\Sigma_{i=1}^{n}x_i)^2-\Sigma_{i=1}^{n}x_{i}^{2}}{2}
$$
这样只需要 $O(n)$ 的时间求出 $f(x)$ 的答案，时间复杂度优秀。

而在看到这个 $n$ 的大小的时候，就联想到矩阵优化加速
$dp$ 的经典套路，则下面继续思考 $dp$ 的设计与转移。

因为要求的是小于 $N$ 的答案，所以可以先算出等于 $N$ 的答案再在最后求和，这是可以在矩阵乘的时候可以同时算出的。

所以可以计：

$G(x)$ 为 $g[i]=x$ 的数量之和。

$F(x)$ 为 $g[i]=x$ 的数之和。

$H(x)$ 为 $g[i]=x$ 的数的平方之和。

再考虑它们之间的转移：

先考虑 $G(x)$ 的转移，即在 $i$ 的数位后加一位，这一位的取值由 $1$ 到 $9$ ，所以 $G(x)$ 可从 $[x-9,x-1]$ 转移。即：

$G(x)=\Sigma_{i=1}^{9}G(x-i)$

再考虑 $F(x)$ ，同样可以从 $[x-9,x-1]$ 转移，一次的转移，此次数字乘十，还得到 $i \times G(x)$ 的贡献。即：

$F(x)=\Sigma_{i=1}^{9}10F(x-i)+i \times G(x-i)$

最后是 $H(x)$ ，考虑一个事情，$(10x+i)^2=100x^2+20ix+i^2$ ，用 $H(i),G(i),F(i)$ 替换其中的 $x$ 发现它的转移如下式：

$H(x)=\Sigma_{i=1}^{9}100H(x-i)+20i \times F(x-i)+i^2 \times G(x-i)$

因为发现只用考虑一位上的值，所以只有 $9$ 个数，可以直接在矩阵里转移。

共是 $29 \times 29$ 的矩阵，即 $9$ 位的 $G(i),F(i),H(i)$ 和 $\Sigma F(i),\Sigma H(i)$ ，最后答案为
$$
f(x)=\frac{(\Sigma F(i))^2-\Sigma H(i)}{2}
$$
再在打完矩阵后，发现初始矩阵乘上转移矩阵后与转移矩阵相同，所以可以直接把初始矩阵设为转移矩阵。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define pl lson[p]
#define pr rson[p]
#define up(i,x,y) for(int i=x;i<=y;i++)
#define dn(i,y,x) for(int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
using namespace std;
namespace lry{
	char buf[MAXSIZE],*p1=buf,*p2=buf;
	char pbuf[MAXSIZE],*pp=pbuf;
	inline int gc(){
		#if faster
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		#else
			return getchar();
		#endif
	}
	inline void pc(const char &c){
		#if faster
			if(pp-pbuf==MAXSIZE) fwrite(pbuf,1,MAXSIZE,stdout),pp=pbuf;*pp++=c;
		#else
			putchar(c);
		#endif
	}
	inline void read(double& rdx){double t=0;int x=0,s=0,f=1;char c;do c=gc();while(!isdigit(c)&&c!='-'&&c!='.');if (c=='-')f=-1,c=gc();while(isdigit(c)&&c!='.')x=(c^48)+(x<<1)+(x<<3),c=gc();if(c=='.')c=gc();else{rdx=x*f;return;}while(c>='0'&&c<='9')t=t*10+(c^48),s=-~s,c=gc();while(s--)t/=10;rdx=(x+t)*f;}
	inline void read(string& s){char ch=gc();while(ch=='\n')ch=gc();while(ch!='\n'){s+=ch;ch=gc();}}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	template<typename t,typename ...T>
	inline void read(t &x,T&...y){read(x),read(y...);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
}
using namespace lry;
constexpr int N=200000+10,mod=1e6+3;
struct mat{
	int a[29][29]{};
	inline void init(){
		for(int i=0;i<29;i++) a[i][i]=1;
	}
	inline mat operator*(const mat &_)const{
		mat x;
		for(int i=0;i<29;i++){
			for(int j=0;j<29;j++){
				for(int k=0;k<29;k++) (x.a[i][j]+=a[i][k]*_.a[k][j])%=mod;
			}
		}
		return x;
	}
	inline mat operator+(const mat &_)const{
		mat x;
		for(int i=0;i<29;i++){
			for(int j=0;j<29;j++) x.a[i][j]=(a[i][j]+_.a[i][j])%mod;
		}
		return x;
	}
};
int n;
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
signed main(){
	read(n);
	mat tmp;
	for(int i=0;i<9;i++) tmp.a[i][0]=1;
	for(int i=0;i<8;i++) tmp.a[i][i+1]=1;

	for(int i=0;i<9;i++) tmp.a[i][9]=i+1;
	for(int i=9;i<18;i++) tmp.a[i][9]=10;
	for(int i=9;i<17;i++) tmp.a[i][i+1]=1;

	for(int i=0;i<9;i++) tmp.a[i][18]=(i+1)*(i+1);
	for(int i=9;i<18;i++) tmp.a[i][18]=20*(i-8);
	for(int i=18;i<27;i++) tmp.a[i][18]=100;
	for(int i=18;i<26;i++) tmp.a[i][i+1]=1;

	for(int i=0;i<9;i++) tmp.a[i][27]=i+1;
	for(int i=9;i<18;i++) tmp.a[i][27]=10;

	for(int i=0;i<9;i++) tmp.a[i][28]=(i+1)*(i+1);
	for(int i=9;i<18;i++) tmp.a[i][28]=20*(i-8);
	for(int i=18;i<27;i++) tmp.a[i][28]=100;
	tmp.a[27][27]=1;
	tmp.a[28][28]=1;
	tmp=ksm(tmp,n);
	writeln((tmp.a[0][27]*tmp.a[0][27]%mod-tmp.a[0][28]+mod)%mod*ksm(2,mod-2)%mod);
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
代码再见！
