## 题意简述

每一个人手上原来有一个寿司，有价格，每次询问一个区间 $[l,r]$，再给定一个新的寿司，从 $l$ 开始遍历到 $r$ 结束，若当前的人的寿司价格比现在移动到它面前的寿司价格低，那么他会交换两个寿司，问交换结束后没人要的寿司的价格。

## solution

这个东西，我们先考虑如果只有全局询问咋做？

显然的是我们可以开一个堆，每一次取出最大值即可，因为此时我们不用关注元素的顺序。

然后就是对序列分块了，对于整块我们就可以类似上面的做法，散块就暴力修改，但是问题在于如果一个块上次当作整块修改了，这一次又需要暴力修改，那么我们是不知道它的顺序的，我们直接暴力修就是错的。

但是此时我们发现对于一个区间的修改，如果这一次先用 $x$ 修，然后再用 $y$ 修，和这一次先用 $y$ 修，然后再用 $x$ 修是等价的，也就是说我们是可以通过我们所知道的用于当前块修改的数还原出现在的块。

所以做法就是，使用大根堆维护序列最大值，使用小根堆维护序列最小值，每次的整块修改就把序列最大值与修改的数比较，如果大于就把最大值取出，把这个数拍进去然后记录一下，否则就把修改的数直接扔给下一个块。

对于散块，我们需要先暴力重构出这个块原有的样子，即我们每次从小根堆中取出最小的数与当前数比较如果比当前数小，先把当前数扔到堆中，然后改变当前数为堆顶元素，最后弹出，做完后当前的堆中的数就没用了，可以直接清除。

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
#define int long long
//写完写笔记

const int N=1e6+15;

int ln[N],rn[N],loc[N];
priority_queue<int> maxx[N];
priority_queue<int,vector<int>,greater<int>> minn[N];
int a[N];
int n,q,len=2000;

void rebuild(int x)
{
	if(minn[x].empty()) return;
	for(int i=ln[x];i<=rn[x];i++)
	{
		if(a[i]>minn[x].top())
		{
			minn[x].push(a[i]);
			a[i]=minn[x].top();
			minn[x].pop();
		}
	}
	while(!minn[x].empty())
		minn[x].pop();
}

int solve(int l,int r,int now)
{
	if(loc[l]==loc[r])
	{
		rebuild(loc[l]);
		for(int i=l;i<=r;i++)
			if(a[i]>now)
				swap(a[i],now);
		while(!maxx[loc[l]].empty())
			maxx[loc[l]].pop();
		for(int i=ln[loc[l]];i<=rn[loc[l]];i++)
			maxx[loc[l]].push(a[i]);
		return now;
	}
	rebuild(loc[l]);
	for(int i=l;i<=rn[loc[l]];i++)
		if(a[i]>now)
			swap(a[i],now);
	while(!maxx[loc[l]].empty())
		maxx[loc[l]].pop();
	for(int i=ln[loc[l]];i<=rn[loc[l]];i++)
		maxx[loc[l]].push(a[i]);
	for(int i=loc[l]+1;i<loc[r];i++)
		if(maxx[i].top()>now)
		{
			maxx[i].push(now);
			minn[i].push(now);
			now=maxx[i].top();
			maxx[i].pop();
		}
	rebuild(loc[r]);
	for(int i=ln[loc[r]];i<=r;i++)
		if(a[i]>now)
			swap(a[i],now);
	while(!maxx[loc[r]].empty())
		maxx[loc[r]].pop();
	for(int i=ln[loc[r]];i<=rn[loc[r]];i++)
		maxx[loc[r]].push(a[i]);
	return now;
}

signed main()
{
	cin>>n>>q;
	len=sqrt(n);
	for(int i=1;i<=n;i++) loc[i]=(i-1)/len+1;
	for(int i=1;i<=loc[n];i++) 
	{
		ln[i]=(i-1)*len+1;
		rn[i]=min(i*len,n);
	}
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		maxx[loc[i]].push(a[i]);
	} 
	while(q--)
	{
		int l,r,x;
		cin>>l>>r>>x;
		if(r>=l) cout<<solve(l,r,x)<<endl;
		else 
		{
			x=solve(l,n,x);
			x=solve(1,r,x);
			cout<<x<<endl;
		}
	}
	return 0;
}
//写完写笔记
```
