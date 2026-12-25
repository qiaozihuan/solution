# Solution

AH 题欸。如果这题做不出来是不是进不了省队。

很明显，这道题应该是比较严的 $O(n \log n)$ 或类似的解法，而且不同颜色之间的贡献是独立的。因此我们考虑对于每个颜色分别统计答案。

然后考虑把同一种颜色的点（包括钥匙和箱子）的虚树建出来。

每条路径必然有经过的第一个钥匙和最后一个钥匙，我们枚举第一个钥匙。以这个钥匙为根先 DFS 一遍这个虚树。

然后考虑用类似栈的操作，每次箱子和最近的钥匙匹配。然后我们就可以知道哪些箱子是可以和当前的钥匙匹配的。这样可以给答案加一。

其实你发现这个东西就是把所有按顺序经过两个点的路径给加上一个权值。反正最多只有 $2$ 个二维数点的矩形。所以你一共大概是 $10n$ 个修改。

当今 $O(n \log n)$ 大抵能过 $5\times 10^6$ 了吧。我用树状数组。而且感觉跑不满。

好像卡输入输出。但是并不卡常。

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10,MAXM=1e6+10;
int n,m,ans[MAXM],t[MAXN],c[MAXN],tr[MAXN];
vector<pair<int,int>> upd[MAXN],qr[MAXN],ky[MAXN];
void update(int pos,int v) {
	while(pos<=n) tr[pos]+=v,pos+=pos&(-pos);
	return ;
}
int query(int pos) {
	int ans=0;
	while(pos) ans+=tr[pos],pos-=pos&(-pos);
	return ans;	
}
namespace TREE {
	vector<int> G[MAXN],T[MAXN];
	int tot,fa[MAXN][21],dep[MAXN],sze[MAXN],dfn[MAXN];
	void dfs(int u,int f) {
		dfn[u]=++tot,dep[u]=dep[f]+1,sze[u]=1,fa[u][0]=f;
		ffor(i,1,19) fa[u][i]=fa[fa[u][i-1]][i-1];
		for(auto v:G[u]) if(v!=f) dfs(v,u),sze[u]+=sze[v];
	}
	int lca(int u,int v) {
		if(dep[u]<dep[v]) swap(u,v);
		int dt=dep[u]-dep[v],id=0;
		while(dt) {
			if(dt&1) u=fa[u][id];
			id++,dt>>=1;
		}
		if(u==v) return u;
		roff(i,19,0) if(fa[u][i]!=fa[v][i]) u=fa[u][i],v=fa[v][i];
		return fa[u][0];
	}
	int lsh[MAXN],cnt;
	void build_vir(vector<int> vc) {
		sort(vc.begin(),vc.end(),[](int A,int B) {return dfn[A]<dfn[B];});
		cnt=0; for(auto id:vc) lsh[++cnt]=id;
		ffor(i,0,(int)vc.size()-2) lsh[++cnt]=lca(vc[i],vc[i+1]);	
		sort(lsh+1,lsh+cnt+1),cnt=unique(lsh+1,lsh+cnt+1)-lsh-1;
		sort(lsh+1,lsh+cnt+1,[](int A,int B) {return dfn[A]<dfn[B];});
		ffor(i,1,cnt) T[lsh[i]].clear();
		ffor(i,1,cnt-1) {
			int x=lsh[i],y=lsh[i+1],pos=lca(x,y);
			if(pos!=y) T[pos].push_back(y),T[y].push_back(pos);
		}
		return ;
	}
	void add_single_rec(int l1,int r1,int l2,int r2) {
		if(l1>r1||l2>r2) return ;
		upd[l1].push_back({l2,1}),upd[l1].push_back({r2+1,-1}),upd[r1+1].push_back({l2,-1}),upd[r1+1].push_back({r2+1,1});
		return ;
	}
	int jmp(int u,int dt) {
		int id=0;
		while(dt) {
			if(dt&1) u=fa[u][id];
			dt>>=1,id++;
		}
		return u;
	}
	void add_rec(int u,int v) {
		int t=lca(u,v);
		if(t==u) {
			int t=jmp(v,dep[v]-dep[u]-1);
			int X=dfn[t]-1,Y=dfn[t]+sze[t];
			add_single_rec(1,X,dfn[v],dfn[v]+sze[v]-1),add_single_rec(Y,n,dfn[v],dfn[v]+sze[v]-1);
		}
		else if(t==v) {
			int t=jmp(u,dep[u]-dep[v]-1);
			int X=dfn[t]-1,Y=dfn[t]+sze[t];
			add_single_rec(dfn[u],dfn[u]+sze[u]-1,1,X),add_single_rec(dfn[u],dfn[u]+sze[u]-1,Y,n);	
		}
		else add_single_rec(dfn[u],dfn[u]+sze[u]-1,dfn[v],dfn[v]+sze[v]-1);	
		return ;
	}
	void DFS(int u,int f,int cnt,int col,int ori) {
		if(t[u]==1&&c[u]==col) cnt++;
		if(t[u]==2&&c[u]==col&&cnt) cnt--;
		if(cnt==0) return add_rec(ori,u),void();
		for(auto v:T[u]) if(v!=f) DFS(v,u,cnt,col,ori);
		return ;
	}
	void add_qr(int u) {return DFS(u,0,0,c[u],u),void();}
}using namespace TREE;
int read() {
	int s=0;char ch=getchar();	
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') s=(s<<1)+(s<<3)+(ch^48),ch=getchar();
	return s;
}
signed main() {
	n=read(),m=read();
	ffor(i,1,n) t[i]=read(),c[i]=read(),ky[c[i]].push_back({t[i],i});
	ffor(i,1,n-1) {int u=read(),v=read();G[u].push_back(v),G[v].push_back(u);}
	dfs(1,0);
	ffor(i,1,n) if(ky[i].size()) {
		vector<int> pos;
		for(auto pr:ky[i]) pos.push_back(pr.second);
		build_vir(pos);
		for(auto pr:ky[i]) if(pr.first==1) add_qr(pr.second);
	}
	ffor(i,1,m) {
		int x=read(),y=read();
		qr[dfn[x]].push_back({dfn[y],i});	
	}
	ffor(i,1,n) {
		for(auto pr:upd[i]) update(pr.first,pr.second);	
		for(auto pr:qr[i]) ans[pr.second]=query(pr.first);
	}
	ffor(i,1,m) printf("%d\n",ans[i]);
	return 0;
}
```
