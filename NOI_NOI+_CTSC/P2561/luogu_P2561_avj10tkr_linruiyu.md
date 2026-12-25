简单的 Pólya 定理的应用，不会 Pólya 定理的可以先回[【模板】Pólya 定理](https://www.luogu.com.cn/problem/P4980)学习一下。

给出 Pólya 定理：
$$
ans=\frac{1}{|G|}\sum_{g\in G}m^{\lambda(g)}
$$
$G$ 为一个置换群，$g$ 是 $G$ 中的一个置换，$\lambda(g)$ 是 $g$ 中环的数量，$m$ 是颜色数量。

回到本题，先要理清置换群的数量，考虑不变、旋转和翻转一共 $6$ 种，然后颜色数量是黑白染色，只有 $2$ 种颜色。记 $m=\frac{n\times(n+1)}{2}$，最后就是要算每个置换的环的数量：
1. 不变，每个置换自己和自己成环，数量为 $m$ 个。
2. 旋转 $120$ 和 $240$ 度，若 $n=3k+1,k\in N^{*}$，则中央一个点自己成环，数量有 $\lfloor \frac{m}{3} \rfloor+1$，否则数量有 $\lceil \frac{m}{3} \rceil$，整合一下得到这一部分数量是 $\lceil \frac{m}{3} \rceil$。
3. 翻转，在中轴线上的点自己成环有 $\lceil \frac{n}{2} \rceil$ 个，不在中轴线上的点两边对应成环，所以数量有 $\frac{m-\lceil \frac{n}{2} \rceil}{2}$ 个，加一下得到共有 $\frac{m+\lceil \frac{n}{2} \rceil}{2}$。

综上所述，$ans=\dfrac{1}{6}(2^m+2\times 2^{\lceil \frac{m}{3} \rceil}+3\times 2^{\frac{m+\lceil \frac{n}{2} \rceil}{2}})$。这样式子就推好了，其他就是高精度了，直接上最朴素的高精度就好了。
```cpp
#include<bits/stdc++.h>
#define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define MAXSIZE 1<<21
// #define faster 1
#define pl p<<1
#define pr p<<1|1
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
	inline bool blank(const char x){return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
	inline void read(double &rdx){double t=0;int x=0,s=0,f=1;char c;do c=gc();while(!isdigit(c)&&c!='-'&&c!='.');if (c=='-')f=-1,c=gc();while(isdigit(c)&&c!='.')x=(c^48)+(x<<1)+(x<<3),c=gc();if(c=='.')c=gc();else{rdx=x*f;return;}while(c>='0'&&c<='9')t=t*10+(c^48),s=-~s,c=gc();while(s--)t/=10;rdx=(x+t)*f;}
	inline void read(string &x){x="";char a=gc();for(;blank(a)&&(a^-1);a=gc());for(;!blank(a)&&(a^-1);a=gc())x+=a;}
	inline void read(char &x){char a=gc();for(;blank(a)&&(a^-1);a=gc());if(!blank(a)&&(a^-1))x=gc();}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	template<typename t,typename ...T> inline void read(t &x,T&...y){read(x),read(y...);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	inline void write(const char *x){fputs(x,stdout);}
	inline void write(const string &x){fputs(x.c_str(),stdout);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
	inline void writeln(string x){write(x),pc('\n');}
	inline void writetr(string x){write(x),pc(' ');}
	template<typename t,typename ...T> inline void write(t x,T...y){write(x),write(y...);}
}
using namespace lry;
constexpr int N=200+10,M=500,inf=0x3f3f3f3f,B=600;
struct bignum{
	int a[N*2]{},len{};
	inline bignum operator+(const bignum &_)const{
		bignum x;
		x.len=max(len,_.len);
		for(int i=1;i<=x.len;i++) x.a[i]=a[i]+_.a[i];
		for(int i=1;i<=x.len;i++) if(x.a[i]>=10) x.a[i+1]++,x.a[i]-=10;
		if(x.a[x.len+1]>0) x.len++;
		return x;
	}
	inline bignum operator*(const bignum &_)const{
		bignum x;
		x.len=len+_.len;
		for(int i=1;i<=len;i++){
			for(int j=1;j<=_.len;j++){
				x.a[i+j-1]+=a[i]*_.a[j];
				x.a[i+j]+=x.a[i+j-1]/10;
				x.a[i+j-1]%=10;
			}
		}
		while(!x.a[x.len]&&x.len>1) x.len--;
		return x;
	}
	inline void print(){
		for(int i=len;i>=1;i--) write(a[i]);puts("");
	}
	inline bignum operator/(const int &_)const{
		bignum x;
		x.len=len;
		int p=0;
		// cout<<_<<endl;
		// for(int i=len;i>=1;i--) cout<<x.a[i];cout<<endl;
		for(int i=len;i>=1;i--){
			x.a[i]=(p*10+a[i])/_;
			p=(p*10+a[i])%_;
		}
		// x.print();
		while(!x.a[x.len]&&x.len>1) x.len--;
		return x;
	}
};
inline bignum ksm(bignum x,int a){
	bignum mul; mul.a[1]=1; mul.len=1;
	while(a){
		if(a&1) mul=mul*x;
		x=x*x; a>>=1;
	}
	return mul;
}
int n,m;
signed main(){
	read(n);
	m=n*(n+1)/2;
	bignum n2,n3;
	n2.a[1]=2; n2.len=1;
	n3.a[1]=3; n3.len=1;
	// ksm(n2,m).print();
	bignum ans=((ksm(n2,m)+n2*ksm(n2,(m+2)/3)+n3*ksm(n2,(m+(n+1)/2)/2)))/6;
	ans.print();
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}  
```
