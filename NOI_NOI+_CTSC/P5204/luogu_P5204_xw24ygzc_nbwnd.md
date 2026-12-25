## Solution

首先考虑，最小值的变化。

如果 $c_i<c_{i+1}$，那么 $a_i=c_i$。

如果 $c_i>c_{i+1}$，那么 $a_{i+k}=c_{i+1}$。

然后你会得到诸如此类的限制：

$$
\forall a_i,i\in[l,r] \ a_i\ge lim \\ 
\exists a_i,i\in[l,r] \ a_i=lim
$$

然后你可以通过固定一个 $lim$ 求得这个区间的答案。

发现有一些区间会交叉，然而它们的 $lim$ 是相同的，我们把它们连到一起就是说，对于某一段区间我们需要求：

$$
\forall a_i,i\in[l,r] \ a_i\ge lim \\
\forall i\in[l,r-k+1] \ \exists j\in[i,i+k-1] \ a_j=lim
$$

人话翻译：要求区间的每一个长度为 $k$ 的连续段至少有一个数是 $lim$。

我们只需要求出这个就是答案了。

我们设 $f_i$ 表示这个区间前 $i$ 个数的答案并且我么钦定 $a_i=lim$，那么不难得到一个转移式：

$$
f_i=\sum_{j=i-k+1}^{i} (10^9-lim)^{i-j}f_{j-1}
$$

这里的意思是我们钦定一些点就是 $lim$ 并且它满足了当前的这个限制，其他点随便选，但是不能是 $lim$，否则会和之前的算重。

显然的是这个不行，时间复杂度是 $O(len\cdot k)$ 的，直接爆炸。

那么我们在这里由两种做法，一种是优化上面的式子，这是容易的，我们发现我们只需要维护，一个单点加，区间乘，区间求和的线段树即可，这是容易实现的，复杂度 $O(len \log n)$。

这里我们考虑更优秀的解法，寻找等价的式子替代，发现这是可以的：

$$
f_i=f_{i-1}\cdot (10^9-lim+1)-f_{i-k-1}(10^9-lim)^k
$$

解释一下，前半部分就是 $i-2$ 之前已经选好了，第 $i-1$ 位随便选，但是我们这里是无法保证 $[i-k,i-1]$ 这个限制，所以我们要去除不合法的状态，不合法的状态显然是这个限制所包含的区间没有一个是 $lim$。

当然咯，为了统计完答案，我们需要跑到 $len+1$，否则 $a_{len}\ne lim$ 我们就统计不到。

然后就做完了。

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
#define int long long
//NO all in 
//NEVER get mad
//pay attention

const int N=1e6+15;
const int mod=1e9+7;

int f[N],limit[N];
int n,k;

int quick_pow(int x,int k)
{
	int res=1;
	while(k)
	{
		if(k&1) res=res*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return res;
}

int get(int lim,int len)
{
	f[0]=f[1]=1;
	int res1=1e9-lim;
	int res2=quick_pow(res1,k);
	for(int i=2;i<=len+1;i++)
	{
		f[i]=(res1+1)*f[i-1]%mod;
		if(i-k-1>=0) f[i]=(f[i]-(f[i-k-1]*res2%mod)+mod)%mod;
	}
	return f[len+1];
}

signed main()
{
	cin>>n>>k;
	for(int i=1;i+k-1<=n;i++) cin>>limit[i];
	int now,ans=1;
	for(int i=1;i<=n-k+1;i++)
	{
		now=i;
		while(limit[now+1]==limit[i]) now++;
		int len=now-i+k;
		if(i!=1&&limit[i-1]>limit[i]) len-=k;
		if(now!=n-k+1&&limit[now+1]>limit[now]) len-=k;
		if(len>0) ans=ans*get(limit[i],len)%mod;
		i=now;
	}
	cout<<ans<<endl;
	return 0;
}
//NO all in 
//NEVER get mad
//pay attention
```
