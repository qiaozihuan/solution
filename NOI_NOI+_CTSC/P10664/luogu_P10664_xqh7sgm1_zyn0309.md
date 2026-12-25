[题目传送门](https://www.luogu.com.cn/problem/P10664)

## 思路
$$
\sum_{i=0}^{\lfloor \frac{n}{k} \rfloor} 
\binom{n}{ik} F_{ik}
$$
式子非常丑陋，所以给它换一个形式。
$$
\sum_{i=0}^n
 \binom{n}{i} F_i [k|i]
$$
套路的用矩阵算斐波那契，令 $mat$ 为
$$
\begin{bmatrix}
  0&1 \\
  1&1
\end{bmatrix}
$$
则答案为
$$
\sum_{i=0}^{n}
\binom n {i} mat^i_{1,1} [k|i]
$$
注意到保证了 $k|(p-1)$，显然单位根反演。
$$
\sum_{i=0}^{n}
\binom n {i} mat^i_{1,1} [k|i]\\
=\frac 1 k \sum_{i=0}^{n}
\binom n {i} mat^i_{1,1} \sum_{j=0}^{k-1} \omega_k^{ij}\\
=\frac 1 k \sum_{j=0}^{k-1}\sum_{i=0}^{n}
\binom n {i} mat^i_{1,1} \omega_k^{ij}\\
=\frac 1 k \sum_{j=0}^{k-1} (\omega_k^j mat+I)^n_{1,1}
$$
时间复杂度 $O(Tk \log n)$。
## Code
```cpp
#include<bits/stdc++.h>
namespace fast_IO{
	#define IOSIZE 100000
		char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
	#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
	#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
	#define isdigit(ch) (ch>47&&ch<58)
	#define isspace(ch) (ch<33)
		template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
		template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
		template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
		inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
		inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
		inline void print(char x) { putchar(x); }
		inline void print(char *x) { while (*x) putchar(*x++); }
		inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
		inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
		inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
		inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
		inline void print(bool b) { putchar(b+48); }
		template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
		template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
		struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
		template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
		template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
	#define cout io
	#define cin io
}using namespace fast_IO;
using namespace std;
#define int long long 
#define pb emplace_back
int n,k,mod,g,ig;
inline int qpow(int a,int b){
	int res=1;
	while(b){
	  if(b&1)res=res*a%mod;
	  a=a*a%mod;
	  b>>=1;
	}
	return res;
}
inline int add(int a,int b){return ((a+=b)>=mod)?(a-mod):a;}
inline int norm(int a,int b){return ((a-=b)<0)?(a+mod):a;}
inline int omega(int n,int k){
	if(k<0)return qpow(ig,k*((mod-1)/n));
	else return qpow(g,k*((mod-1)/n));
}
struct mat{
	int v[2][2];
	inline void clear(){v[0][0]=v[0][1]=v[1][0]=v[1][1]=0;}
};
inline mat operator * (mat a,mat b){
	mat c;
	c.clear();
	for(int i=0;i<2;++i)
	for(int j=0;j<2;++j)
	for(int k=0;k<2;++k)
	  c.v[i][j]=add(c.v[i][j],a.v[i][k]*b.v[k][j]%mod);
	return c;
}
inline mat operator * (int a,mat b){
	for(int i=0;i<2;++i)
	for(int j=0;j<2;++j)
	  b.v[i][j]=b.v[i][j]*a%mod;
	return b;
}
inline mat operator + (mat a,mat b){
	for(int i=0;i<2;++i)
	for(int j=0;j<2;++j)
	  a.v[i][j]=add(a.v[i][j],b.v[i][j]);
	return a;
}
inline mat I(){
	mat a;
	a.clear();
	for(int i=0;i<2;++i)a.v[i][i]=1;
	return a;
}
inline mat qpow_mat(mat a,int b){
	mat res=I();
	while(b){
	  if(b&1)res=res*a;
	  a=a*a;
	  b>>=1;
	}
	return res;
}
inline void solve(){
	cin>>n>>k>>mod;
	vector<int>q;
	int x=mod-1;
	for(int i=2;i*i<x;++i){
	  if(x%i)continue;
	  q.pb(i);
	  while(!(x%i))x/=i;
	}
	if(x!=1)q.pb(x);
	for(int i=1;i<mod;++i){
	  bool flag=1;
	  for(int val:q){
		if(qpow(i,(mod-1)/val)==1){
		  flag=0;
		  break;
		}
	  }
	  if(flag){
		g=i;
		ig=qpow(g,mod-2);
		break;
	  }
	}
	mat m;
	m.v[0][0]=0,m.v[0][1]=1;
	m.v[1][0]=1,m.v[1][1]=1;
	int ans=0,wn=omega(k,1);
	for(int j=0;j<k;++j)ans=add(ans,qpow_mat(m+I(),n).v[1][1]%mod),m=wn*m;
	ans=ans*qpow(k,mod-2)%mod;
	cout<<ans<<"\n";
}
signed main(){
	int T=1;
	cin>>T;
	for(int i=1;i<=T;++i)solve();
	return 0;
}
```
