本做法为在线。至于为什么我要写在线做法，因为我在做的时候没意识到可以离线。

本做法时间复杂度为 $O((n+q \log n) \pi(\sqrt V)+(n+q) \log^2 n)=O((n+q)(\sqrt V+\log^2 n))$，其中 $V$ 为 $a$ 的范围。常数较大。

---

首先先用 dfn 序将操作转化为序列上区间与一个数取 $\gcd$、查询区间 $\operatorname{lcm}$。

对所有素因子分开考虑。考虑根号分治。

对于满足 $p \le \sqrt V$ 的每个素数 $p$，建一棵线段树维护 $p$ 在序列每项中的指数，操作变为区间与一个数取 $\min$、查询区间 $\max$。

考虑到序列中每个数至多包含一个满足 $p>\sqrt V$ 的素因子 $p$，因此这类素因子可以将操作转化为删除区间中所有非 $p_0$ 的素数、查询区间包含的不同素数的乘积。

删除的时候直接线段树维护区间包含的素因子种类数与包含的种类数为 $1$ 时具体包含的数，因为总共至多有效修改 $n$ 次，因此这部分复杂度为 $O(n \log^2 n)$。

然后只需维护单点改为 $1$、查询区间不同的数的乘积，我选择用二维树状数组维护每个区间 $[l,r]$ 的不同的数乘积。每次把一个数的贡献删掉的时候影响到的是满足 $[l,r] \subseteq [L_i,R_i]$ 的所有区间 $[l,r]$，其中 $L_i=\max\{j<i|P_j=P_i\},R_i=\min\{j>i|P_j=P_i\}$，$P_i$ 表示被改为 $1$ 的点原本的数。$[L_i,R_i]$ 可以通过链表维护。

最后一个问题，二维树状数组怎么存？由于实际有值的点并不多，直接用哈希表即可。

不过 unordered_map 和取模耗时太大，我因此被卡常了，所以我选择手写哈希表并使用 Barrett Reduction 优化取模。然后就过了。记得减少函数调用并使用无符号变量。

