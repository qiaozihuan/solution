Shopping Plans 套题居然还有高手。

> 这种题的做法：
> - 找到最优解状态，设其为初始状态 $B$。
> - 对于其它状态，构造一种转换方案 $f(S)$，其由一种状态得出别的状态，需要满足三个条件：
> 1. 通过 $f(S)$，可以从 $B$ 到达所有状态。这保证了不漏。
> 2. 若将状态设为点，连有向边 $S\rightarrow f(S)$，对于每种状态 $S'$，$B$ 到 $S'$ 只有一条路径。这保证了不重。
> 3. 设状态 $S$ 的权值为 $v(S)$，则对于 $X\rightarrow Y$，有 $v(X)\le v(Y)$，即 $X$ 比 $Y$ 优。
>  
> 这样我们就可以通过 $f(S)$，用类似 dijk 的方法：维护一个状态集合，每次取出当前最优解 $now$，计算 $now$ 的权值，然后将 $f(now)$ 加入集合。

如果我们求的是前 $k$ 短路径，就可以从每个点出发，这相当于 $n$ 个初始状态，然后每次扩展一个儿子，做为 $f(S)$，满足上述三个条件。

可我们要求的是前 $k$ 长的路径，我们很难在保证第三条限制的情况下从一条路径变为另一条路径，所以在树上 $f(S)$ 几乎无法刻画。

不过这是一个和路径有关的问题，考虑点分治。

将点分治的过程按照 dfs 序记录下来，则每个端点 $x$ 取的另一个端点 $y$ 的范围在序列上表示为一个区间，且路径长度变为 $dep_x+dep_y$，确定 $x$ 后，长度就只和 $dep_y$ 有关，所以我们的初始状态就是区间最大值，$f(S)$ 就是找到当前值在某个区间的后继，使用主席树维护区间第 $k$ 大即可。复杂度 $O((n+m)\log ^2n)$。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define L xd[x].l
#define R xd[x].r
#define mid ((l+r)>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK y^fa&&!vis[y]
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
#define YY puts("Yes"),exit(0)
#define NN puts("No"),exit(0)
#define yy return puts("Yes"),void()
#define nn return puts("No"),void()
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=5e4+5,M=1e6+5,inf=(1LL<<30)-1,mod=1e9;
const ll llf=1e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,ll b){if(!b)return 1;int c=qp(a,b>>1LL);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
int n,m,h[N],to[N<<1],nxt[N<<1],cnt,w[N<<1],dep[N],siz[N];
inline void add_(int a,int b,int c){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,w[cnt]=c;
}
bool vis[N]; 
int g[N];
inline void dfs_rt(int x,int fa,int Sz,int &rt){
	siz[x]=1,g[x]=0;
	e(x)if(OK)dfs_rt(y,x,Sz,rt),siz[x]+=siz[y],g[x]=max(g[x],siz[y]);
	g[x]=max(g[x],Sz-siz[x]);
	if(g[x]<g[rt])rt=x;
}
struct nod{
	int l,r;
}a[M];
int Id[M],dfn[M],Time,d[M];
inline void dfs_ins(int x,int fa){
	siz[x]=1,Id[dfn[x]=++Time]=x,d[Time]=dep[x];
	e(x)if(OK)dep[y]=dep[x]+w[i],dfs_ins(y,x),siz[x]+=siz[y];
}
inline void solve(int x,int SZ){
	int rt=0;
	dfs_rt(x,0,SZ,rt),dep[rt]=0;
	int P=Time; 
	Id[dfn[rt]=++Time]=rt,d[Time]=0,a[Time]={P+1,P};
	e(rt)if(!vis[y]){
		int l=Time;
		dep[y]=dep[rt]+w[i],dfs_ins(y,rt);
		rep(i,l+1,Time)a[i]={P+1,l};
	}
	vis[rt]=1;
//	cerr<<rt<<":\n";
//	rep(i,P+1,Time)cerr<<Id[i]<<' '<<d[i]<<' '<<a[i].l<<','<<a[i].r<<"!\n";
	e(rt)if(!vis[y])solve(y,siz[y]);
}
struct seg{
	int l,r,c;
}xd[M*20];
int rt[M],tot,lsh[M],c[M],ln;
inline void modify(int x,int l,int r,int p){
	xd[x].c++;
	if(l==r)return;
	if(p<=mid)xd[++tot]=xd[L],L=tot,modify(lc,p);
	else xd[++tot]=xd[R],R=tot,modify(rc,p);
}
inline int query(int X,int x,int l,int r,int k){
	if(l==r)return c[l];
	int cr=xd[R].c-xd[xd[X].r].c;
	if(cr>=k)return query(xd[X].r,rc,k);
	return query(xd[X].l,lc,k-cr);
}
struct node{
	int x,k,d;//一边是 x，处于第 k 大， 
	bool friend operator<(node a,node b){
		return a.d<b.d;
	}
};
inline node extend(node Now){
	int x=Now.x,k=Now.k+1;
	if(k>a[x].r-a[x].l+1)return {-1,-1,-1};
	int w=c[d[x]]+query(rt[a[x].l-1],rt[a[x].r],1,ln,k);
	return {x,k,w};
}
 
inline void Main(){
	n=read(),m=read(),g[0]=n+1;
	rep(i,2,n){
		int x=read(),y=read(),w=read();
		add_(x,y,w),add_(y,x,w);
	}
	solve(1,n);
	n=Time;
	repn(i)lsh[i]=d[i];
	sort(lsh+1,lsh+n+1);
	repn(i)if(lsh[i]^lsh[i+1])c[++ln]=lsh[i];
	repn(i)d[i]=lower_bound(c+1,c+ln+1,d[i])-c;
	priority_queue<node>q;
	repn(i)xd[++tot]=xd[rt[i-1]],rt[i]=tot,modify(rt[i],1,ln,d[i]),q.push(extend({i,0,0}));
	while(m--){
		node now=q.top();q.pop();
		cout <<now.d<<"\n",q.push(extend(now));
	}
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}
```
