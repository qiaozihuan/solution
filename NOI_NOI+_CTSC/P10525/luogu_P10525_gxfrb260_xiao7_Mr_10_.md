这个题的唯一难点在于卡常。

把问题离线，按权值建分层图。按照 $d$ 排序后套路的转化问题，把删除改成加入。

计入答案是平凡的，从点 $x$ 遍历某层的每一个点，遇到遍历过的不管。

由于每个点只会被遍历一次，所以时间复杂度为 $O(nd_i)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,mod=998244353;
struct edge{
	int u,v,w;
}a[N<<1];
struct ques{
	int x,k;
}wt[N<<1];
int n,m,q,vis[101][N],pw[N],f[N],ans;
inline int read() {
  int x = 0, w = 1;
  char ch = 0;
  while (ch < '0' || ch > '9') {  
    if (ch == '-') w = -1;        
    ch = getchar();              
  }
  while (ch >= '0' && ch <= '9') {  
    x = (x<<3) +(x<<1)+(ch^48); 
    ch = getchar();  
  }
  return x * w;
}
struct Edge{
	int tot,head[N<<1];
	struct line{
		int u,v,nxt;
	}ed[N<<1];
	inline void add(int u,int v){
		ed[++tot].v=v;
		ed[tot].nxt=head[u];
		head[u]=tot;
	}
}g[103];
inline void dfs(int u,int dep){
	vis[dep][u]=1;
	if(u!=1&&dep>f[u]){
		ans=(ans-1ll*pw[u]*f[u]%mod+mod)%mod;
		ans=(ans+1ll*pw[u]*dep%mod)%mod;
		f[u]=dep;
	}
	for(register int i = g[dep].head[u];i;i=g[dep].ed[i].nxt){
		int v=g[dep].ed[i].v;
		if(vis[dep][v])continue;
		dfs(v,dep);
	}return;
}int ans1[N<<1];
signed main(){
	n=read(),m=read(),q=read();pw[0]=1;
	for(register int i = 1;i <= n;i++)pw[i]=pw[i-1]*2ll%mod;
	for(register int i = 1;i <= m;i++)a[i].u=read(),a[i].v=read(),a[i].w=read();//cin >> a[i].u >> a[i].v >> a[i].w;
	for(register int i = 1;i <= q;i++)wt[i].x=read(),wt[i].k=read(),a[wt[i].x].w-=wt[i].k;
	for(register int i = 1;i <= m;i++)
		for(int j = 1;j <= a[i].w;j++)
			g[j].add(a[i].u,a[i].v);
	for(register int i = 1;i <= 100;i++)dfs(1,i);
	for(register int i = q;i >= 1;i--){
		int id=wt[i].x;ans1[i]=ans;
		for(register int j = a[id].w+1;j <= a[id].w+wt[i].k;j++){
			g[j].add(a[id].u,a[id].v);
			if(vis[j][a[id].u])dfs(a[id].u,j);
		}a[id].w+=wt[i].k;
	}for(register int i = 1;i <= q;i++)printf("%d\n",ans1[i]);//cout << ans1[i] << "\n";
	return 0;
}//卡常快读h的OIwiki 
```