:::info[[AC 记录](https://www.luogu.com.cn/record/281008148)]
AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define re register
typedef unsigned ui;
typedef unsigned long long ll;
typedef unsigned char uc;
const ui mod=998244353,R=998244351;
const __uint128_t Z=1240117247410444680ull;
inline ll w(ll a,ll b){return !b?1:b==1?a:b&1?w(a*a%mod,b>>1)*a%mod:w(a*a%mod,b>>1);}
char buf[4000009],*p1=buf;
char obuf[1000009],*p3=obuf;
#define gc (*p1++)
#define pc(x) (*p3++=(x))
inline ui rd(){re ui x=0;re char c=gc;while(c<47||c>58) c=gc;while(c>47&&c<58) x=(x<<3)+(x<<1)+(c^48),c=gc;return x;}
inline void ot(ui x){if(x>9) ot(x/10u),pc((x%10)^48);else pc(x^48);}
ui n,q,op,u,v,l,A[100009],a[100009],dfn[100009],_r[100009],F[100009],G[100009];
ui c,p[69];
uc d[100009],s[69][400009],lzy[69][400009];//无懒标记时 lzy=30
vector<ui> b[100009];
bool vst[100009],vst2[1009];
ui g[400009];//0 种：g=1；1 种：g 为这种；>=2 种：g=-1
ui W[100009],_L[100009],_R[100009];
namespace hsh{
	ui f[20000009],X[20000009],Y[20000009];
	const int m=20000003;
	inline void ins(ui x,ui y,ui k){ui e=(((x&0x7fffu)<<17)^(x>>15)^((y&0x3ffu)<<12)^((y>>10)<<5))%m;while(X[e]&&(X[e]!=x||Y[e]!=y)) ++e,e==m&&(e=0);f[e]=k,X[e]=x,Y[e]=y;}
	inline ui gt(ui x,ui y){ui e=(((x&0x7fffu)<<17)^(x>>15)^((y&0x3ffu)<<12)^((y>>10)<<5))%m;while(X[e]&&(X[e]!=x||Y[e]!=y)) ++e,e==m&&(e=0);if(!X[e]) return -1;else return f[e];}
};
inline void dfs(ui x){
	vst[x]=1,++l,dfn[x]=l;
	for(ui &i:b[x]) if(!vst[i]) dfs(i);
	_r[x]=l;
}
inline void build(ui i,ui p,ui l,ui r){
	lzy[i][p]=30;
	if(l==r){s[i][p]=d[l];return;}
	ui mid=(l+r)>>1;
	build(i,p<<1,l,mid),build(i,p<<1|1,mid+1,r);
	s[i][p]=max(s[i][p<<1],s[i][p<<1|1]);
}
inline void pushdown(re ui i,re ui p,re ui l,re ui r){
	if(l==r||lzy[i][p]==30) return;
	lzy[i][p<<1]=min(lzy[i][p<<1],lzy[i][p]),lzy[i][p<<1|1]=min(lzy[i][p<<1|1],lzy[i][p]);
	s[i][p<<1]=min(s[i][p<<1],lzy[i][p]),s[i][p<<1|1]=min(s[i][p<<1|1],lzy[i][p]);
	lzy[i][p]=30;
}
inline void upd(re ui i,re ui p,re ui l,re ui r,re ui u,re ui v,re uc x){
	if(v<l||r<u) return;
	if(u<=l&&r<=v){s[i][p]=min(s[i][p],x),lzy[i][p]=min(lzy[i][p],x);return;}
	pushdown(i,p,l,r);
	ui mid=(l+r)>>1;
	upd(i,p<<1,l,mid,u,v,x),upd(i,p<<1|1,mid+1,r,u,v,x);
	s[i][p]=max(s[i][p<<1],s[i][p<<1|1]);
}
inline ui gs(ui i,ui p,ui l,ui r,ui u,ui v){
	if(v<l||r<u) return 0;
	if(u<=l&&r<=v) return s[i][p];
	pushdown(i,p,l,r);
	ui mid=(l+r)>>1;
	return max(gs(i,p<<1,l,mid,u,v),gs(i,p<<1|1,mid+1,r,u,v));
}
inline void pushup2(ui p){
	if(g[p<<1]==-1||g[p<<1|1]==-1) g[p]=-1;
	else if(g[p<<1]==1) g[p]=g[p<<1|1];
	else if(g[p<<1|1]==1) g[p]=g[p<<1];
	else if(g[p<<1]==g[p<<1|1]) g[p]=g[p<<1];
	else g[p]=-1;
}
inline void build2(ui p,ui l,ui r){
	if(l==r){g[p]=a[l];return;}
	ui mid=(l+r)>>1;
	build2(p<<1,l,mid),build2(p<<1|1,mid+1,r);
	pushup2(p);
}
inline void upd5(re ui,re ui,re ui);
inline void upd2(re ui p,re ui l,re ui r,re ui u,re ui v,re ui x){
	if(v<l||r<u) return;
	if(g[p]==1||g[p]==x) return;
	if(l==r){upd5(l+1,_R[l],F[a[l]]),upd5(_L[l]+1,_R[l],a[l]),upd5(l+1,l,a[l]),upd5(_L[l]+1,l,F[a[l]]),a[l]=1,_R[_L[l]]=_R[l],_L[_R[l]]=_L[l];g[p]=1;return;}
	re ui mid=(l+r)>>1;
	upd2(p<<1,l,mid,u,v,x),upd2(p<<1|1,mid+1,r,u,v,x);
	pushup2(p); 
}
inline void upd4(re ui l1,re ui r1,re ui l2,re ui r2,re ui x){
	upd5(r1+1,r2+1,x),upd5(l1,r2+1,F[x]),upd5(r1+1,l2,F[x]),upd5(l1,l2,x);
}
inline void upd5(re ui x,re ui y,re ui k){re ll _;for(;x<=n;x+=(x&-x)) for(re ui i=y;i<=n;i+=(i&-i)){re ui it=hsh::gt(x,i);if(it!=-1) _=it*(ll)k,_-=((_*Z)>>90)*mod,hsh::ins(x,i,_);else hsh::ins(x,i,k);}}
inline ui gs5(re ui x,re ui y){re ll r=1;for(;x;x^=(x&-x)) for(re ui i=y;i;i^=(i&-i)){re ui it=hsh::gt(x,i);if(it!=-1) r=r*(ll)it,r-=((r*Z)>>90)*mod;}return r;}
int main(){
	F[0]=1;
	for(ui i=1;i<=100000;++i) F[i]=F[i-1]*(ll)i%mod;
	G[100000]=w(F[100000],R);
	for(ui i=100000;i;--i) G[i-1]=G[i]*(ll)i%mod;
	for(ui i=100000;i;--i) F[i]=F[i-1]*(ll)G[i]%mod;
	fread(buf,1,4000000,stdin);
	n=rd(),q=rd();
	for(ui i=1;i<=n;++i) A[i]=rd();
	for(ui i=1;i<n;++i) u=rd(),v=rd(),b[u].push_back(v),b[v].push_back(u);
	dfs(1);
	for(ui i=1;i<=n;++i) a[dfn[i]]=A[i];
	for(ui i=2;i<=316;++i){
		if(!vst2[i]) ++c,p[c]=i;
		for(ui j=1;j<=c;++j){
			if(i*p[j]>316) break;
			vst2[i*p[j]]=1;
			if(!(i%p[j])) break;
		}
	}
	for(ui i=1;i<=c;++i){
		for(ui j=1;j<=n;++j){d[j]=0;while(!(a[j]%p[i])) a[j]/=p[i],++d[j];}
		build(i,1,1,n);
	}
	build2(1,1,n);
	for(re ui i=1;i<=n;++i) if(a[i]>1) _L[i]=W[a[i]],_R[W[a[i]]]=i,upd4(W[a[i]]+1,i,i,n,a[i]),W[a[i]]=i;
	for(re ui i=317;i<=100000;++i) if(W[i]) _R[W[i]]=n+1;
	while(q--){
		re ui op=rd(),u=rd();
		re ui l=dfn[u],r=_r[u];
		if(op==1){
			re ui v=rd();
			for(re ui i=1;i<=c;++i){re ui e=0;while(!(v%p[i])) v/=p[i],++e;upd(i,1,1,n,l,r,e);}
			upd2(1,1,n,l,r,v);
		}
		else{
			re ll ans=1;
			for(re ui i=1;i<=c;++i) ans=ans*w(p[i],gs(i,1,1,n,l,r)),ans-=((ans*Z)>>90)*mod;
			ans=ans*(ll)gs5(l,r),ans-=((ans*Z)>>90)*mod;
			ot(ans),pc('\n');
		}
	}
	fwrite(obuf,1,p3-obuf,stdout);
	return 0;
}
```
:::
