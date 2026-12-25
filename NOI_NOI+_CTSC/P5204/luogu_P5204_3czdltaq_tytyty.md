### $\text{Solution}$

提供一个 $O(n\log n)$，但是推广性更强的做法。

滑动窗口的限制相当于 $\forall i\in [1,n-k+1],\min\limits_{j=i}^{i+k-1} a_x=c_i$ 且 $\forall i\in[1,n], a_i\in[1,10^9]$。

这样本题就转化为了 [[ABC262Ex] Max Limited Sequence](https://www.luogu.com.cn/problem/AT_abc262_h) 的弱化版（因为本题不存在区间包含）。

------------


先通过区间覆盖得到每个点的最严格限制，也就是最大限制。每个限制 $x$ 是独立的，不妨从小到大分别处理。

根据离散化后的坐标，我们可以得到新的区间。

考虑 dp 求解，我们只关心一个位置是 $=x$ 还是 $<x$，并不关心具体数值，设 $f_{i,j}$ 表示前 $i$ 位，上一个填 $x$ 的位置是 $j$ 的方案数。

第 $i$ 位填 $x$：$f_{i,j}\to f_{i+1,i+1}$。

第 $i$ 为不填 $x$：$f_{i,j}\times (10^9-x) \to f_{i+1,j}$。

对于右端点为 $i$ 的区间，如果上一次填 $x$ 的位置 $<l$ 是不合法的：$f_{i,j}=0,j<l$。


发现转移可线段树优化，支持单点修改，区间乘，区间赋值，查询全局和。

### $\text{Code}$
                                  
```cpp
#include<bits/stdc++.h>
#define ll long long
#define mid ((l+r)>>1)
#define debug cout<<"debug"<<endl;
using namespace std;
const int N=1e5+5;
const int T=N<<2;
const int mod=1e9+7;
const int inf=1e9;
int n,m=inf,k,c[N],tot;
int b1[N];
vector<int> p[N];
int pp[N];
ll ans=1;
struct query {
	int l,r,v;
	bool friend operator < (const query &x,const query &y) {
		if(x.v==y.v) {
			if(x.r==y.r) return x.l>y.l;
			else return x.r<y.r;
		}
		else return x.v<y.v;
	}
}x[N];
vector<query> y[N];
inline int read() {
	int x=0,f=0;char ch=getchar();
	while(!isdigit(ch)) {if(ch=='-') f=1; ch=getchar();}
	while(isdigit(ch)) {x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return f?-x:x;
}
inline void inc(ll &x,int y) {x+=y-mod;x+=(x>>63)&mod;}

struct SGT1 {
	int a[T],tset[T];
	inline void pushset(int rt,int v) {
		tset[rt]=max(tset[rt],v);
		a[rt]=max(a[rt],v);
	}
	inline void pushdown(int rt) {
		if(tset[rt]!=0) {
			pushset(rt<<1,tset[rt]);
			pushset(rt<<1|1,tset[rt]);
			tset[rt]=0;
		}
	}
	inline void sett(int rt,int l,int r,int L,int R,int v) {
		if(L<=l&&R>=r) {
			pushset(rt,v);
			return ;
		}
		pushdown(rt);
		if(L<=mid) sett(rt<<1,l,mid,L,R,v);
		if(R>mid) sett(rt<<1|1,mid+1,r,L,R,v);
		a[rt]=min(a[rt<<1],a[rt<<1|1]);
	}
	inline int ask(int rt,int l,int r,int p) {
		if(l==r) return a[rt];
		pushdown(rt);
		if(p<=mid) return ask(rt<<1,l,mid,p);
		else return ask(rt<<1|1,mid+1,r,p);
	}
}tr1;

struct SGT2 {
	ll sum[T],tmul[T];
	inline void clear(int n) {
		for(int i=1;i<=(n+1)*4;i++) sum[i]=0,tmul[i]=1;
	}
	inline void pushmul(int rt,int v) {
		tmul[rt]=1LL*tmul[rt]*v%mod;
		sum[rt]=1LL*sum[rt]*v%mod;
	}
	inline void pushdown(int rt) {
		if(tmul[rt]!=1) {
			pushmul(rt<<1,tmul[rt]);
			pushmul(rt<<1|1,tmul[rt]);
			tmul[rt]=1;
		}
	}
	inline void mul(int rt,int l,int r,int L,int R,int v) {
		if(L<=l&&R>=r) {
			pushmul(rt,v);
			return ;
		}
		pushdown(rt);
		if(L<=mid) mul(rt<<1,l,mid,L,R,v);
		if(R>mid) mul(rt<<1|1,mid+1,r,L,R,v);
		sum[rt]=(sum[rt<<1]+sum[rt<<1|1])%mod;
	}
	inline void update(int rt,int l,int r,int p,int v) {
		if(l==r) {
			sum[rt]=v;
			return ;
		}
		pushdown(rt);
		if(p<=mid) update(rt<<1,l,mid,p,v);
		else update(rt<<1|1,mid+1,r,p,v);
		sum[rt]=(sum[rt<<1]+sum[rt<<1|1])%mod;
	}
}tr2;

inline ll solve(int t) {
	int siz=p[t].size();
	if(!siz) return 1;
	for(int i=0;i<siz;i++) pp[i]=-1;
	for(int i=0;i<y[t].size();i++) pp[y[t][i].r]=y[t][i].l;
	tr2.clear(siz);
	tr2.update(1,0,siz,0,1);
	for(int i=1;i<=siz;i++) {
		ll f;
		f=tr2.sum[1];
		tr2.mul(1,0,siz,0,i-1,inf-c[t]);
		if(pp[i-1]>=0) tr2.mul(1,0,siz,0,pp[i-1],0);
		tr2.update(1,0,siz,i,f);
	}
	return tr2.sum[1];
}

int main()
{
	n=read(),k=read();
	for(int i=1;i+k-1<=n;i++) {
		x[i].l=i,x[i].r=i+k-1,x[i].v=read();
		c[++tot]=x[i].v;
		tr1.sett(1,1,n,x[i].l,x[i].r,x[i].v);
	}
	sort(c+1,c+tot+1),tot=unique(c+1,c+tot+1)-c-1;
	for(int i=1;i<=n;i++) {
		b1[i]=lower_bound(c+1,c+tot+1,tr1.ask(1,1,n,i))-c;
	}
	for(int i=1;i<=n;i++) p[b1[i]].push_back(i);
	for(int i=1;i+k-1<=n;i++) {
		int z=x[i].v;
		z=lower_bound(c+1,c+tot+1,z)-c;
		x[i].l=lower_bound(p[z].begin(),p[z].end(),x[i].l)-p[z].begin();
		x[i].r=upper_bound(p[z].begin(),p[z].end(),x[i].r)-p[z].begin()-1;
		y[z].push_back(x[i]);
	}
	for(int i=1;i<=tot;i++) {
		if(p[i].size()) ans=ans*solve(i)%mod;
	}
	printf("%lld",ans);
	return 0;
}
                                  
```
