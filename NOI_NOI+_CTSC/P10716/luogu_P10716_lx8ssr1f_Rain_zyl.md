## 题目大意

题目描述已经很形式化了。

## 题目分析

查询 $(i,k)$ 的意思是对于前缀 $i$，有多少个它的 border 满足可以在前缀 $i$ 中不相交地出现 $k$ 次，且第一次是以前缀出现，第 $k$ 次是以后缀出现。

考虑一个简单的贪心，对于每一个前缀 $j$，每次尽量往前找它出现的位置，设在这样贪心的前提下前缀 $j$ 第 $t$ 次出现的位置的结尾为 $p_{j,t}$，则前缀 $j$ 对查询 $(i,k)$ 贡献 $1$ 当且仅当：

- 前缀 $j$ 是前缀 $i$ 的 border。
- $p_{j,t}\le i$。

先讲讲怎么求 $p_{j,t}$。建立失配树（fail 树），显然前缀 $j$ 在整个串中出现位置的结尾的集合就是 $j$ 在失配树上的子树，每次 lower_bound 即可，子树内 lower_bound 可以在 dfn 序上主席树二分，单次 $O(\log n)$。而总次数是调和级数 $O(n\ln n)$，所以可以 $O(n\log n\ln n)$ 求出所有的 $p_{j,t}$。

然后我们现在可以 $O(1)$ 判断 $j$ 对询问 $(i,k)$ 是否产生贡献了。

然后就是失配树的模板了，前缀 $i$ 的 border 的集合就是失配树上 $i$ 到根上的路径，第一个条件具有可二分性，故离线下来直接在失配树上 dfs 加二分即可。总复杂度 $O(n\log n\ln n)$ 。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L xd[x].l
#define R xd[x].r
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n+1
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=2e5+5,M=4e6+5,inf=(1LL<<31)-1,mod=1e9+7;
const ll llf=1e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,int b){if(!b)return 1;int c=qp(a,b>>1);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
int h[N],to[N<<1],nxt[N<<1],cnt,n,m,p[N];
string s;
inline void add_(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;	
}
inline void build_fail(){
	p[1]=0;
	for(int j=2;j<=n;){
		int now=p[j-1];
		while(now&&s[now+1]!=s[j])now=p[now];
		while(s[now+1]==s[j])p[j]=++now,j++;
		if(now==0)p[j++]=0;
	}
	repn(i)add_(p[i],i);
}
int out[N],dfn[N],Id[N],Time,siz[N];
vector<Pi>q[N];
vector<int>pp[N];
inline void dfs(int x){
	dfn[x]=++Time,Id[Time]=x,siz[x]=1;
	e(x)dfs(y),siz[x]+=siz[y];
}
struct seg{
	int l,r,w;
}xd[M];
int tot,root[N];
inline void modify(int x,int l,int r,int p){
	xd[x].w++;
	if(l==r)return;
	p<=mid?(xd[++tot]=xd[L],L=tot,modify(lc,p)):(xd[++tot]=xd[R],R=tot,modify(rc,p));
}
inline int query(int X,int x,int l,int r,int Ll,int Rr){//查询总和 
	if(Ll>Rr)return 0;
	if(OK)return xd[x].w-xd[X].w;
	if(Rr<=mid)return query(xd[X].l,lc,Ll,Rr);
	if(Ll>mid)return query(xd[X].r,rc,Ll,Rr);
	return query(xd[X].l,lc,Ll,Rr)+query(xd[X].r,rc,Ll,Rr);
}
inline int getk(int X,int x,int l,int r,int k){//第 k 大 
	if(k<=0)return n+1;
	if(l==r)return xd[x].w?l:n+1;
	int rw=xd[R].w-xd[xd[X].r].w;
	if(rw>=k)return getk(xd[X].r,rc,k);
	return getk(xd[X].l,lc,k-rw);
}
inline void solve(int x){
	pp[x].pb(x);
	int nw=x+x,l=dfn[x],r=dfn[x]+siz[x]-1;
	while(nw<=n){
		int w=query(root[l-1],root[r],1,n,nw,n);
		if(!w)break;
		nw=getk(root[l-1],root[r],1,n,w);
		if(nw!=n+1)pp[x].pb(nw),nw+=x;
	}
}
int st[N],tp;
inline int get(int x,int k){
	if((int)pp[x].size()<k)return n+1;
	return pp[x][k-1];
}
inline void Dfs(int x){
	for(auto y:q[x]){
		int l=1,r=tp,ans=0;
		while(l<=r)if(get(st[mid],y.first)<=x)ans=mid,l=mid+1;
		else r=mid-1;
		out[y.second]=ans;
	}
	if(x)st[++tp]=x;
	e(x)Dfs(y);
	if(x)tp--;
} 
inline void Main(){
	n=read(),cin>>s,s='#'+s,build_fail();
	m=read();
	dfs(0);
	rep(i,1,n+1)xd[++tot]=xd[root[i-1]],root[i]=tot,modify(tot,1,n,Id[i]);
	repn(i)solve(i);
	repm(i){
		int x=read(),k=read();
		if(k==1)out[i]=1;
		else q[x].pb({k,i});
	}
	Dfs(0);
	repm(i)cout <<out[i]<<'\n';
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}	
```
