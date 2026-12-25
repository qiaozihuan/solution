## 简化题意

给你一个 $n$ 维的坐标系，要求确定 $c$ 个点，存在以下 3 个限制：

1. $c$ 个点的坐标必须都是整点。
2. 所有坐标严格递增。
3. 所有点在一条直线上。

## solution

然后显然我们要考虑枚举直线，考虑枚举每一维终点与起点的差，这样子显然有 $\prod_{i=1}^{c} (m_i-x_i)$ 个可供选择的起点，然后考虑中间的整点，因为要求必须在一条直线上，所以说斜率应该是相同的，所以最后的点的数量应该是 $\gcd(x_1,x_2,...,x_n)-1$，减 1 是减去终点，也就是说起点我们可以等价的默认坐标为 $(0,0,...,0)$，终点我们认为是 $(x_1,x_2,...,x_n)$，然后我们可以列出式子，设 $\gcd(x_1,x_2,...,x_n)=d$：
$$
\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}...\sum_{x_n=1}^{m_n} C_{d-1}^{c-2} \prod_{i=1}^{n} (m_i-x_i)
$$
我们考虑对中间的 $\gcd$ 莫反一下，设 $minn=\min(m_i)$ 于是有：
$$
\Rightarrow \sum_{t=1}^{minn}C_{t-1}^{c-2}\sum_{x_1=1}^{m_1}\sum_{x_2=1}^{m_2}...\sum_{x_n=1}^{m_n} \prod_{i=1}^{n} (m_i-x_i) [d=t]
$$
$$
\Rightarrow \sum_{t=1}^{minn}C_{t-1}^{c-2}\sum_{x_1=1}^{\left \lfloor \frac{m_1}{t} \right \rfloor}\sum_{x_2=1}^{\left \lfloor \frac{m_2}{t} \right \rfloor}...\sum_{x_n=1}^{\left \lfloor \frac{m_n}{t} \right \rfloor} \prod_{i=1}^{n} (m_i-x_i) [d=1]
$$
$$
\Rightarrow \sum_{t=1}^{minn}C_{t-1}^{c-2}\sum_{x_1=1}^{\left \lfloor \frac{m_1}{t} \right \rfloor}\sum_{x_2=1}^{\left \lfloor \frac{m_2}{t} \right \rfloor}...\sum_{x_n=1}^{\left \lfloor \frac{m_n}{t} \right \rfloor} \prod_{i=1}^{n} (m_i-x_it) \sum_{k|x_1,k|x_2,...,k|x_n} \mu(k)
$$
$$
\Rightarrow \sum_{t=1}^{minn}C_{t-1}^{c-2}\sum_{k=1}^{\left \lfloor \frac{minn}{t} \right \rfloor} \mu(k)\sum_{x_1=1}^{\left \lfloor \frac{m_1}{tk} \right \rfloor}\sum_{x_2=1}^{\left \lfloor \frac{m_2}{tk} \right \rfloor}...\sum_{x_n=1}^{\left \lfloor \frac{m_n}{tk} \right \rfloor} \prod_{i=1}^{n} (m_i-x_itk) 
$$
设 $T=tk$：
$$
\Rightarrow \sum_{T=1}^{minn}\sum_{d|T} C_{d-1}^{c-2} \mu(\frac{T}{d})\sum_{x_1=1}^{\left \lfloor \frac{m_1}{T} \right \rfloor}\sum_{x_2=1}^{\left \lfloor \frac{m_2}{T} \right \rfloor}...\sum_{x_n=1}^{\left \lfloor \frac{m_n}{T} \right \rfloor} \prod_{i=1}^{n} (m_i-x_iT) 
$$
直接提出中间的求积符号：
$$
\Rightarrow \sum_{T=1}^{minn} \sum_{d|T} C_{d-1}^{c-2} \mu(\frac{T}{d}) \cdot \prod_{i=1}^{n}\sum_{x_1=1}^{\left \lfloor \frac{m_1}{T} \right \rfloor}\sum_{x_2=1}^{\left \lfloor \frac{m_2}{T} \right \rfloor}...\sum_{x_n=1}^{\left \lfloor \frac{m_n}{T} \right \rfloor} (m_i-x_iT) 
$$
考虑每一次只变化一个位置，对应其他的位置的贡献，不难发现是正确的，将后面的每一个 $(m_i-x_iT)$ 移动到对应的求和符号内，发现对应的每一个求和符号内是一个等差数列的形式，直接 $O(1)$ 计算，然后就可以写成下面的形式：
$$
\Rightarrow \sum_{T=1}^{minn} \sum_{d|T} C_{d-1}^{c-2} \mu(\frac{T}{d}) \cdot \prod_{i=1}^{n}\frac{(m_i-x_i+m_i-x_i\cdot\left \lfloor \frac{m_i}{T} \right \rfloor)\cdot\left \lfloor \frac{m_i}{T} \right \rfloor}{2}
$$
尝试把后面的 $x_i$ 去掉，即把直接求，变成使用总和减去多的值：
$$
\Rightarrow \sum_{T=1}^{minn} \sum_{d|T} C_{d-1}^{c-2} \mu(\frac{T}{d}) \cdot \prod_{i=1}^{n}\left \lfloor \frac{m_i}{T} \right \rfloor\cdot m_i-\frac{(\left \lfloor \frac{m_i}{T} \right \rfloor\cdot T+T)\cdot \left \lfloor \frac{m_i}{T} \right \rfloor}{2}
$$

