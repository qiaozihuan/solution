## 题目大意

给定一个无向图，点有颜色。每个连通块的权值为其出现最多的颜色的出现次数，图的权值为每个连通块权值之和。对于每一条边，请你求出如果断开它，图的权值会是多少。

## 题目分析

首先要考虑将图按照边双缩点，则位于边双内的边断开是不会影响权值的，这个权值可以先整体计算出来，然后考虑割边。

由于边双缩点后的图是森林，所以割边被断后相当于所在连通块被分为一棵子树和其补集，分别计算就可以得到答案。

这就是树上启发式合并板子题，复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for (int i = h[x], y = to[i]; i; i = nxt[i], y = to[i])
#define E(x) for (auto y : p[x])
#define Pi pair<int, int>
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1e5+5;
using namespace std;
int T=read(),n,m,Ans,bel[N],a[N],h[N],tot,nxt[N<<1],cnt=1,to[N<<1],dfn[N],Time,low[N],s[N],tp,c[N],out[N],son[N],siz[N],Mx,ct[N],mx,Ct[N],S[N],Tp;
bool instac[N];
inline void add(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt,to[++cnt]=a,nxt[cnt]=h[b],h[b]=cnt;
} 
vector<int>q[N];
inline void tarjan(int x,int fr){
	dfn[x]=low[x]=++Time,s[++tp]=x,instac[x]=1;
	e(x)if(i==(fr^1))continue;
	else if(!dfn[y])tarjan(y,i),low[x]=min(low[x],low[y]);
	else if(instac[y])low[x]=min(low[x],dfn[y]);
	if(low[x]==dfn[x]){
		tot++;
		for(int y=s[tp--];;y=s[tp--]){
			bel[y]=tot,instac[y]=0,q[tot].pb(y);
			if(y==x)return;
		}
	}
}
vector<Pi >p[N];
#define Y y.first
inline void add(int x){
	s[++tp]=x,ct[c[a[x]]]--,c[a[x]]++,ct[c[a[x]]]++,Mx=max(Mx,c[a[x]]);
}
inline void del(int x){
	ct[c[a[x]]]--,c[a[x]]--,ct[c[a[x]]]++;
	while(!ct[Mx]&&Mx)Mx--;
}
inline void dfs(int x,int fa){
	siz[x]=q[x].size();
	for(auto y:q[x])add(y);
	E(x)if(Y^fa)dfs(Y,x),siz[x]+=siz[Y],son[x]=siz[Y]>siz[son[x]]?Y:son[x];
}
inline void clear(){
	while(tp)del(s[tp--]);
}
inline void Del(int x){
	s[++tp]=x,del(x),mx=max(mx,++Ct[a[x]]);
}
inline void Clear(){
	while(tp)add(s[tp]),tp--,Ct[a[s[tp--]]]=0;
	mx=0;
}
bool v[N];
inline void got(int x,int fa){
	for(auto y:q[x])Del(y);
	E(x)if(Y^fa)got(Y,x);
}
inline void Dfs(int x,int fa){
	v[x]=1;
	int nw=Mx;
	E(x)if(Y^fa&&Y^son[x])Dfs(Y,x),out[y.second]+=Mx+mx-nw,Clear();
	E(x)if(Y==son[x])Dfs(son[x],x),out[y.second]+=Mx+mx-nw;
	E(x)if(Y^fa&&Y^son[x])got(Y,x);
	for(auto y:q[x])Del(y);
}
inline void clear_(){
	repn(i)siz[i]=h[i]=dfn[i]=v[i]=son[i]=0,p[i].clear(),q[i].clear();
	cnt=1,Time=tp=tot=Ans=0;
}
signed main(){
	while(T--){
		n=read(),m=read();
		repn(i)a[i]=read();
		repm(i)add(read(),read());
		repn(i)if(!dfn[i])tarjan(i,0),tp=0;
		repn(x)e(x)if(bel[x]^bel[y])p[bel[x]].pb({bel[y],i/2});
		rep(i,1,tot)if(!siz[i])dfs(i,0),Ans+=Mx,clear();
		repm(i)out[i]=Ans;
		rep(i,1,tot)if(!v[i]){
			dfs(i,0),Tp=tp;
			rep(j,1,tp)S[j]=s[j];
			tp=0,Dfs(i,0),Clear();
			rep(j,1,Tp)del(S[j]);
		}
		repm(i){
			pf(out[i]);if(i^m)putchar(' ');
		}
		putchar('\n'),clear_();
	}
	return 0;
}
```
