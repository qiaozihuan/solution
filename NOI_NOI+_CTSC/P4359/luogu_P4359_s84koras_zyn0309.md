[题目传送门](https://www.luogu.com.cn/problem/P4359)

## 思路
首先这个东西一看就很[超级钢琴](https://www.luogu.com.cn/problem/P2048)，我们找出所有满足 $a_{k}^{k} \le N$ 的方案，按照 $a_k^k$ 为权值插入堆里面，考虑依次将每一个质因子减小。

我们依次取出前 $k$ 大的值，然后按照下面的方式转移到下一项：

1. 如果当前正在用的质因子还不是最小的，把当前质因子向前移动一位。
2. 如果当前还有未移动过的质因子可以用，把一个未移动过的质因子向前移动一位。

注意为了让方案不重，钦定每次移动不能超过上一次移动的质因子。

前面分解质因数的个数是远小于 $k$ 的，因此时间复杂度为 $O(k \log k)$。
## Code
```cpp
#include<bits/stdc++.h>
namespace fast_IO{
	#define IOSIZE 100000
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
}using namespace fast_IO;
using namespace std;
#define int long long
#define pb emplace_back
const int N=2e6+10;
int n,k,len;
vector<int>v;
struct node{
	int limit,val,cnt,pos,lef;
	inline node(int a=0,int b=0,int c=0,int d=0,int e=0){limit=a,val=b,cnt=c,pos=d,lef=e;}
	inline bool operator < (node x)const&{return val<x.val;}
};
priority_queue<node>q;
signed main(){
	cin>>n>>k;
	for(int i=2;i<128&&i<=n;++i){
	  bool flag=1;
	  for(int j=2;j*j<=i;++j){
		if(!(i%j)){
		  flag=0;
		  break;
		}
	  }
	  if(!flag)continue;
	  v.pb(i);
	  int cnt=1,now=i;
	  q.push(node(v.size()-1,i,0,0,0));
	  while(now*i<=n){
		now*=i;
		++cnt;
		q.push(node(v.size()-1,now,cnt-1,v.size()-1,0));
	  }
	}
	--k;
	while(k--){
	  node p=q.top();
	  q.pop();
	  if(p.lef!=p.pos){
		node p2=p;
		p2.val=p.val/v[p.pos]*v[p.pos-1];
		p2.pos=p.pos-1;
		q.push(p2);
	  }
	  if(p.cnt>1&&p.pos!=p.limit){
		node p2=p;
		p2.pos=p.limit-1;
		p2.val=p.val/v[p.limit]*v[p.limit-1];
		p2.lef=p.pos;
		p2.cnt=p.cnt-1;
		q.push(p2);
	  }
	}
	cout<<q.top().val<<"\n";
	return 0;
}
```
