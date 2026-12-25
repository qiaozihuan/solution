交了几十发才卡过去 qwq。
## 思路
按照 $1$ 到 $n$ 的顺序，把所有点的出边所对的点拍成一个长度为 $2m$ 的序列，对于这个序列进行带权分块。

具体而言，设 $d_i$ 为第 $i$ 个点的度数加 $1$（不加 $1 $ 你会被一堆度数为 $0$ 的点卡爆），然后每次如果往块里加入一个点之后当前块的 $\sum d_i$ 大于一个阈值 $B$ 就新开一个块。取 $B=\sqrt m$ 块数显然是 $O(\sqrt m)$ 量级的。

然后考虑拆贡献，首先散块对散块的很好求。直接打个标记，记一下每个 $1$ 到 $n$ 之间的点加了多少，暴力统计就行了。

然后现在需要统计的是整块对于包含它的询问的贡献和包含整块的修改对于散块的贡献。

（这样是不重不漏的，可以将贡献拆成（整块或散块的修改）对于（整块或散块的查询）的贡献。容易发现每种情况都只会在一次统计中被计算一次。）

然后考虑怎么处理后面两个，由于数据范围要求线性空间，考虑离线询问，逐块统计贡献。

具体的，定义 $sum_i$ 为以 $i$ 为结尾的前缀，它的所有出边指向的点在当前块内出现了多少次。

然后两种情况都可以把区间的 $sum$ 减一下判断加了多少个。

该部分代码如下：
```cpp
	for(int i=1;i<=qwq;++i){
	  //整块对于包含它的询问的贡献
	  if(q[i].opt==1)val+=(ull)q[i].val*(sum[q[i].r]-sum[q[i].l-1]);
	  else if(q[i].l<=L[pos]&&R[pos]<=q[i].r)ans[i]+=val;

	  //包含整块的修改对于散块的贡献
	  if(q[i].opt==2){
		int l=q[i].l,r=q[i].r;
		if(bl[l]==bl[r]){
		  if((l==L[bl[l]])&&(r==R[bl[r]]))continue;
	  	  ans[i]+=val2*(sum[r]-sum[l-1]);
	  	  continue;
		}
		if(l!=L[bl[l]])ans[i]+=val2*(sum[R[bl[l]]]-sum[l-1]);
		if(r!=R[bl[r]])ans[i]+=val2*(sum[r]-sum[L[bl[r]]-1]);
	  }
	  else if(q[i].l<=L[pos]&&R[pos]<=q[i].r)val2+=q[i].val;
	}
```

然后这道题基本上就做完了，但是实现不够精细的话可能会被卡常。

有一个优化较明显的技巧是在遍历出边的时候，把所有出边指向的点拍下来遍历，而不是直接遍历区间的所有出边，实测可优化 500ms 左右。

## Code
[提交记录](https://www.luogu.com.cn/record/230309047)
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define pb emplace_back
#define pii  pair<int,int> 
#define mk make_pair
using namespace std;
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
const int N=2e5+10;
int n,m,qwq,len,L[N],R[N],bl[N],siz[N],sum[N],cnt[N],a[2*N],tot,lef[N],rig[N],d[N],w[2*N];
ull delta[N],ans[N];
struct node{
	int opt,l,r,val;
}q[N];
vector<int>e[N];
inline void update_small(int l,int r,ull val){
	if(bl[l]==bl[r]){
	  if((l==L[bl[l]])&&(r==R[bl[r]]))return;
	  for(int i=lef[l];i<=rig[r];++i)
		delta[a[i]]+=val;
	  return;
	}
	if(l!=L[bl[l]]){
	  for(int i=lef[l];i<=rig[R[bl[l]]];++i)
		delta[a[i]]+=val;
	}
	if(r!=R[bl[r]]){
	  for(int i=lef[L[bl[r]]];i<=rig[r];++i)
		delta[a[i]]+=val;
	}
}
inline void query_small(int l,int r,int id){
	if(bl[l]==bl[r]){
	  if((l==L[bl[l]])&&(r==R[bl[r]]))return;
	  for(int i=lef[l];i<=rig[r];++i)
		ans[id]+=delta[a[i]];
	  return;
	}
	if(l!=L[bl[l]]){
	  for(int i=lef[l];i<=rig[R[bl[l]]];++i)
		ans[id]+=delta[a[i]];
	}
	if(r!=R[bl[r]]){
	  for(int i=lef[L[bl[r]]];i<=rig[r];++i)
		ans[id]+=delta[a[i]];
	}
}
signed main(){
	cin>>n>>m>>qwq;
	len=sqrt(m)*4.5;
	int u,v;
	for(int i=1;i<=m;++i){
	  cin>>u>>v;
	  e[u].pb(v);
	  e[v].pb(u);
	  ++d[u],++d[v];
	}
	for(int i=1;i<=n;++i){
	  lef[i]=tot+1;
	  for(int v:e[i])a[++tot]=v,w[tot]=i;
	  rig[i]=tot;
	  ++d[i];
	}
	bl[1]=L[1]=R[1]=1;
	siz[1]=d[1];
	for(int i=2;i<=n;++i){
	  bl[i]=bl[i-1];
	  if(siz[bl[i]]+d[i]>len){
		++bl[i];
		L[bl[i]]=R[bl[i]]=i;
	  }
	  else ++R[bl[i]];
	  siz[bl[i]]+=d[i];
	}
	for(int i=1;i<=qwq;++i){
	  cin>>q[i].opt>>q[i].l>>q[i].r;
	  if(q[i].opt==1){
	  	cin>>q[i].val;
		update_small(q[i].l,q[i].r,q[i].val);
	  }
	  else query_small(q[i].l,q[i].r,i);
	}
	for(int pos=1;pos<=bl[n];++pos){
	  for(int i=lef[L[pos]];i<=rig[R[pos]];++i)
		++cnt[a[i]];
	  for(int i=1;i<=n;++i)sum[i]=0;
	  for(int i=1;i<=tot;++i)sum[w[i]]+=cnt[a[i]];
	  for(int i=1;i<=n;++i)sum[i]+=sum[i-1];
	  ull val=0,val2=0;
	  for(int i=1;i<=qwq;++i){
		if(q[i].opt==1)val+=(ull)q[i].val*(sum[q[i].r]-sum[q[i].l-1]);
		else if(q[i].l<=L[pos]&&R[pos]<=q[i].r)ans[i]+=val;
		if(q[i].opt==2){
		  int l=q[i].l,r=q[i].r;
		  if(bl[l]==bl[r]){
			if((l==L[bl[l]])&&(r==R[bl[r]]))continue;
	  		ans[i]+=val2*(sum[r]-sum[l-1]);
	  		continue;
		  }
		  if(l!=L[bl[l]])ans[i]+=val2*(sum[R[bl[l]]]-sum[l-1]);
		  if(r!=R[bl[r]])ans[i]+=val2*(sum[r]-sum[L[bl[r]]-1]);
		}
		else if(q[i].l<=L[pos]&&R[pos]<=q[i].r)val2+=q[i].val;
	  }
	  for(int i=lef[L[pos]];i<=rig[R[pos]];++i)
		cnt[a[i]]=0;
	}
	for(int i=1;i<=qwq;++i)if(q[i].opt==2)cout<<ans[i]<<"\n";
	return 0;
}
```
