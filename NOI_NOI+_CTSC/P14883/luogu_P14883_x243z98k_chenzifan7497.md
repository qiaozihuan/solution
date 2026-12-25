比较简单。

称车间为点，传送带为边。

考虑边双，不难发现对于一个边双，总是存在一种定向方式使得任意两个点都存在一条路径。

>  考虑 tarjan 求边双时的 dfs 生成树，考虑非桥的那些边：对树边，将其方向定为父 $\to$ 子，对非树边（返祖边），定向为后代 $\to$ 祖先。由一个边双内无桥，任意一个子树内都存在至少一条返祖边，所以这样构造出的图是强连通的，即任意两点可达。

从而我们对原图进行边双缩点，这样形成了一个桥树，对于不在同一边双的任务 $x\to y$，我们将它拆成 $x\to \operatorname{lca}(x,y)\to y$，利用树上差分，将边的方向下放到子节点，进行 dfs，只要一个非根节点既要向上，又要向下，必然无解，否则根据差分值的累计决定朝向即可。

采用 dfn 序求 lca，复杂度 $O(n\log n+m+k)$

:::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> pii;
#define gc getchar
#define pb emplace_back
inline int re(){
	int x=0,f=1; char c=gc();
	for(;!isdigit(c);c=gc())if(c=='-')f=-1;
	for( ;isdigit(c);c=gc())x=x*10+(c-48);
	return x*f;
}
constexpr int N = 1e4+3,M = 1e5+3,K = 15;

namespace solve{
	int n,m,k,dfn[N],low[N],tim,stk[N],top,blg[N];
	int cnt,ecc,hd[N],tot=1; pii ans[M<<1];
	struct Star{int v,ls;}e[M<<1]; bool vis[M<<1];
	inline void add(int x,int y){e[++tot]={y,hd[x]};hd[x]=tot;}

	void tarjan(int u,int pr){
		dfn[u]=low[u]=++tim; stk[++top]=u;
		for(int i=hd[u];i;i=e[i].ls){
			int v=e[i].v;
			if((i^1)==pr)continue;
//			cerr<<":"<<u<<"->"<<v<<'\n';
			if(!dfn[v]){
				tarjan(v,i),low[u]=min(low[u],low[v]);
				if(!vis[i]&&low[v]<=dfn[u])vis[i]=vis[i^1]=1,ans[++cnt]={u,v};//not bridge
			}
			else{
				if(!vis[i])vis[i]=vis[i^1]=1,ans[++cnt]={u,v};
				low[u]=min(low[u],dfn[v]);
			}
		}
		if(dfn[u]==low[u]){
			ecc++;
			do blg[stk[top]]=ecc;
			while(stk[top--]!=u);
		}
	} 
	
	int st[K][N],up[N],down[N];
	int hd_[N],tot_=1; pii vrt[N<<1]; Star g[N<<1];
	
	inline void add_(int x,int y,int xx,int yy){
		g[++tot_]={y,hd_[x]}; hd_[x]=tot_; vrt[tot_]={xx,yy};
	}
	inline int get(int x,int y){return dfn[x]<dfn[y]?x:y;}
	void dfs0(int u,int fa){
		dfn[u]=++tim; st[0][tim]=fa;
		for(int i=hd_[u];i;i=g[i].ls)if(g[i].v!=fa)dfs0(g[i].v,u);
	}
	inline int lca(int x,int y){
		if(x==y)return x; x=dfn[x]; y=dfn[y]; if(x>y)swap(x,y);
		int k=__lg(y-x); return get(st[k][x+1],st[k][y-(1<<k)+1]);
	}
	
	bool ok=1;
	void dfs(int u,int fa){
		for(int i=hd_[u];i;i=g[i].ls){
			int v=g[i].v;
			if(v==fa)continue;
			dfs(v,u); up[u]+=up[v]; down[u]+=down[v];
			if(up[v]&&down[v])ok=0;
			else{
				if(up[v])ans[++cnt]=vrt[i^1];
				else ans[++cnt]=vrt[i];
			}
		}
	}

	void sol(){
		n=re(); m=re();
		for(int i=1;i<=m;i++){
			int x=re(),y=re();
			add(x,y); add(y,x);
		}
		tarjan(1,0);
		for(int u=1;u<=n;u++)
			for(int i=hd[u];i;i=e[i].ls){
				int v=e[i].v;
				if(u>v||blg[u]==blg[v])continue;
				add_(blg[u],blg[v],u,v);
				add_(blg[v],blg[u],v,u);
			}
		tim=0;
		dfs0(1,0);
		for(int k=1;k<K;k++)
			for(int i=1;i+(1<<k)-1<=ecc;i++)st[k][i]=get(st[k-1][i],st[k-1][i+(1<<(k-1))]);
		k=re();
		for(int i=1;i<=k;i++){
			int a=re(),b=re();
			int x=blg[a],y=blg[b],z=lca(x,y);
			if(x==y)continue;
			up[x]++; up[z]--; down[y]++; down[z]--;
		}
		dfs(1,0);
		if(!ok){puts("No");return;}
		puts("Yes");
		for(int i=1;i<=cnt;i++)cout<<ans[i].first<<' '<<ans[i].second<<'\n';
	}
}//O(n\log n+m+k)

int main(){
	clock_t startt,endt; int T=1;
	startt=clock(); while(T--)solve::sol(); endt=clock();
	cerr<<"use_time:"<<(double)(endt-startt)/CLOCKS_PER_SEC<<" s"<<endl;
}

```