我们把式子分为两个部分分开求。

我们可以先预处理：
$$
\sum_{T=1}^{minn} \sum_{d|T} C_{d-1}^{c-2} \mu(\frac{T}{d})
$$

然后就可以暴力求出了，复杂度 $O(Tnm+c_{max}m\log\log m)$。

## Code
```cpp
#include<bits/stdc++.h>
//吹き込んだそよ風が
//窓辺の花を揺らして
//仰ぐ今日の空は
//あの時描いた青だった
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
using namespace std;
// #define int long long
//写完写笔记

const int N=1e5+15;
const int M=21;
const int mod=10007;
const int inf=1e9;

int T,n,c;
int m[N];
int pre[N],invpre[N];
int p[M][N],C[M][N];
int stk[N],top;
bool fl[N];

int add(int a,int b)
{
	int res=a+b;
	if(res>=mod) res-=mod;
	return res;
}

void init()
{
	for(int i=2;i<=N-15;i++)
	{
		if(!fl[i]) stk[++top]=i;
		for(int j=1;j<=top&&stk[j]*i<=N-15;j++)
		{
			fl[stk[j]*i]=1;
			if(i%stk[j]==0) break;
		}
	}
	for(int i=0;i<=N-15;i++) C[0][i]=1;
    for(int j=1;j<=20;j++)
        for(int i=1;i<=N-15;i++) 
			C[j][i]=add(C[j-1][i-1],C[j][i-1]);
	// cerr<<C[2][3]<<endl;
	for(int c=2;c<=20;c++)
	{
		for(int j=1;j<=N-15;j++)
		{
			p[c][j]=C[c-2][j-1];
		}
		for(int i=1;i<=top;i++)
            for(int j=(N-15)/stk[i];j;j--) 
				p[c][j*stk[i]]=add(p[c][j*stk[i]],mod-p[c][j]);
	}
}

void solve()
{
	cin>>n>>c;
	int minn=inf;
	for(int i=1;i<=n;i++)
		cin>>m[i],minn=min(minn,m[i]);
	int ans=0;
	for(int i=1;i<=minn;i++)
	{
		int res=p[c][i];
		// cerr<<c<<" "<<i<<" "<<p[c][i]<<endl;
		// cout<<res<<endl;
		for(int j=1;j<=n;j++) 
		{
            int res1=m[j]/i;
            res=res*(1ll*m[j]*res1-(1ll+res1)*res1/2*i)%mod;
        }
		ans+=res;	
	}
	cout<<ans%mod<<endl;
}

signed main()
{
	init();
	cin>>T;
	while(T--)
		solve();
	return 0;
}
//写完写笔记
```
