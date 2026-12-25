见到第 $k$ 小自然想到二分答案转判定，现在问题就成了查询距离一个点不超过 $mid$ 的点的数量，考虑点分树，每个点用树状数组维护一下它的子树内到它的距离为 $w$ 的点的数量即可，每次跳父亲查前缀和。用 st 表预处理出任意两点的距离，时间复杂度 $\mathcal{O}(n\log^3n)$，有一说一这题 $n^2$ 都能冲过去吧。

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define pii std::pair<int,int>
#define eb emplace_back
#define pb push_back
typedef long long ll;
typedef unsigned long long ull;
std::mt19937 myrand(std::chrono::high_resolution_clock::now().time_since_epoch().count());
inline int R(int n){return myrand()%n+1;}
inline int read(){char ch=getchar();int x=0,f=1;for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
const int N=1.5e4+10,mod=998244353,inf=1e9;
inline void Min(int &x,int y){if(x>y)x=y;}
inline void Max(int &x,int y){if(x<y)x=y;}
int n,k,sum[N],dfn[N],dn,st[20][N],fa[N],size[N],rt;
struct EDGE{int v,w;};
std::vector<EDGE> e[N];
bool vis[N];
inline int get(int x,int y){return dfn[x]<dfn[y]?x:y;}
inline void dfs(int x,int fa){st[0][dfn[x]=++dn]=fa;for(auto v:e[x])if(v.v!=fa)sum[v.v]=sum[x]+v.w,dfs(v.v,x);}
inline void init(){for(int i=1;i<=std::__lg(n);++i)for(int j=1;j+(1<<i)-1<=n;++j)st[i][j]=get(st[i-1][j],st[i-1][j+(1<<i-1)]);}
inline int dis(int u,int v){
	if(u==v)return 0;int res=sum[u]+sum[v];
	if((u=dfn[u])>(v=dfn[v]))std::swap(u,v);
	int d=std::__lg(v-u++);return res-2*sum[get(st[d][u],st[d][v-(1<<d)+1])];
}
inline void findrt(int x,int fa,int tot){
	size[x]=1;int mx=0;for(auto it:e[x]){
		int v=it.v;
		if(v==fa||vis[v])continue;
		findrt(v,x,tot);Max(mx,size[v]);size[x]+=size[v];
	}Max(mx,tot-size[x]);if(mx<=tot/2)rt=x;
}
struct BIT{
	int *c,len;
	inline void add(int p){for(p;p<=len;p|=p+1)c[p]++;}
	inline int query(int p){if(p<0)return 0;Min(p,len);int res=0;for(;~p;p=(p&(p+1))-1)res+=c[p];return res;}
}t[N],tfa[N];
inline void found(int x){
	t[x].c=new int[(size[x]-1)*10+1];memset(t[x].c,0,sizeof(int)*((size[x]-1)*10+1));t[x].len=(size[x]-1)*10;
	tfa[x].c=new int[size[x]*10+1];memset(tfa[x].c,0,sizeof(int)*(size[x]*10+1));tfa[x].len=size[x]*10;
	vis[x]=1;for(auto it:e[x]){
		int v=it.v;if(vis[v])continue;
		findrt(v,x,size[v]);findrt(rt,x,size[v]);fa[rt]=x;found(rt);
	}
}
inline int check(int x,int mid){
	int res=t[x].query(mid),zc=fa[x],la=x;
	while(zc){
		res+=t[zc].query(mid-dis(zc,x))-tfa[la].query(mid-dis(zc,x));
		zc=fa[zc];la=fa[la];
	}
	return res;
}
signed main(){
    // freopen("in.in","r",stdin);freopen("out.out","w",stdout);
    std::ios::sync_with_stdio(false);std::cin.tie(0);std::cout.tie(0);
    n=read(),k=read()+1;for(int i=1;i<n;++i){int u=read(),v=read(),w=read();e[u].pb({v,w});e[v].pb({u,w});}
    dfs(1,0);init();findrt(1,0,n);findrt(rt,0,n);found(rt);
    for(int i=1;i<=n;++i){
    	int zc=i;while(zc){
    		t[zc].add(dis(zc,i));if(fa[zc])tfa[zc].add(dis(fa[zc],i));zc=fa[zc];
    	}
    }
    for(int x=1;x<=n;++x){
    	int l=0,r=n*10,res=0;
    	while(l<=r){
    		int mid=l+r>>1,zc=check(x,mid);
    		if(zc>=k)res=mid,r=mid-1;
    		else l=mid+1;
    	}
    	std::cout<<res<<'\n';
    }

}
```
