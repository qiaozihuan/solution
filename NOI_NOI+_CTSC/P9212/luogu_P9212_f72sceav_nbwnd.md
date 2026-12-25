## solution

首先你先分类讨论一下，这里保证 $a_i,x,y<m$。

对于 $x>y$ 合法的数的值域为 $[m-x,m-y-1]$。

对于 $x<y$ 合法的数的值域为 $[0,m-y-1]\bigcup[m-x,m-1]$。

然后你发现还是没法做，套路地，发现模数 $m$ 会变化，我们考虑根号分治。

首先对于 $m<\sqrt n$ 我们可以选择直接记录在模 $m$ 意义下每个原来数对应的数，然后我们就可以分块后直接查了，具体一点就是我们先处理出每个数对应的模 $m$ 意义下的数是多少，然后我们设 $f_{i,j,k}$ 表示在模 $i$ 意义下第 $j$ 个块中前 $k$ 个数有多少个，然后对于每一种情况就可以直接查了。

然后对于 $m>\sqrt n$ 我们可以发现可以暴力枚举 $m$，就是说我们给每一个合法的情况加上一个 $km$ 我们暴力枚举 $k$ 就一定是正确的，然后就是扫描线了，但是你发现你直接树状数组做是不对的，会变成 $O(q\sqrt{n\log n})$，这是过不了的，所以我们使用分块，根号平衡一下，即我们只需要做到 $O(\sqrt n)-O(1)$ 的分块就可以了，因为此处的询问有 $O(q\sqrt n)$ 个。

具体来说，值域分块，此时我们记录前缀和，每次修改散块，然后再在后面的所有整块的懒标记上修改即可。

然后就是实现了。

## code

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

const int N=1e5+15;
const int M=415;

int ln[N],rn[N],loc[N];
int p[M][N],f[M][M][M];
int a[N],ans[N<<3];
int n,m,top,len;
struct question
{
	int loc,x,y,opt,id,m;
}q[N<<6];
int lazy[N],t[N];

bool cmp(question a,question b)
{
	return a.loc<b.loc;
}

void update(int pos,int x)
{
	for(int i=loc[pos]+1;i<=loc[100000];i++)
		lazy[i]+=x;
	for(int i=pos;i<=rn[loc[pos]];i++)
		t[i]+=x;
}

int query(int x)
{
	if(x<=0) return 0;
	return lazy[loc[x]]+t[x];
}

void solve1(int l,int r,int x,int y,int mod,int id)
{
	if(loc[l]==loc[r])
	{
		for(int i=l;i<=r;i++)
			if((p[mod][i]+x)%mod<(p[mod][i]+y)%mod)
				ans[id]++;
		return;
	}
	// cerr<<"query "<<l<<" "<<r<<" "<<x<<" "<<y<<" "<<mod<<endl;
	// cerr<<id<<" ";
	for(int i=l;i<=rn[loc[l]];i++)
		if((p[mod][i]+x)%mod<(p[mod][i]+y)%mod)
			ans[id]++;
	// cerr<<ans[id]<<" ";
	for(int i=ln[loc[r]];i<=r;i++)
		if((p[mod][i]+x)%mod<(p[mod][i]+y)%mod)
			ans[id]++;
	// cerr<<ans[id]<<endl;
	if(x>y)
	{
		for(int i=loc[l]+1;i<loc[r];i++)
			ans[id]=ans[id]+f[mod][i][mod-y-1]-f[mod][i][mod-x-1];
	}
	else 
	{
		for(int i=loc[l]+1;i<loc[r];i++)
			ans[id]=ans[id]+f[mod][i][mod-1]-f[mod][i][mod-x-1]+f[mod][i][mod-y-1];
	}
	// cerr<<endl;
	return;
}

signed main()
{
	cin>>n>>m;
	len=sqrt(n);
	// cerr<<len<<endl;
	// len=2000;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) loc[i]=(i-1)/len+1;
	for(int i=1;i<=loc[n];i++)
	{
		ln[i]=(i-1)*len+1;
		rn[i]=min(n,i*len);
	}
	for(int i=1;i<M;i++)
	{
		for(int j=1;j<=n;j++)
		{
			p[i][j]=a[j]%i;
			f[i][loc[j]][p[i][j]]++;
		}
		for(int j=1;j<=loc[n];j++)
			for(int k=1;k<i;k++)
				f[i][j][k]+=f[i][j][k-1];
	}
	for(int i=1;i<=m;i++)
	{
		int l,r,x,y,mod;
		cin>>l>>r>>x>>y>>mod;
		x%=mod,y%=mod;
		if(x==y) ans[i]=0;
		else if(mod<300) solve1(l,r,x,y,mod,i);
		else 
		{
			if(x<y)
			{
				q[++top]={r,0,mod-y-1,1,i,mod};
				q[++top]={l-1,0,mod-y-1,-1,i,mod};
				q[++top]={r,mod-x,mod-1,1,i,mod};
				q[++top]={l-1,mod-x,mod-1,-1,i,mod};
			}
			else
			{
				q[++top]={r,mod-x,mod-y-1,1,i,mod};
				q[++top]={l-1,mod-x,mod-y-1,-1,i,mod};
			}
		}
	}
	len=sqrt(100000);
	for(int i=1;i<=100000;i++) loc[i]=(i-1)/len+1;
	for(int i=1;i<=loc[100000];i++)
		ln[i]=(i-1)*len+1,rn[i]=min(100000,i*len);
	sort(q+1,q+top+1,cmp);
	int now=1;
	while(q[now].loc==0) now++;
	for(int i=1;i<=n;i++)
	{
		update(a[i],1);
		while(now<=top&&q[now].loc==i)
		{
			int l=q[now].x,r=q[now].y;
			// cerr<<l<<" "<<r<<endl;
			while(l<=100000)
			{
				ans[q[now].id]=ans[q[now].id]+(query(min(r,100000))-query(l-1))*q[now].opt;
				// cerr<<i<<" query "<<l<<" "<<r<<" get "<<query(min(r,100000))-query(l-1)<<endl;
				l+=q[now].m;
				r+=q[now].m;
			}
			now++;
		}
	}
	// cerr<<now<<" "<<top<<endl;
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
	return 0;
}
//写完写笔记
```
