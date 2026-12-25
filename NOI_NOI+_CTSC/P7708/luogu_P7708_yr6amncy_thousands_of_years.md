## solution
两种操作太过麻烦，只有一种操作是会做的，考虑把一种操作换成另一种，交换换成赋值，赋的值不定，赋值换成交换，只需要新开个点就行了。

那么只有交换操作了，那就简单了，分成左边增减和右边增减两部分，维护一个 $cnt$ 数组表示原来每个点的出现情况，$b$ 数组表示经过操作后的点对应原来的哪个点，$pos$ 表示原来的点对应操作后的哪个点。

右边操作的三操作按 $b$ 数组上的点计算，交换操作也直接按 $b$ 数组交换即可。

左边操作的三操作按原序列点计算，交换操作会把计算过的两点全部交换，所以将出现次数，与对应位置，以及 $b$ 序列上交换即可，贡献先删了再加上就好了（贡献为出现次数乘上值）。

## code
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
const int N=4e5+9,lenn=500;
int n,m,q;
int a[N],bel[N],cnt[N],b[N],lin[N],len,Ans[N],pos[N];
struct node{
	int opt,x,y;
}ee[N];
struct Node{
	int l,r,id;
}e[N];
inline bool cmp(Node aa,Node bb)
{
	if(bel[aa.l]==bel[bb.l])
	{
		if(bel[aa.l]&1)
			return aa.r<bb.r;
		return aa.r>bb.r;
	}
	return bel[aa.l]<bel[bb.l];
}
int ans=0;
inline void ad1(int u)
{
	if(ee[u].opt==3)
	{
		cnt[b[ee[u].x]]++;
		ans+=a[b[ee[u].x]];
	}
	else
	{
		swap(b[ee[u].x],b[ee[u].y]);
		swap(pos[b[ee[u].x]],pos[b[ee[u].y]]);
	}
}
inline void del1(int u)
{
	if(ee[u].opt==3)
	{
		cnt[b[ee[u].x]]--;
		ans-=a[b[ee[u].x]];
	}
	else
	{
		swap(b[ee[u].x],b[ee[u].y]);
		swap(pos[b[ee[u].x]],pos[b[ee[u].y]]);
	}
}
inline void ad2(int u)
{
	if(ee[u].opt==3)
	{
		cnt[ee[u].x]++;
		ans+=a[ee[u].x];
	}
	else
	{
		ans-=cnt[ee[u].x]*a[ee[u].x];
		ans-=cnt[ee[u].y]*a[ee[u].y];
		swap(cnt[ee[u].x],cnt[ee[u].y]);
		swap(pos[ee[u].x],pos[ee[u].y]);
		swap(b[pos[ee[u].x]],b[pos[ee[u].y]]);
		ans+=cnt[ee[u].x]*a[ee[u].x];
		ans+=cnt[ee[u].y]*a[ee[u].y];
	}
}
inline void del2(int u)
{
	if(ee[u].opt==3)
	{
		cnt[ee[u].x]--;
		ans-=a[ee[u].x];
	}
	else
	{
		ans-=cnt[ee[u].x]*a[ee[u].x];
		ans-=cnt[ee[u].y]*a[ee[u].y];
		swap(cnt[ee[u].x],cnt[ee[u].y]);
		swap(pos[ee[u].x],pos[ee[u].y]);
		swap(b[pos[ee[u].x]],b[pos[ee[u].y]]);
		ans+=cnt[ee[u].x]*a[ee[u].x];
		ans+=cnt[ee[u].y]*a[ee[u].y];
	}
}
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=m;i++)
	{
		cin>>ee[i].opt;
		if(ee[i].opt==3)
			cin>>ee[i].x;
		else
		{
			if(ee[i].opt==1)
			{
				++n;
				cin>>ee[i].x;
				cin>>a[n];
				ee[i].y=n;
			}
			else
			{
				cin>>ee[i].x>>ee[i].y;
			}
		}
	}
	for(int i=1;i<=max(n,m);i++)
		bel[i]=(i-1)/lenn+1,b[i]=i,lin[i]=a[i],pos[i]=i;
//	sort(lin+1,lin+1+n);
//	len=unique(lin+1,lin+1+n)-lin;
//	for(int i=1;i<=n;i++)
//		b[i]=lower_bound(lin+1,lin+1+len,b[i])-lin;
	cin>>q;
	for(int i=1;i<=q;i++)
	{
		cin>>e[i].l>>e[i].r;
		e[i].id=i;
	}
	sort(e+1,e+1+q,cmp);
	int l=1,r=0;
	for(int i=1;i<=q;i++)
	{
		while(r<e[i].r) ad1(++r);
		while(l>e[i].l) ad2(--l);
		while(l<e[i].l) del2(l++);
		while(r>e[i].r) del1(r--);
		Ans[e[i].id]=ans;
	}
	for(int i=1;i<=q;i++)
	{
		cout<<Ans[i]<<endl;
	}
}
/*

*/
```
