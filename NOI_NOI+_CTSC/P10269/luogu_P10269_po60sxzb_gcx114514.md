第一个问题：
$$
\begin{aligned}
Ans_1&=\sum_{T\subseteq S\&\&|T|=k}[\gcd_{x\in T}x=1]\\
&=\sum_{T\subseteq S\&\&|T|=k}\sum_{i|\gcd_{x\in T}x}\mu(i)\\
&=\sum_{i=1}^n\mu(i)C_{cnt_i}^k\\
\end{aligned}
$$
$cnt_i$ 表示 $i$ 的倍数的出现次数，$n$ 为值域。

第二个问题：

考虑容斥，如果一个数作为 $\gcd$ 那么其他选出来的数必定是其倍数，并且不是其倍数的倍数例如：当 $i$ 作为 $\gcd$ 时，
$$
ans_i=i(C_{cnt_i}^k-C_{cnt_{2i}}^k-C_{cnt_{3i}}^k-C_{cnt_{5i}}^k+C_{cnt_{6i}}^k\dots)\\
$$
可以发现 
$$
\begin{aligned}
ans_i&=i\sum_{j=1}\mu(j)C_{cnt_j}^k\\
\therefore Ans_2&=\sum_{i=1}^nans_i=\sum_{i=1}^ni\sum_{j=1}^{\lfloor\frac{n}{i}\rfloor}\mu(j)C_{cnt_{ij}}^k\\
&=\sum_{i=1}^nC_{cnt_i}^k\sum_{j|i}\mu(j)\frac{i}{j}\\
&=\sum_{i=1}^nC_{cnt_i}^k\sum_{j|i}\mu(j)id(\frac ij)\\
\because \mu\ * id &=\varphi\\
\therefore Ans_2&=\sum_{i=1}^nC_{cnt_i}^k\varphi(i)\\\
\end{aligned}
$$
现在这样是 $O(nm)$ 的暴力，肯定过不去，考虑优化。可以发现这两个式子只与 $cnt_i$ 的值有关，那么我们可以将式子改写为：
$$
\begin{aligned}
Ans_1&=\sum_{i=1}^vC_{i}^k\sum_{j=1}^n\mu(j)[cnt_j==i]\\
Ans_2&=\sum_{i=1}^vC_{i}^k\sum_{j=1}^n\varphi(j)[cnt_j==i]\\
v&=\max_{i=1}^n\ cnt_i
\end{aligned}
$$
可以发现两个式子后面一个求和号中的值是不随 $k$ 变化而变化的，那么我们可以花费 $O(n)$ 的代价算出来其和为 $S1_i$,$S2_i$，故：
$$
Ans_1=\sum_{i=1}^vC_i^kS1_i\\
Ans_2=\sum_{i=1}^vC_i^kS2_i\\
$$
由于 $cnt_i$ 的种类不会过多，大约是 $O(\sqrt n)$ 种，可以暴力了。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define mk make_pair
#define reaD read
#define raed read
#define haed head
#define cotu cout
#define se second
#define fi first
#define itn int
using namespace std;
const int Max=1e6+10;
int mod=998244353;
const int inf=1e9+10;

namespace fast_IO {
#define IOSIZE 1000000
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
#define endl '\n'
} using namespace fast_IO;


inline int read(){
	int x;
	cin>> x;
	return x;
}
int n,m;

ll ksm(ll a,int b){
	ll ans=1;
	for(;b;b>>=1){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
	}
	return ans;
}


int pri[Max],phi[Max],flag[Max],pos,mu[Max];

void pre(int n){
	mu[1]=phi[1]=1;
	for(int i=2;i<=n;++i){
		if(!flag[i]){
			pri[++pos]=i;
			phi[i]=i-1;
			mu[i]=-1;
		}
		for(int j=1;j<=pos&&pri[j]*i<=n;++j){
			flag[i*pri[j]]=1;
			if(i%pri[j]==0){
				phi[i*pri[j]]=phi[i]*pri[j];
				break;
			}
			mu[i*pri[j]]-=mu[i];
			phi[i*pri[j]]=phi[i]*(pri[j]-1);
		}
	}
}

int a[Max];

ll p[Max];
ll inv[Max];
ll C(int n,int m){
	return p[n]*inv[m]%mod*inv[n-m]%mod;
}

ll val[Max];
ll ans1[Max],ans2[Max];

void add(ll &a,ll b){
	a=a+b;
	a+=(a<0?mod:0);
	a-=((a>=mod)?mod:0);
}

signed main(){
	n=read();
	m=read();
	mod=read();
	int v=0;
	p[0]=1;
	for(int i=1;i<=n;++i){
		a[i]=read();
		v=max(v,a[i]);
		p[i]=p[i-1]*i%mod;
		val[a[i]]++;
	}
	pre(max(n,v));
	for(int i=1;i<=v;++i){
		for(int j=2*i;j<=v;j+=i) {
			val[i]+=val[j];
		}
	}
	inv[n]=ksm(p[n],mod-2);
	for(int i=n-1;i>=0;--i){
		inv[i]=inv[i+1]*(i+1)%mod;
	}
	for(int i=1;i<=max(n,v);++i)mu[i]=mu[i]+(mu[i]<0?mod:0);
	for(int i=1;i<=v;++i){
		for(int k=1;k<=val[i];++k){
			add(ans2[k],C(val[i],k)*phi[i]%mod);
			add(ans1[k],C(val[i],k)*mu[i]%mod);
		}
	}
	for(int i=1;i<=m;++i){
		int x=read();
		cotu << ans1[x] << ' ' << ans2[x] << "\n";
	}

	return 0;
}
```
