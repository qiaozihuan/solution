性质题。考虑经典结论：

>极小 mex 区间只有 $O(n)$ 个。这里极小 mex 区间指区间 $[l,r]$ 使得不存在区间 $[l',r']$ 满足 $\text{mex}(a_{[l,r]})=\text{mex}(a_{[l',r']})$。
>
>证明：假设 $[l,r]$ 是极小 mex 区间。$l=r$ 的情况只有 $O(1)$ 个，其余情况 $a_l\neq a_r$。分成 $a_l>a_r$ 和 $a_l<a_r$ 的区间，先考虑前者。由于是极小 mex 区间，故删除 $l$ 或 $r$ 都会使得 mex 变化，因此 $\text{mex}(a_{[l,r]})>a_l>a_r$。一个 $l$ 只会对应一个 $r$。假设存在 $r'>r$ 且 $[l,r']$ 是极小 mex 区间，并且 $a_l>a_{r'}$，那么 $\text{mex}(a_{[l,r]})>a_{l}>a_{r'}$，也就是说 $a_{r'}$ 在 $[l,r]$ 中已经出现过，删除 $r'$ 不会使得 mex 变化，故 $[l,r']$ 不是极小 mex 区间。

把区间放到平面直角坐标系中，可以划分出若干矩形，使得每个矩形内对应区间的 mex 都相等。先预处理出每个左端点对应的后缀的 mex，然后每次删除右端点 $r$，能影响到的左端点都 $>r'$，其中 $r'$ 是最右边的在 $r$ 左侧且 $a$ 值和 $r$ 相等的位置，没有设为 $0$。相当于把 mex 对 $a_{r}$ 取 $\min$。由于 mex 单调不升，因此可以用 set 维护，类似珂朵莉树处理即可。

对于一个矩形 $[l_1,r_1]\times [l_2,r_2]$，会贡献到 $[\max(1,l_2-r_1+1),r_2-l_1+1]$ 中。把贡献离线下来求一边 mex 即可。

求 mex 也可以用 set 维护，set 里存放没有出现过的数即可。

时间复杂度 $O(n\log n)$。

代码如下：

```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<vector>
#include<cstdio>
#include<bitset>
#include<queue>
#include<ctime>
#include<cmath>
#include<set>
#include<map>
#define infile(filename) freopen(filename".in","r",stdin)
#define outfile(filename) freopen(filename".out","w",stdout)
#define usefile(filename) infile(filename),outfile(filename)
using namespace std; typedef long long ll; typedef unsigned long long ull; typedef __int128 I;
namespace IO {
	const int BUF=1<<20; static char ch[BUF]={},out[BUF]={},*l=ch,*r=ch,*o=out;
#define FASTIO
#ifdef FASTIO
	inline char gc() { return (l==r&&(r=(l=ch)+fread(ch,1,BUF,stdin),l==r))?EOF:*l++; }
#else
	inline char gc() { return getchar(); }
#endif
	inline void flush() { fwrite(out,1,o-out,stdout),o=out; }
	inline void putc(char ch) { if(o==out+BUF) flush(); *o++=ch; }
	struct flusher{~flusher(){flush();}}_;
}; using IO::gc; using IO::putc;
template <typename T> void read(T &a) { static char fushu,ch; a=fushu=0; do ch=gc(); while(ch!='-'&&(ch<48||ch>57)); if(ch=='-') ch=gc(),fushu=1; do a=(a<<1)+(a<<3)+(ch^48),ch=gc(); while(ch>47&&ch<58); if(fushu) a=-a; }
template <typename T,typename ...Args> void read(T &a,Args &...args) { read(a),read(args...); }
template <typename T> void write(T a) { static char que[114]={},*p=que; if(!a) putc(48); if(a<0) putc('-'),a=-a; while(a) *p++=(a%10)^48,a/=10; while(p!=que) putc(*--p); putc(32); }
template <typename T,typename ...Args> void write(T a,Args ...args) { write(a),write(args...); }
template <typename T> void ckmax(T &a,T b) { if(a<b) a=b; }
template <typename T> void ckmin(T &a,T b) { if(b<a) a=b; }
const int N=100099;
int n,a[N]={},b[N]={},tmp[N]={},pre[N]={};
namespace MEX {
	int cnt[N]={}; set<int> out;
	void init() {
		memset(cnt,0,(n+1)<<2);
		out.clear();
		for(int i=0;i<=n;++i) out.insert(i);
	}
	void add(int x) {
		if(!cnt[x]) out.erase(x);
		++cnt[x];
	}
	void del(int x) {
		--cnt[x];
		if(!cnt[x]) out.insert(x);
	}
	int mex() {
		return *out.begin();
	}
}
struct note {
	mutable int l,r,v,t;
	friend bool operator < (const note &a,const note &b) {
		return a.l<b.l;
	}
}; set<note> st;
vector<int> pad[N],pdl[N];
void insert(int l1,int r1,int l2,int r2,int v) {
	if(l1>r1||l2>r2) return ;
	pad[max(1,l2-r1+1)].push_back(v);
	pdl[r2-l1+1].push_back(v);
}
int main()
{
	// usefile("mex");
	int i,j;
	read(n);
	for(i=1;i<=n;++i)
		read(a[i]);
	MEX::init();
	for(i=n;i;--i)
		MEX::add(a[i]),b[i]=MEX::mex();
	for(i=1;i<=n;i=j+1) {
		j=i; while(j<n&&b[i]==b[j+1]) ++j;
		st.insert((note){i,j,b[i],n});
	}
	for(i=1;i<=n;++i) {
		pre[i]=tmp[a[i]];
		tmp[a[i]]=i;
	}
	for(i=n;i;--i) {
		auto its=st.upper_bound((note){pre[i],0,0,0});
		if(its==st.begin()) ;
		else {
			--its;
			note nxt=(note){pre[i]+1,its->r,its->v,i-1};
			insert(its->l,its->r,i,its->t,its->v);
			its->r=pre[i],its->t=i-1;
			its=st.insert(nxt).first;
		}
		note nxt=(note){its->l,-1,a[i],i-1};
		auto its2=its;
		while(its2!=st.end()) {
			if(its2->v<=a[i]) break;
			nxt.r=its2->r;
			insert(its2->l,its2->r,i,its2->t,its2->v);
			++its2;
		}
		st.erase(its,its2);
		if(nxt.l<=nxt.r) st.insert(nxt);
		while(!st.empty()&&st.rbegin()->l>=i) {
			auto its=st.end(); --its;
			insert(its->l,its->r,i,its->t,its->v);
			st.erase(its);
		}
		if(!st.empty()&&st.rbegin()->r>=i) {
			auto its=st.end(); --its;
			insert(its->l,its->r,i,its->t,its->v);
			its->r=i-1,its->t=i-1;
		}
	}
	for(auto v:st) insert(v.l,v.r,1,v.t,v.v);
	MEX::init();
	for(i=1;i<=n;++i) {
		for(auto v:pad[i]) MEX::add(v);
		b[i]=MEX::mex();
		for(auto v:pdl[i]) MEX::del(v);
	}
	for(i=1;i<=n;++i) printf("%d ",b[i]); printf("\n");
	return 0;
}
```
