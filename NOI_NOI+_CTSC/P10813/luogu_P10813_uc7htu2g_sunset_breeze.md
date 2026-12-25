好题。

首先有个 trick：每次设定一个阈值 $t$，将序列中 $≤t$ 的设为 $0$，$>t$ 的设为 $1$，进行 $m$ 次操作。若对于 $1≤t≤V$ 操作后的序列均满足要求，则该序列满足要求。

证明用反证法即可。

那么如果本题的值域范围是 $[0,1]$ 时怎么做？注意到 $n\le 18$，也就是说不同的 $01$ 序列一共只有 $2^n$ 个。那么我们枚举这些 $01$ 序列，设一个 $01$ 序列的状态为 $S$，并且记 $flag_S$ 表示 $S$ 所代表的 $01$ 序列是否合法，那么每个序列用 $\mathcal O(m)$ 的时间复杂度去检查，如果最终是合法序列，那么令 $flag_{S}$ 为 $1$，否则为 $0$。综上预处理的时间复杂度就是 $\mathcal O(m2^n)$。

现在考虑将 $01$ 序列转化为值域在 $[1,V]$ 的序列，一个很 naive 的想法就是我们**从大到小**依次枚举 $[1,V]$ 中的每一个权值 $x$，把 $\ge x$ 的数设为 $1$，把 $<x$ 的数设为 $0$，最后根据预处理出的信息看是否满足条件，时间复杂度为 $\mathcal O(nV2^n)$。

优化思路也很明显，因为我们转移时有很多转移都是无用功，很有可能 $x$ 变为 $x-1$ 时整个序列的大小情况并没有变化，即整个序列关于 $x$ 所形成的 $01$ 序列和 $x-1$ 所形成的 $01$ 序列**是一样的**。

也就是设 $f_{i,S}$ 表示**按照权值顺序从大到小考虑整个序列**，当前已经考虑了序列中的**前 $i$ 大的数**，并且 $x<i-1$ 的数都满足条件，考虑当前 $i$ 这个数，所形成的 $01$ 序列为 $S$，此时的**方案数**。

转移为：
$$
f_{i,j}=
\begin{cases}
0,j\not\in S\\
\sum_{k}f_{i-1,k},j\in S
\end{cases}
$$

其中，$S$ 表示可以被排成有序的 0-1 序列的压缩状态的集合，$k$ 表示 $j$ 的二进制表示的一个真子集。注意，因为 $a'$ 是离散化后的序列，所以元素的值域是连续的，一旦 $t$ 变化，则 $b$ 一定也要变化，**故 $k$ 不能等于 $j$**，否则带来的后果就是你算出来的是值域 $\le t$ 的序列个数，**不方便后面的统计答案**。

若直接枚举子集，总体复杂度复杂度是 $\mathcal O(n3^n)$，接受不了。考虑使用**高维前缀和**，将每个二进制位视为一维，分别对每一维作前缀和处理，这样最后得到的就是某个状态的子集了。

高维前缀和预处理复杂度 $\mathcal O(n2^n)$，故总体复杂度 $\mathcal O(n^22^n)$。

最后一步就是怎么统计答案：对于值域在为 $[1,k]$ 的 $a'$，共有 $f_{k,2^n-1}$ 种。因为我们按照值域从大到小的顺序依次考虑，先考虑值为 $k$ 的位置，再考虑值为 $k-1$ 的位置，$k-2$ 的位置，$k-3$ 的位置……这样一个序列的 $01$ 序列一定是由原来的全 $0$ 序列变为最后的全 $1$ 序列，所以对于值域在 $[1,k]$ 的序列，它的合法个数就是 $f_{k,2^n-1}$。

那么如果我们求的是最终值域种类数为 $k$ 的合法序列个数呢？

我们可以将其中的每个元素 $i$，对应映射到某个值 $v_i$ 上，满足 $1\le v_1<v_2<\dots<v_k\le V$。这样，每一组 $\{v_i\}$，都构建了一个从 $a'$ 到 $a$ 的双射。由排列组合知识知，这样的 $\{v_i\}$ 有 $\binom{V}{k}$ 种。

所以，最终答案为：

$$\sum_{k=1}^n\binom{V}{k}f_{k,2^n-1}$$

这部分计算时间为 $\mathcal O(n^2)$。

