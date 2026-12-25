update: 更新了代码。

## solution：

请先明确 $a$ 序列和 $b$ 序列的定义。我们令 $V$ 为 $\sum|S_i|$。

我们容易求出每个 $a_i$ 被哪些**种**集合包含,我们将其摊开，设为 $c$ 序列。

我们需要对于 $a$ 序列分块，在每个块结尾存下每种集合的出现情况，花费 $ O(V) $ 的时间扫一遍,可以得到该块中元素的出现情况，反过来得到每种元素在 $a$ 序列块中的出现次数，进行前缀和，我们可以得到 $b$ 区间内元素在 $a$ 序列块的出现次数。

这样我们在 $a$ 序列上进行区间加法时，整块直接打上 lazy 标记，查询时将出现次数乘上 lasy 标记。

考虑散块呢？

如果一个一个处理的话需要 $O(1)$ 时间处理，似乎是非常麻烦的，我们需要注意到这个散块是连续的。

我们将 $c$ 序列进行分块，通过预处理一下每种集合中的 $c$ 序列块情况，然后前缀和，得到 $a$ 区间内元素在 $c$ 序列块的出现次数，我们将散块区间进行操作，对每个 $c$ 块打上 $出现次数 \times val$ 的标记。

剩下的 $c$ 序列上的散块只有 $O(\sqrt{n})$ 个数直接暴力跑加上对应的贡献就行了。

~~不会还假了吧。~~

好的没假。

## code：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned int
namespace fast_IO {
#define IOSIZE 100000
	char ibuf[IOSIZE], obuf[IOSIZE], *p111 = ibuf, *p222 = ibuf, *p333 = obuf;
#define getchar() ((p111==p222)and(p222=(p111=ibuf)+fread(ibuf,1,IOSIZE,stdin),p111==p222)?(EOF):(*p111++))
#define putchar(x) ((p333==obuf+IOSIZE)&&(fwrite(obuf,p333-obuf,1,stdout),p333=obuf),*p333++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T readdd() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool readdd(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void printtt(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) printtt(x / 10); putchar(x % 10 + 48); }
	inline bool readdd(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool readdd(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void printtt(char x) { putchar(x); }
	inline void printtt(char *x) { while (*x) putchar(*x++); }
	inline void printtt(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool readdd(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void printtt(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool readdd(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void printtt(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int readdd(T& a, T1&... other) { return readdd(a) + readdd(other...); }
	template<typename T, typename... T1> inline void printtt(T a, T1... other) { printtt(a), printtt(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p333 - obuf, 1, stdout); } } iooo;
	template<typename T> Fast_IO& operator >> (Fast_IO &iooo, T &b) { return readdd(b), iooo; }
	template<typename T> Fast_IO& operator << (Fast_IO &iooo, T b) { return printtt(b), iooo; }
#define cout iooo
#define cin iooo
#define endl '\n'
} using namespace fast_IO;
const int N=3e5+9,lenn=1000,lennn=301;
int bel1[N],bel2[N],b[N],bel[N],bell1[N],bell2[N],f[N],ff[N][lennn],g[N][lennn],cnt[N],vall[N][lennn];
vector<int> vv[N],V[N];
int c[N],val[N],be[N];
signed main()
{
	int n,k,m,q;
	cin>>n>>k>>m>>q;
	for(int i=1;i<=k;i++)
		cin>>b[i];
	int all=0;
	for(int i=1;i<=m;i++)
	{
		int cnt;
		cin>>cnt;
		all+=cnt;
		for(int j=1;j<=cnt;j++)
		{
			int val;
			cin>>val;
			vv[i].emplace_back(val);
			V[val].emplace_back(i);
		}
	}
	all=max(all,k);
	all=max(all,n);
	all=max(all,m);
	for(int i=1;i<=all;i++)
		bel[i]=(i-1)/lenn+1;
	all=0;
	for(int j=1;j<=n;j++)
	{
		be[j]=all+1;
		for(int v:V[j])
			c[++all]=v;
	}
	be[n+1]=all+1;
	for(int i=1;i<=k;i++)
	{
		cnt[b[i]]++;
		if(bel[i]!=bel[i+1] || i==k)
		{
			for(int j=1;j<=m;j++)
			{
				for(int v:vv[j])
				f[v]+=cnt[j];
			}
			for(int j=1;j<=n;j++)
			{
				ff[j][bel[i]]=f[j];
				f[j]=0;
			}
			for(int j=1;j<=m;j++)
				cnt[j]=0;
		}
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=bel[k];j++)
		{
			ff[i][j]+=ff[i-1][j];
		}
	}
	
	for(int i=1;i<=all;i++)
	{
		vall[c[i]][bel[i]]++;
	}
	for(int i=1;i<=k;i++)
	{
		for(int j=1;j<=bel[all];j++)
		{
			g[i][j]=g[i-1][j]+vall[b[i]][j];
		}
	}
	int lastans=0;
	while(q--)
	{
		int l,r,x,opt;
		cin>>opt>>l>>r;
		l^=lastans;
		r^=lastans;
//		cout<<l<<"!"<<r<<endl;
		if(opt==1)
		{
			cin>>x;
			int ll=bel[l],rr=bel[r];
			if(ll==rr)
			{
				for(int i=l;i<=r;i++)
					val[b[i]]+=x;
				for(int i=1;i<=bel[all];i++)
				{
					bell2[i]+=(g[r][i]-g[l-1][i])*x;
				}
			}
			else
			{
				ll++;
				rr--;
				for(int i=ll;i<=rr;i++)
					bell1[i]+=x;
				ll--;
				rr++;
				for(int i=l;i<=(ll)*lenn;i++)
					val[b[i]]+=x;
				for(int i=(rr-1)*lenn+1;i<=r;i++)
					val[b[i]]+=x;
				for(int i=1;i<=bel[all];i++)
				{
					bell2[i]+=(g[(ll)*lenn][i]-g[l-1][i])*x;
					bell2[i]+=(g[r][i]-g[(rr-1)*lenn][i])*x;
				}
			}
		}
		else
		{
			int ans=0;
			for(int i=1;i<=bel[k];i++)
			{
				ans+=(ff[r][i]-ff[l-1][i])*bell1[i];
			}
			l=be[l];
			r=be[r+1]-1;
			int ll=bel[l],rr=bel[r];
			if(ll==rr)
			{
				for(int i=l;i<=r;i++)
				{
					ans+=val[c[i]];
				}
			}
			else
			{
				ll++;
				rr--;
				for(int i=ll;i<=rr;i++)
				{
					ans+=bell2[i];
				}
				ll--;
				rr++;
				for(int i=l;i<=(ll)*lenn;i++)
					ans+=val[c[i]];
				for(int i=(rr-1)*lenn+1;i<=r;i++)
					ans+=val[c[i]];
			}
			cout<<ans<<endl;
			lastans=ans;
		}
		lastans%=65536;
	}
}
```
