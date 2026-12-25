## P12522 [Aboi Round 1] 限りなく灰色へ(莫比乌斯反演+根号分治)

式子和推导都比较套路？

### solution

这个东西的判定似乎很简单，是一个套路类的东西，刚好最近做到过。

这个较为经典的结论是，对于任意维坐标系，判断一条线段上有多少个整点，如果包括两个整点端点，那么有 $\gcd(\left|x_{ed}-x_{st}\right|,\left|y_{ed}-y_{st}\right|)+1$ 个整点。

所以判定一个点是否被看到就是判断 $\gcd(\left|x-x_{st}\right|,\left|y-y_{st}\right|)$ 是否等于 $1$ 所以我们不难写出最开始的式子：
$$
\max_{x=1}^{X}\max_{y=1}^{Y}\sum_{i=1}^{n} [\gcd(\left|x-x_{i}\right|,\left|y-y_{i}\right|)=1]
$$
比较显然的是，可以莫反，开始莫反：
$$
\Rightarrow\max_{x=1}^{X}\max_{y=1}^{Y}\sum_{i=1}^{n} \sum_{d|\left|x-x_{i}\right|,d|\left|y-y_{i}\right|} \mu(d)
$$
交换求和：
$$
\Rightarrow\max_{x=1}^{X}\max_{y=1}^{Y}\sum_{d=1}\mu(d)\sum_{i=1}^{n} [d|\left|x-x_{i}\right|,d|\left|y-y_{i}\right|]
$$
然后化不动了。

考虑对 $d$ 根号分治，对于比较小的 $d$ 我们直接开桶记录，然后计入答案，对于比较大的 $d$ 不难发现后面的需要考虑的情况一定很少。

考虑证明一下。

首先存在一个枚举值域的循环，然后是枚举点，然后再枚举同余点的两个坐标，那么式子应该是：
$$
\sum_{d=B}^V n\cdot\frac{X}{d}\cdot\frac{Y}{d}
$$
然后是：
$$
\Rightarrow nXY\sum_{d=B}^V\frac{1}{d^2}
$$
然后是发现后面的式子是极其收敛的，估算值约为 $0.005$ 约成 $\frac{1}{B}$ 完全没有问题，所以复杂度是 $O(\frac{nXY}{B})$。

哦哦哦，这里有一个优化，要不然好像复杂度比较极限，就是考虑到只有 $\mu(d)\ne 0$ 的数才有意义，我们提前处理出来，这样会有一个 $\frac{1}{2}$ 的常数，可以稳稳通过，否则好像常数卡的比较紧，或者就没有想过放过去。

### code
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
//写完写笔记

const int N=2e3+15;
const int B=60;

int cnt[65][65][65];
int ans[N][N],sum[N][N];
int mu[N],stk[N],top;
int res[N],tot;
int x[N],y[N];
bool fl[N];
int X,Y,n;

void init()
{
	mu[1]=1;
	for(int i=2;i<N;i++)
	{
		if(!fl[i]) stk[++top]=i,mu[i]=-1;
		for(int j=1;j<=top&&stk[j]*i<N;j++)
		{
			fl[stk[j]*i]=1;
			if(i%stk[j]==0)
			{
				mu[stk[j]*i]=0;
				break;
			}
			mu[stk[j]*i]=-mu[i];
		}
	}
}

signed main()
{
	init();
	for(int i=1;i<=2000;i++)
		res[++tot]=i;
	cin>>X>>Y>>n;
	for(int i=1;i<=n;i++)
		cin>>x[i]>>y[i],sum[x[i]][y[i]]++;
	for(int i=1;i<B;i++)
	{
		int d=res[i];
		for(int j=1;j<=n;j++)
			cnt[i][x[j]%d][y[j]%d]++;
	}
	for(int i=1;i<B;i++)
	{
		int d=res[i];
		for(int x=1;x<=X;x++)
			for(int y=1;y<=Y;y++)
				ans[x][y]+=(cnt[i][x%d][y%d]-sum[x][y])*mu[d];
	}
	for(int i=B;i<=tot;i++)
	{
		int d=res[i];
		for(int j=1;j<=n;j++)
			for(int k=x[j]%d;k<=X;k+=d)
				for(int l=y[j]%d;l<=Y;l+=d)
				{
					if(k==x[j]&&l==y[j])
						continue;
					ans[k][l]+=mu[d];
				}
	}
	for(int i=1;i<=n;i++)
		ans[x[i]][y[i]]++;
	int q=0;
	for(int i=1;i<=X;i++)
		for(int j=1;j<=Y;j++)
			q=max(q,ans[i][j]);
	cout<<q<<endl;
	return 0;
}
//写完写笔记
```
