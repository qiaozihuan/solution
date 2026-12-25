## 题目大意

给出长度为 $n$ 的序列 $A$，要求支持两个操作：单点修改，查询一个区间有多少个子区间的个数的 $\gcd$ 大于 $1$。

## 题目分析

考虑查询整个序列的方法。显然，我们可以采用分治的方法。一段区间的前/后缀 $\gcd$ 总是单调不增的，所以我们可以使用双指针记录每个左区间的点作为左端点时，右区间的点能作为右端点的个数。这样一次查询的复杂度为 $O(n\log n)$。使用线段树维护即可做到 $O(qn\log n)$ 的复杂度。

复杂度的瓶颈在于每次使用双指针需要 $O(len)$ 的复杂度。这时可以发现，一段区间的前后缀 $\gcd$ 的变化次数是 $O(\log V)$ 的，$V$ 表示值域。因为每次取 $\gcd$，要么不变，要么至少会缩小一半。所以我们把相同的段放在一起处理。

查询的线段树节点有 $O(\log n)$ 个，每次上传的复杂度为 $O(\log V)$，所以总复杂度 $O(q\log n\log V)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1LL)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1e5+5,M=2e6+5,inf=(1LL<<31)-1;
const ll llf=1e18,mod=1e9+7;
const ui base=13331;
using namespace std;
int n=read(),m=read(),a[N];
struct seg{
	ll w;
	vector<Pi >pr,su;
}xd[N<<2];
inline int gcd(int a,int b){
	return b?gcd(b,a%b):a;
}
inline seg get(seg a,seg b,int l,int Mid,int r){
	seg c;
	c.w=a.w+b.w;
	c.pr=a.pr,c.su=b.su;
	int siz=a.pr.size(),now=a.pr[siz-1].second;
	for(auto X:b.pr){
		int nw=gcd(now,X.second);
		if(nw^now)c.pr.pb({X.first,nw});
		now=nw;
	}
	siz=b.su.size(),now=b.su[siz-1].second;
	for(auto X:a.su){
		int nw=gcd(now,X.second);
		if(nw^now)c.su.pb({X.first,nw});
		now=nw;
	}
	int lsiz=a.su.size(),rsiz=b.pr.size();
	int Rr=rsiz-1;
	rep(Ll,0,lsiz-1){
		while(Rr>=0&&gcd(b.pr[Rr].second,a.su[Ll].second)==1)Rr--;
		if(Rr<0)break;
		ll w;
		if(Rr<rsiz-1)w=b.pr[Rr+1].first-Mid-1;
		else w=r-Mid;
		if(Ll<lsiz-1)w=w*(a.su[Ll].first-a.su[Ll+1].first);
		else w=w*(a.su[Ll].first-l+1);
		c.w+=w;
	}
	return c;
}
inline void build(int x,int l,int r){
	if(l==r){
		xd[x].pr.pb({l,a[l]}),xd[x].su.pb({l,a[l]});
		xd[x].w=a[l]>1;
		return;
	}
	build(lc),build(rc),xd[x]=get(xd[L],xd[R],l,mid,r);
}
inline void modify(int x,int l,int r,int p,int w){
	if(l==r)return xd[x].pr[0].second=xd[x].su[0].second=w,xd[x].w=w>1,void();
	if(p<=mid)modify(lc,p,w);
	else modify(rc,p,w);
	xd[x]=get(xd[L],xd[R],l,mid,r);
}
inline seg query(int x,int l,int r,int Ll,int Rr){
	if(OK)return xd[x];
	if(Rr<=mid)return query(lc,Ll,Rr);
	if(Ll>mid)return query(rc,Ll,Rr);
	return get(query(lc,Ll,Rr),query(rc,Ll,Rr),max(l,Ll),mid,min(Rr,r));
}
int main(){
	rep(i,1,n)a[i]=read();
	build(Root);
	for(int i=1,opt,l,r;i<=m;i++){
		opt=read(),l=read(),r=read();
		if(opt==1)modify(Root,l,r);
		else pf(query(Root,l,r).w),putchar('\n');
	}
	return 0;
}
```
