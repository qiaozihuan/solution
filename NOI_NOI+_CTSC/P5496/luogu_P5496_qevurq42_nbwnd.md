## PAM

首先要知道回文自动机的一个结点的含义，表示在原串中出现的一个本质不同的回文串，和 AC 自动机相同的，我们在路径上记录加入下一个回文串的字符，同时存在 $fail$ 指针，不同的是我们这个字符是在当前串的首尾同时加入。

由于回文串分奇偶两种情况，所以我们需要两个根，一个为奇根，一个为偶根。

定义 $last$ 表示当前字符串的最长回文后缀在回文自动机上对应的点。

定义 $fail$ 表示当前字串不等于该串的最长回文后缀。

定义 $len$ 为当前回文串长度。

这里采用在后方加入新字符的方式构建回文自动机。

定义偶根的编号为 $0$，长度为 $0$，$fail$ 指向奇根。

定义奇根的编号为 $1$，长度为 $-1$，$fail$ 指向自己。

这里定义的原因是为了方便，所以不同的定义初值的方式只是个人习惯的原因。

首先如果我们此时新加入了一个节点如何找 $fa$。

简单的，我们跳 $last$ 的 $fail$ 指针 (包括 $last$)，直到当前结点所构成的回文串前面的字符等于当前插入的字符，此时这个结点就可以直接转移，同时把 $last$ 更新为当前结点。

如何找 $fail$ 指针呢？

同样的我们在找到 $fa$ 后继续从 $fa$ 跳 $fail$ (这里不包括 $fa$)，直到当前结点所构成的回文串前面的字符等于当前插入的字符，那么该字符串的 $a$ 儿子就是这个结点的 $fail$ (这里的 $a$ 与新加入的字符相同)，这里就不用更新 $last$ 了。

那么根据回文串的性质一旦存在这样的点，那么当前的这个回文后缀一定出现过，也就是是说 $fail$ 一定存在。

至于如何知道当前串的前面的字符，根据长度直接还原即可。

这里的正确性应该是显然的。

考虑一下复杂度呢？

我们发现我们每一次最多向下增加一个长度，而当前这个位置一旦向上跳了，之后就不会再跳一遍了，除非后面存在一个位置和这个回文串相同，但是这就又相当于增加了一条边，然后又由于这些边的边数为 $O(N)$，所以时间复杂度为 $O(N)$。

然后一定要注意一下空间，直接开数组空间为 $O(N|siz|)$，$siz$ 表示字符集大小，如果字符集太大，可以考虑使用 map，那么时间就会变为 $O(N\log N)$，但是空间会变为 $O(N)$。

最开始自己对第一个点的添加有问题，这里直接说明一下，首先如果在偶根，这是一定不成立的，不满足我们上面提到的条件，所以它一定会跳到奇根，并认定它为 $fa$。

然后我们找 $fail$，又由于奇根的 $fail$ 指向它自己，所以跳到的点还是奇根，然后又由于我们没有建当前这个点，那么奇根的 $a$ 儿子指向的是 $0$ 即为空，但是由于 $0$ 代表偶根所以它的 $fail$ 一定是偶根。

注意在这里不能先建结点，一定要等 $fa$ 和 $fail$ 都找到了之后再建结点。

## solution

答案就是当前结点的 $fail$ 链长度。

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
//NO all in 
//NEVER get mad
//pay attention

const int N=1e6+15;

struct node
{
	int ch[26];
	int len,ans;
	int fail;
}t[N];
string s;
int lastans;
int last,cnt;

void init()
{
	cnt=1,last=0;
	t[0].ans=0,t[0].fail=1,t[0].len=0;
	t[1].ans=0,t[1].fail=1,t[1].len=-1;
}

int find(int now,int loc)
{
	while(s[loc-t[now].len-1]!=s[loc])
		now=t[now].fail;
	return now;
}

void insert(char ch,int loc)
{
	int fa=find(last,loc);
	if(!t[fa].ch[ch-'a'])
	{
		int fail=t[find(t[fa].fail,loc)].ch[ch-'a'];
		t[fa].ch[ch-'a']=++cnt;
		t[cnt].len=t[fa].len+2;
		t[cnt].ans=t[fail].ans+1;
		t[cnt].fail=fail;
	}
	last=t[fa].ch[ch-'a'];
}

signed main()
{
	cin>>s,s=' '+s;
	init();
	for(int i=1;i<(signed)s.size();i++)
	{
		s[i]=(s[i]-97+lastans)%26+97;
		insert(s[i],i);
		lastans=t[last].ans;
		cout<<lastans<<" ";
	}
	return 0;
}
//NO all in 
//NEVER get mad
//pay attention
```
