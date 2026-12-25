## 前言
感觉还好的题。

实现可能有点问题。
## 思路分析
发现，是一个博弈是否必败的判断。

而且给很多个区间还带修判断，感觉看着就很 DS。

进行条件的充要转换。

假设我们当前的区间是 $[l,r]$。

1. 若 $\max\limits_{i=l}^r a_i>w1$，显然是不行的，因为最大值这个点肯定不能染红啊。
2. 若 $\sum\limits_{i=l}^r a_i\le w2$，显然是可以的，因为此时 yy 无法操作。
3. 若 $\sum\limits_{i=l}^r a_i\le w1$，显然是可以的，因为 youyou 一步就可以获胜了。
4. 若 $c2>r-l+1$，显然是不可以的，因为不管 youyou 怎么操作，yy 都可以让区间立刻回到初始状态。
5. 设 yy 最远能操作的左端点为 $ll$，最远能操作的右端点为 $rr$，那么若 $\sum\limits_{i=ll}^{rr} a_i\le w1$，就是 youyou 胜，否则就是 yy 胜。

    这个稍微要考虑一下，因为 yy 的最大能操作的就是 $ll,rr$，所以 youyou 先用一些步数把这个区间外的都操作掉，最后一步操作这里就赢了。

    而如果 youyou 不能一步操作掉这个区间，那他只要给左/右边的染红了，右/左边就还是蓝色的，此时 yy 可以直接给左/右边重新染蓝，youyou 永远也无法获胜。

接着来实现上述的分讨。

$1,2,3,4$ 是平凡的，唯一的难点就是 $5$ 里的分讨，我们要处理出最左 $ll$ 和最右 $rr$。

考虑对于每个点 $i$ 维护 $[i,i+c2-1]$ 这个区间的和。

那就是找到最左的 $i$ 满足这个值比 $w2$ 大，右边同理。

这样就是一个线段树上二分的过程，可以 $\log n$ 解决。

有了这个区间 $[ll,rr]$ 后判断下能不能一步解决就行了，这也是平凡的。

最后考虑下单点改怎么解决。

单点改，对于我们维护的区间而言，就是一个区间改，差分一下改就行了。
## 代码
记得判一下初始区间合法性。
```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=3e5+10,V=1e5,INF=0x3f3f3f3f3f3f3f,mod=998244353;
struct BIT//binary_indexed_tree
{
    int c[N],n;BIT(){memset(c,0,sizeof c);}
    void modify(int x,int v){for(;x<=n;x+=x&-x) c[x]+=v;}
    int query(int x){int res=0;for(;x;x-=x&-x) res+=c[x];return res;}
    void mdf(int l,int r,int v){modify(l,v),modify(r+1,-v);}
    int qry(int l,int r){return query(r)-query(l-1);}
}tt;
int n,m,q,c1,c2,w1,w2,a[N],b[N],mx[N<<2],t[N<<2],lz[N<<2];
namespace Fast_IO
{
	static char buf[1000000],*paa=buf,*pd=buf,ot[10000000];int length=0;
	#define getchar() (paa==pd)&&(paa=(pd=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*pd++
	inline int read()
	{
		char c(getchar());int x=0,t=1;
		while(!isdigit(c)){if(c=='-') t=-1;c=getchar();}
		while(isdigit(c)) x=(x<<1)+(x<<3)+(c^48),c=getchar();
		return x*t;
	}
	inline void flush(){fwrite(ot,1,length,stdout);length=0;}
	inline void put(char c){ot[length++]=c;}
	inline void put(string s){for(char c:s) put(c);}
	inline void print(int x)
	{
		if(x<0) put('-'),x=-x;
		if(x>9) print(x/10);
		put(x%10+'0');
	}
	inline bool chk(char c){return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'||c=='<'&&c=='>');}
	inline bool ck(char c){return c!=' '&&c!='\n'&&c!='\r'&&c!=EOF;}
	inline void rd(char s[],int&n)
	{
		s[n]=getchar();
		while(chk(s[n])) s[n]=getchar();
		while(ck(s[n])) s[++n]=getchar();n--;
	}
}
using namespace Fast_IO;
inline void build(int p,int l,int r)
{
	if(l==r) return t[p]=a[l],void();
	build(ls,l,mid);build(rs,mid+1,r);t[p]=max(t[ls],t[rs]);
}
inline void modify(int p,int l,int r,int x,int w)
{
	if(l==r) return t[p]+=w,void();
	(mid>=x)?(modify(ls,l,mid,x,w)):(modify(rs,mid+1,r,x,w));
	t[p]=max(t[ls],t[rs]);
}
inline int query(int p,int l,int r,int s,int e)
{
	if(l>=s&&r<=e) return t[p];int res=0;
	if(mid>=s) res=query(ls,l,mid,s,e);
	if(mid<e) res=max(res,query(rs,mid+1,r,s,e));
	return res;
}
inline void bld(int p,int l,int r)
{
	if(l==r) return mx[p]=b[l+c2-1]-b[l-1],void();
	bld(ls,l,mid);bld(rs,mid+1,r);mx[p]=max(mx[ls],mx[rs]);
}
inline void pushson(int p,int w){mx[p]+=w;lz[p]+=w;}
inline void pushdown(int p){pushson(ls,lz[p]);pushson(rs,lz[p]);lz[p]=0;}
inline void modify(int p,int l,int r,int s,int e,int w)
{
	if(l>=s&&r<=e) return pushson(p,w);pushdown(p);
	if(mid>=s) modify(ls,l,mid,s,e,w);
	if(mid<e) modify(rs,mid+1,r,s,e,w);
	mx[p]=max(mx[ls],mx[rs]);
}
inline int getl(int p,int l,int r,int s,int e)
{
	if(l>e||r<s||mx[p]<=w2) return INF;if(l==r) return l;
	int w=0;pushdown(p);w=getl(ls,l,mid,s,e);
	if(w==INF) return getl(rs,mid+1,r,s,e);return w;
}
inline int getr(int p,int l,int r,int s,int e)
{
	if(l>e||r<s||mx[p]<=w2) return INF;if(l==r) return l;
	int w=0;pushdown(p);w=getr(rs,mid+1,r,s,e);
	if(w==INF) return getr(ls,l,mid,s,e);return w;
}
signed main()
{
	tt.n=n=read(),q=read(),c1=read(),c2=read(),w1=read(),w2=read();
	for(int i=1;i<=n;i++) b[i]=b[i-1]+(a[i]=read()),tt.modify(i,a[i]);
	build(1,1,n);bld(1,1,m=max(1ll,n-c2+1));
	for(int i=1,op,l,r;i<=q;i++)
	{
		op=read(),l=read(),r=read();
		if(op==1)
		{
			tt.modify(l,r);modify(1,1,n,l,r);
			modify(1,1,m,max(1ll,l-c2+1),min(m,l),r);continue;
		}if(query(1,1,n,l,r)>w1){put("tetris\n");continue;}
		int w=tt.qry(l,r),len=r-l+1;
		if(w<=w2){put("cont\n");continue;}
		if(w<=w1&&len<=c1){put("cont\n");continue;}
		if(len<=c2){put("tetris\n");continue;}
		int L=getl(1,1,m,l,r-c2+1),R=getr(1,1,m,l,r-c2+1);
		if(L==INF||R==INF){put("cont\n");continue;}
		put((tt.qry(L,R+c2-1)>w1||R+c2-L>c1)?"tetris\n":"cont\n");
	}
	genshin:;flush();return 0;
}
```