所以总复杂度为 $\mathcal O(n^2 2^n+m 2^n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define pi pair<int,int>
#define fi first
#define sd second
#define mk make_pair
#define endl '\n'
#define pb push_back
#define int long long
typedef long long ll;
using namespace std;
namespace fast_IO{
static unsigned int precision=6,POW[10]={1,10,100,1000,10000,100000,1000000,10000000,100000000,1000000000};static char obuf[100000],*p3=obuf;
#ifdef ONLINE_JUDGE
static char ibuf[100000],*p1=ibuf,*p2=ibuf;
#define getchar()((p1==p2)&&(p2=(p1=ibuf)+fread(ibuf,1,100000,stdin),p1==p2)?(EOF):(*p1++))
#endif
#define putchar(x)((p3==obuf+100000)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
inline int64_t read(){int64_t s=0;int w=1;char ch;while(ch=getchar(),!(ch>47&&ch<58)&&(ch!=EOF))if(ch=='-')w=-1;if(ch==EOF)return 0;while((ch>47&&ch<58))s=s*10+ch-48,ch=getchar();return s*w;}template<typename T>static inline bool read(T&s){s=0;int w=1;char ch;while(ch=getchar(),!(ch>47&&ch<58)&&(ch!=EOF))if(ch=='-')w=-1;if(ch==EOF)return 0;while((ch>47&&ch<58))s=s*10+ch-48,ch=getchar();return s*=w,1;}template<typename T>static inline void print(T x){if(x<0)putchar('-'),x=-x;if(x>9)print(x/10);putchar(x%10+48);}static inline bool read(char&s){while(s=getchar(),isspace(s)&&s!=EOF);return s!=EOF;}static inline void print(char x){putchar(x);}static inline bool read(char*s){char ch;while(ch=getchar(),(ch<33)&&ch!=EOF);if(ch==EOF)return 0;while(!(ch<33)&&(ch!=EOF))*s++=ch,ch=getchar();*s='\0';return 1;}static inline void print(char*x){while(*x)putchar(*x++);}static inline void print(const char*x){for(int i=0;x[i];i++)putchar(x[i]);}static inline bool read(std::string&s){s="";char ch;while(ch=getchar(),(ch<33)&&ch!=EOF);if(ch==EOF)return 0;while(!(ch<33))s+=ch,ch=getchar();return 1;}static inline void print(std::string x){for(int i=0,n=x.size();i<n;i++)putchar(x[i]);}static inline bool read(bool&b){char ch;while(ch=getchar(),(ch<33)&&ch!=EOF);return ch==EOF?0:(b=ch^48,1);}static inline void print(bool b){putchar(b+48);}static inline bool read(double&x){char ch=getchar();int f=1;for(;(ch<48||57<ch)&&(ch!=EOF);ch=getchar())if(ch=='-')f=-1;if(ch==EOF)return 0;for(x=0;47<ch&&ch<58;ch=getchar())x=x*10+(ch^48);if(ch!='.')return x*=f,1;double y=0.1;for(ch=getchar();47<ch&&ch<58;ch=getchar())x+=y*(ch^48),y/=10;return x*=f,1;}static inline void print(double x){if(x<0)putchar('-'),x=-x;if(!precision)print((unsigned long long)(x-(unsigned long long)(x)>=0.5?x+1:x));else{unsigned long long xx=x;double y=((x-xx)*POW[precision]);unsigned long long yy=(y-(unsigned long long)(y)>=0.5?y+1:y);if(yy==POW[precision])xx++,yy=0;print(xx),putchar('.');for(int j=precision-1;~j;j--)putchar(48+yy/POW[j]%10);}}template<typename T,typename...T1>static inline int read(T&a,T1&...other){return read(a)+read(other...);}template<typename T,typename...T1>static inline void print(T a,T1...other){print(a),print(other...);}static struct Fast_IO{bool flag=1;inline~Fast_IO(){fwrite(obuf,p3-obuf,1,stdout);}inline void SetPrecision(int x){if(x>9)throw runtime_error("Precision too high!");else if(x<0)throw runtime_error("Precision too low!");else precision=x;}inline operator bool(){return flag;}}io;static Fast_IO&operator>>(Fast_IO&io,char*b){return io.flag&=read(b),io;}template<typename T>static Fast_IO&operator>>(Fast_IO&io,T&b){return io.flag&=read(b),io;}template<typename T>static Fast_IO&operator<<(Fast_IO&io,T b){return print(b),io;}
#define cout io
#define cin io
#define endl '\n'
}using namespace fast_IO;
const int N=20,M=550,inf=2e9,mod=1e9+7;
int qpow(int a,int b)
{
	int res=1;
	while(b)
	{
		if(b&1)res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
int cas;
int n,V,m,all,ans;
int b[M],p[M],q[M],f[1<<N],dp[N][1<<N];
bool flag[1<<N];
int C(int n,int m)
{
	if(n<m||m<0)return 0;
	int res=1,tmp=1;
	for(int i=V;i>=V-m+1;i--)res=res*i%mod;
	for(int i=1;i<=m;i++)tmp=tmp*i%mod;
	return res*qpow(tmp,mod-2)%mod;
}
void solve()
{
	cin>>n>>V>>m;all=(1<<n)-1;
	for(int i=1;i<=m;i++)
	{
		cin>>p[i]>>q[i];
		p[i]--;q[i]--;
	}
	for(int i=0;i<=all;i++)
	{
		for(int j=0;j<=n-1;j++)b[j]=(i>>j)&1;
		for(int j=1;j<=m;j++)if(b[p[j]]>b[q[j]])swap(b[p[j]],b[q[j]]);
		flag[i]=1;
		for(int j=1;j<=n-1;j++)flag[i]&=(b[j]>=b[j-1]);
	}
	dp[0][0]=1;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=all;j++)f[j]=dp[i-1][j];
		for(int j=0;j<=n-1;j++)
			for(int k=0;k<=all;k++)if((k>>j)&1)f[k]=(f[k^(1<<j)]+f[k])%mod;
		for(int j=0;j<=all;j++)
		{
			if(flag[j]==0)dp[i][j]=0;
			else dp[i][j]=((f[j]-dp[i-1][j])%mod+mod)%mod;
		}
	}
	for(int i=1;i<=n;i++)
		ans=(ans+dp[i][(1<<n)-1]*C(V,i)%mod)%mod;
	cout<<ans<<endl;
}
signed main()
{
	cas=1;
	while(cas--)solve();
	return 0;
}
```
