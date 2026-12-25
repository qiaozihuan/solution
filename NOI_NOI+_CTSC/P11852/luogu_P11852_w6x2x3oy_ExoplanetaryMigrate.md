首先先求出原图的 MST 这样就是一条瓶颈路。最开始，MST 上的每一条边都是割边。

考虑离线按边权从小到大加非树边，每条非树边覆盖的的树边都不会是割边了。这样每条树边被覆盖的边权就是让它首次被覆盖的边的边权。对于询问点对，答案就是树上路径被覆盖的边权的最大值，无解就是路径上有没被覆盖的边。

考虑怎么加速这个过程：将非树边按边权升序排序，然后肯定可以硬上数据结构，但是没必要，可以求 LCA 之后用并查集优化暴力跳，覆盖完一个点到父亲的边时就直接压缩路径，因为每个点到父亲的边最多被覆盖一次，这样均摊复杂度是对的。

然后最后直接暴力 DFS 预处理一遍就行了。可以用倍增或者数据结构优化到单次询问 polylog 但是在本题数据范围内表现更劣。

认为 $m$ 规模远大于 $n$，时间复杂度 $O(m \log m + n^2+q)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define fr for
//#define int long long
using namespace std;
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);ch=getchar();
	}
	return f?-x:x;
} 
const int N=1007;
 vector<int>G[N];
 namespace hld{
   int f[N],s[N],d[N],hson[N],top[N];
   void dfs1(int u,int fa){
     f[u]=fa;s[u]=1;d[u]=d[fa]+1;
     fr(auto v:G[u]){
       if(v==fa)continue;
       dfs1(v,u);
       s[u]+=s[v];
       if(!hson[u]||s[v]>s[hson[u]])hson[u]=v;
     }
   }
   void dfs2(int u,int t){
     top[u]=t;
     if(hson[u])dfs2(hson[u],t);
     fr(auto v:G[u]){
       if(v==f[u]||v==hson[u])continue;
       dfs2(v,v);
     }
   }
   int lca(int x,int y){
     while(top[x]!=top[y]){
       if(d[top[x]]<d[top[y]])swap(x,y);
       x=f[top[x]];
     }
     return d[x]>d[y]?y:x;
   }
 }
int fa[N];
using hld::lca;
struct node{
  int u,v,w;
}e[N*N];

bool cmp(node _,node __){
  return _.w<__.w;
}
int dsu(int u){
  return fa[u]==u?u:fa[u]=dsu(fa[u]);
}

node other[N*N];int tot;

int col[N],ans[N][N];

void color(int u,int t,int c){
  u=dsu(u);
  while(hld::d[u]>hld::d[t]){
    col[u]=c;
    fa[u]=dsu(hld::f[u]);
    u=dsu(u);
  }
}

void dfs(int s,int u,int f,int mx){
  ans[s][u]=mx;
  fr(auto v:G[u]){
    if(v==f)continue;
    int w;
    if(hld::f[v]==u)w=col[v];
    else w=col[u];
    dfs(s,v,u,max(mx,w));
  }
}
signed main(){
  int n=read(),m=read();
	fr(int i=1;i<=m;i++){
	  e[i].u=read(),e[i].v=read(),e[i].w=read();
  }
  sort(e+1,e+1+m,cmp);
  iota(fa,fa+N,0);
  fr(int i=1;i<=m;i++){
    int u=e[i].u,v=e[i].v,w=e[i].w;
    if(dsu(u)!=dsu(v)){
      fa[dsu(u)]=dsu(v);
      G[u].push_back(v);
      G[v].push_back(u);
    }
    else other[++tot]=e[i];
  }memset(col,0x3f,sizeof col);
  hld::dfs1(1,0);
  hld::dfs2(1,1);
  iota(fa,fa+N,0);
  fr(int i=1;i<=tot;i++){
    int u=other[i].u,v=other[i].v,w=other[i].w;
    int l=lca(u,v);
    color(u,l,w);color(v,l,w);
  }
  
  
  
  
  
  fr(int i=1;i<=n;i++)dfs(i,i,0,0) ;
  
  int q=read();
  while(q--){
    int u=read(),v=read();
    printf("%d\n",ans[u][v]==0x3f3f3f3f?-1:ans[u][v]);
  }
	return 0;
}
```
:::
