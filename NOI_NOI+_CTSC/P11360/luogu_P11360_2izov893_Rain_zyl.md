## 题目大意

求无向图割边。

## 题目分析

~~这不是 tarjan 板子题吗。~~

我们的空间需要只和 $n$ 挂钩，因为我们的空间连存边都存不下。

考虑求出原图的生成树，然后没被非树边覆盖的树边就是割边。

容易发现非树边也只需要求出生成树。

生成树边数是 $O(n)$，所以空间存的下。

树上差分即可做到覆盖效果，复杂度 $O(n\log n+m)$。

瓶颈在读入，只需要简单的快读就可以通过。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R L|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n-1
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<ll,ll>
#define ui unsigned ll
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N=1e5+5,M=4e6+5,inf=(1LL<<31)-1,mod=998244353;
const ll llf=1e18;
int n,m,f[N],F[N];
int h[N],to[N<<1],nxt[N<<1],cnt;
inline void add_(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;
}
int son[N],dep[N],siz[N],top[N];
inline void dfs(int x,int fa){
	f[x]=fa,dep[x]=dep[fa]+1,siz[x]=1;
	e(x)if(y^fa)dfs(y,x),siz[x]+=siz[y],son[x]=siz[y]>siz[son[x]]?y:son[x];
}
inline void Dfs(int x,int low){
	top[x]=low;
	if(son[x])Dfs(son[x],low);
	e(x)if(y^f[x]&&y^son[x])Dfs(y,y);
}
inline int lca(int x,int y){
	while(top[x]^top[y])dep[top[x]]>dep[top[y]]?x=f[top[x]]:y=f[top[y]];
	return dep[x]<dep[y]?x:y;
}
inline int find(int x){
	return f[x]==x?x:f[x]=find(f[x]);
}
inline int Find(int x){
	return F[x]==x?x:F[x]=Find(F[x]);
}
struct node{
	int x,y;
}b[N];
int tp,c[N];
inline void dfs_(int x){
	e(x)if(y^f[x]){
		dfs_(y),c[x]+=c[y];
		if(!c[y])cout <<x<<' '<<y<<'\n';
	}
}
inline void Main(){
	n=read(),m=read();
	repn(i)f[i]=F[i]=i;
	while(m--){
		int x=read(),y=read();
		if(find(x)!=find(y)){
			f[find(x)]=find(y);
			add_(x,y),add_(y,x);
		}else if(Find(x)!=Find(y)){
			F[Find(x)]=Find(y);
			b[++tp]={x,y};
		}
	}
	repn(x)if(!dep[x])dfs(x,0),Dfs(x,x);
	rep(i,1,tp){
		int x=b[i].x,y=b[i].y,la=lca(x,y);
		c[x]++,c[y]++,c[lca(x,y)]-=2;
	}
	repn(x)if(!f[x])dfs_(x);
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}	
```
