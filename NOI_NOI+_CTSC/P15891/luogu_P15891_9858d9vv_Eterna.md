对 $b$ 建立树上前缀和，以下 $b$ 均指原来 $b$ 的树上前缀和数组。

枚举路径的第一条边 $(x,h)$，其中 $x$ 是 $h$ 的父亲。  

那么对于一条路径 $(x,y)$ 满足 $y \in \mathrm{subtree}(x)$，贡献是 $z_y(z_y+b_y-b_x)+z_h^2$。

整理一下，是 $-b_xz_y+\big(z_h^2+z_y(z_y+b_y)\big)$。

欧欧，是一次函数。

呃呃，还有 $\mathrm{dep}(y)-\mathrm{dep}(x)\le k$ 的限制。

整理，就是 $\mathrm{dep}(y)\le k+\mathrm{dep}(x)$。

按 $\mathrm{dep}(y)$ 排序依次插入，用树套李超树维护 dfn 序即可。

时间复杂度 $\mathcal{O}\big(n \log^2 n\big)$，空间复杂度 $\mathcal{O}\big(n \log n\big)$。

```cpp
#include<bits/stdc++.h>
#define vector basic_string
#define int long long
#define rd read()
#define gc getchar()
using namespace std;
inline int read(){
	register int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return ss*x;
}
const int N=300005,inf=1e16;
int n,k,c,cnt,tot,ans,W[N],rt[N<<2],b[N],z[N],w[N];
int dfn[N],dep[N],dr[N],rv[N],fa[N];vector<int> v[N],up[N<<1];
struct query{
	int l,r,x,pl;
};vector<query> q[N<<1];
inline int f(int i,int x){
	return -W[x]*z[i]+b[i];
}
struct node{
	int ls,rs,h;
}t[N<<4];
inline void U(int &id,int l,int r,int h){
	int mid=l+r>>1;if(!id)id=++tot;
	if(f(h,mid)>f(t[id].h,mid))swap(t[id].h,h);
	if(f(h,l)>f(t[id].h,l))U(t[id].ls,l,mid,h);
	if(f(h,r)>f(t[id].h,r))U(t[id].rs,mid+1,r,h);
}
inline int Q(int id,int l,int r,int x){
	if(!id)return -inf;
	int mid=l+r>>1,res=f(t[id].h,x);if(l==r)return res;
	return max(x<=mid?Q(t[id].ls,l,mid,x):Q(t[id].rs,mid+1,r,x),res);
}
inline void U(int id,int l,int r,int x,int h){
	U(rt[id],1,c,h);if(l==r)return;int mid=l+r>>1;
	x<=mid?U(id<<1,l,mid,x,h):U(id<<1|1,mid+1,r,x,h);
}
inline int Q(int id,int l,int r,int x,int y,int X){
	if(x<=l&&y>=r)return Q(rt[id],1,c,X);int mid=l+r>>1,res=-inf;
	if(x<=mid)res=Q(id<<1,l,mid,x,y,X);
	if(y>mid)res=max(res,Q(id<<1|1,mid+1,r,x,y,X));
	return res;
}
inline void dfs(int x){
	rv[dfn[x]=++cnt]=x;
	for(int i:v[x])dep[i]=dep[x]+1,w[i]+=w[x],dfs(i);
	dr[x]=cnt,b[x]=z[x]*(z[x]+w[x]);
}
inline void Dfs(int x){
	up[dep[x]]+=x;
	for(int i:v[x])
		q[k+dep[x]].push_back({dfn[i],dr[i],w[x],z[i]*z[i]}),Dfs(i);
}
signed main(){
	n=rd,k=rd,b[0]=-inf;
	for(int i=2;i<=n;++i)v[fa[i]=rd]+=i;
	for(int i=2;i<=n;++i)z[i]=rd;
	for(int i=2;i<=n;++i)w[i]=rd;
	dfs(1);for(int i=1;i<=n;++i)W[i]=w[i];
	sort(W+1,W+n+1),c=unique(W+1,W+n+1)-W-1;
	for(int i=1;i<=n;++i)w[i]=lower_bound(W+1,W+c+1,w[i])-W;
	Dfs(1);
	for(int i=1;i<=n<<1;++i){
		//for(auto [l,r,x,pl]:q[i])for(int j=l;j<=r;++j)if(dep[rv[j]]<=i)ans=max(ans,f(rv[j],x)+pl);
		for(int j:up[i])U(1,1,n,dfn[j],j);
		for(auto [l,r,x,pl]:q[i])ans=max(ans,Q(1,1,n,l,r,x)+pl);
	}
	cout<<ans<<'\n';return 0;
}
```
