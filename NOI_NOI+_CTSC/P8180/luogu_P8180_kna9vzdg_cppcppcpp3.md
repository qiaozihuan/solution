[题目传送门](https://www.luogu.com.cn/problem/P8180)

先考虑 $l_i,r_i$ 没有重排的情况。令 $l_i,r_i$ 分别 $+1,-1$，意义变成 $[l_i,r_i]$ 表示包含位置 $i$ 且 $a_i$ 为区间最大值的极大区间。显然区间两两之间只有**包含和不交**两种关系，套路地考虑**按区间包含关系建树**，限制即父亲节点的值大于儿子节点的值。比较典的树形 dp，记 $f_u$ 表示 $u$ 子树的答案：

$$f_u=\binom{sz(u)-1}{sz(v_1),sz(v_2),\cdots,sz(v_k)}\prod_{i=1}^kf_{v_i}$$

边界是叶子节点的 $f$ 值为 $1$，最终答案就是根节点的答案。其中 $sz$ 表示子树大小，$v_{1\sim k}$ 是 $u$ 的所有儿子。式子的意义是把 $sz(u)$ 个不同的数分配到子树 $u$ 的每个点上，最大的数必须给 $u$，剩下的数分配 $sz(v_i)$ 个给子树 $v_i$。预处理组合数，这部分的时间复杂度为 $O(n)$。

现在考虑怎么建树。自己场上的 naive 做法是对区间按照长度从大到小排序，最大的区间一定是 $[1,n]$。线段树维护接下来对于左端点为 $i$ 的区间，包含它的最短区间编号。每次对区间 $[l_i,r_i]$ 单点查它的父亲、区间覆盖 $[l_i,r_i]$ 为 $i$，时间复杂度 $O(n\log n)$，由于区间要么互相包含要么不交，这样做是对的。

当然加以思考可以发现，建树过程中一个父亲区间，它的所有儿子区间的并恰好比父亲区间缺少一个点，且这个点的 $a_i$ 就是区间最大值，所以实质上我们就是在对排列建笛卡尔树，可以 $O(n)$ 做。（这也说明上述转移中 $k=2$）

最后来考虑 $l_i,r_i$ 重排的情况。这实际上是吓人的，对于存在排列方案的 $\{l_i\},\{r_i\}$，只有**唯一**的 $l_i,r_i$ 的匹配方式。具体来说就是，维护一个栈，从左往右扫一遍，把遇到的 $l$ push 进去，对于一个 $r$ 就取出栈顶和它配对。这满足区间要么包含要么不交的性质，感性证明唯一性，考虑交换两个区间的右端点：

- 两个区间存在包含关系，那么交换 $r$ 后相交。
- 不交的两个区间存在 $l_1\le r_1\le l_2\le r_2$，无法交换 $r$。

证毕。同时上面已经给出了还原出 $\{(l_i,r_i)\}$ 的方法，还原出来后建树 dp 即可。

至于实现上的细节，我自己写 dfs 导致在这里 MLE 了，但是建树时得到每个点的父亲相当于知道了拓扑序，所以直接按照拓扑序逆序 dp 即可，甚至不用显式建树。

```cpp
#include<bits/stdc++.h>
#define FIO(file) freopen(file".in","r",stdin),freopen(file".out","w",stdout)
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=1e6+5;
const int mod=998244353;

static char buf[1000000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
inline int wrd(){int x=0,f=1;char c=getchar();while(c<'0' || c>'9'){if(c=='-') f=-1;c=getchar();}while(c>='0' && c<='9') {x=(x<<3)+(x<<1)+c-48;c=getchar();}return x*f;}
inline void write(int x){static char buf[20];static int len=-1;if(x<0)putchar('-'),x=-x;do buf[++len]=x%10,x/=10;while(x);while(len>=0)putchar(buf[len--]+48);}

int n,f[N],sz[N],dp[N];
struct node{int l,r;}a[N];

int qpw(int a,int b){
	int as=1;
	while(b){
		if(b&1) as=1ll*as*a%mod;
		a=1ll*a*a%mod,b>>=1;
	}
	return as;
}
int fac[N],inv[N];
void init(int n){
	fac[0]=1; for(int i=1;i<=n;++i) fac[i]=1ll*fac[i-1]*i%mod;
	inv[n]=qpw(fac[n],mod-2); for(int i=n;i;--i) inv[i-1]=1ll*inv[i]*i%mod;
}
int C(int n,int m){
	if(n<m || m<0) return 0;
	return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;
}

struct SGT{
	#define ls (t<<1)
	#define rs (t<<1|1)
	#define md ((l+r)>>1) 
	int lz[N<<2];
	void mdf(int t,int k){lz[t]=k;}
	void pd(int t){if(lz[t])mdf(ls,lz[t]),mdf(rs,lz[t]),lz[t]=0;}
	void upd(int l,int r,int t,int x,int y,int k){
		if(l>y || r<x) return;
		if(l>=x&&r<=y){mdf(t,k);return;}
		pd(t),upd(l,md,ls,x,y,k),upd(md+1,r,rs,x,y,k);
	}
	int qry(int l,int r,int t,int x){
		if(l==r) return lz[t];
		pd(t); return x<=md?qry(l,md,ls,x):qry(md+1,r,rs,x);
	}
}T;

int st[N],tp;
pii d[N<<1];

signed main(){
	n=wrd(),init(n);
	for(int i=1;i<=n;++i) d[i]={wrd()+1,i};
	for(int i=1;i<=n;++i) d[n+i]={wrd()-1,n+i};
	sort(d+1,d+2*n+1);
	for(int i=1,c=0;i<=2*n;++i){
		if(d[i].se<=n) st[++tp]=d[i].fi;
		else a[++c]={st[tp],d[i].fi},--tp;
	}
	sort(a+1,a+n+1,[&](node x,node y){return x.r-x.l>y.r-y.l;});
	T.upd(1,n,1,1,n,1);
	
	for(int i=2;i<=n;++i){
		int l=a[i].l,r=a[i].r;
		f[i]=T.qry(1,n,1,l);
		T.upd(1,n,1,l,r,i);
	}
	for(int i=1;i<=n;++i) dp[i]=1;
	for(int u=n;u;--u){
		int v=f[u];
		++sz[u],sz[v]+=sz[u];
		dp[v]=1ll*dp[v]*dp[u]%mod;
		dp[v]=1ll*dp[v]*C(sz[v],sz[u])%mod;
	}
	write(dp[1]);
	return 0;
}
```
