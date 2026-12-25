依旧来口胡了。

# 题目分析

来一个根号分治做法。

做一些初步的转化，对于每个连通块我们给它一个标号，然后设 $id_{u,i}$ 表示节点 $u$ 在第 $i$ 张图所属连通块的标号。

那么 $f(x,y)$ 就相当于 $id_x$ 和 $id_y$ 交的大小。

然后由于有 $nm\le 10^5$。考虑对这个根号分治。

---

如果 $n\le m$，这个是简单，直接枚举所有点对，然后 $O(m)$ 算交的大小即可。

时间复杂度 $O(n^2 m)$。

---

如果 $n>m$，显然不能枚举点对了。由于代价函数是一个二次函数，考虑平方的组合意义，就相当于枚举两个图，使得一个点对在这两个图上都联通。

我们直接考虑枚举是哪两个图，设为 $a,b$。那么点对 $(x,y)$ 能够产生贡献就是需要满足 $id_{x,a}=id_{y,a}\wedge id_{x,b}=id_{y,b}$。

由于我们把每一种的所有点单独拿出来，然后建出虚树，我们直接在虚树上 dfs 一遍即可统计答案了。

如果虚树直接带 $\log$ 建，那么复杂度就是 $O(nm^2\log n)$。

但是我们可以提前按照 dfs 序排序，然后用那个单调栈建虚树的办法就可以做到 $O(nm^2)$。

---

综上，总时间复杂度 $O(nm\min(n,m))=O(nm\sqrt{nm})$。

一句题外话，这个题如果不保证 $nm$ 的话，好像用另一种根号分治可以做到 $O(n\sqrt n)$，也是口胡的，不知道有没有问题。

---


upt：竟然没有假，还是放个代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=1e5+10;
const int mod=998244353;
int n,m,A,B,C,idcnt,lim;
inline int add(const int x,const int y){return x+y>=mod?x+y-mod:x+y;}
inline int sub(const int x,const int y){return x-y<0?x-y+mod:x-y;}
vector<int>G[maxn],vt[maxn];
bool vis[maxn];
void find(int u){
	vis[u]=1;
	vt[u].push_back(idcnt);
	for(int v:G[u]){
		if(vis[v])continue ;
		find(v);
	}
}
int fa[maxn];
int ans[maxn];
namespace Solve1{
	inline int calc(int x){return (1ll*A*x%mod*x%mod+1ll*B*x%mod+C)%mod;}
	int in[maxn],out[maxn],dfn[maxn],dfnid[maxn];
	inline int ask(int x,int y){
		int ans=0;
		for(int i=0;i<m;i++)ans+=vt[x][i]==vt[y][i];
		return ans;
	}
	void dfs(int u){
		ans[u]=calc(m);
		in[u]=out[u]=dfn[u]=++dfn[0];dfnid[dfn[u]]=u;
		for(int v:G[u]){
			if(v==fa[u])continue ;
			fa[v]=u;
			dfs(v);
			for(int i=in[u];i<=out[u];i++)for(int j=in[v];j<=out[v];j++)ans[u]=add(ans[u],2ll*calc(ask(dfnid[i],dfnid[j]))%mod);
			out[u]=out[v];
		}
	}
	int main(){
		dfs(1);
		int prod=1;
		for(int i=1;i<=n;i++)prod=1ll*prod*ans[i]%mod;
		cout<<prod<<'\n';

		return 0;
	}
}
namespace Solve2{
	int dfn[maxn],dfnid[maxn];
	int sz[maxn];
	void dfs(int u){
		dfn[u]=++dfn[0];dfnid[dfn[u]]=u;
		sz[u]=1;
		for(int v:G[u]){
			if(v==fa[u])continue ;
			fa[v]=u;
			dfs(v);
			sz[u]+=sz[v];
			ans[u]=sub(ans[u],1ll*sz[v]*sz[v]%mod*C%mod);
		}
		ans[u]=add(ans[u],1ll*sz[u]*sz[u]%mod*C%mod);
	}
	int st[18][maxn],Log[maxn];
	inline int get(int x,int y){return dfn[x]<dfn[y]?x:y;}
	void init_ST(){
		for(int i=2;i<=n;i++)Log[i]=Log[i>>1]+1;
		for(int i=1;i<=n;i++)st[0][dfn[i]]=fa[i];
		for(int j=1;j<=Log[n];j++)for(int i=1;i+(1<<j)-1<=n;i++)st[j][i]=get(st[j-1][i],st[j-1][i+(1<<j-1)]);
	}
	inline int LCA(int x,int y){
		if(x==y)return x;
		if(dfn[x]>dfn[y])swap(x,y);
		int l=dfn[x]+1,r=dfn[y],k=Log[r-l+1];
		return get(st[k][l],st[k][r-(1<<k)+1]);
	}
	int p[maxn],cnt;
	int stk[maxn<<1],top;
	vector<int>aux[maxn],S[maxn];
	void dfs_aux(int u,int k){
		for(int v:aux[u]){
			dfs_aux(v,k);
			sz[u]+=sz[v];
			ans[u]=sub(ans[u],1ll*sz[v]*sz[v]%mod*k%mod);
			sz[v]=0;
		}
		ans[u]=add(ans[u],1ll*sz[u]*sz[u]%mod*k%mod);
		aux[u].clear();
	}
	void build(int k){
		sort(p+1,p+cnt+1,[&](const int x,const int y){return dfn[x]<dfn[y];});
		stk[top=1]=1;
		for(int i=1;i<=cnt;i++){
			if(p[i]==1)continue ;
			int lca=LCA(p[i],stk[top]);
			if(lca!=stk[top]){
				while(dfn[lca]<dfn[stk[top-1]]){
					aux[stk[top-1]].push_back(stk[top]);
					top--;
				}
				if(dfn[lca]!=dfn[stk[top-1]]){
					aux[lca].push_back(stk[top]);
					stk[top]=lca;
				}else{
					aux[stk[top-1]].push_back(stk[top]);
					top--;
				}
			}
			stk[++top]=p[i];
		}
		for(int i=1;i<top;i++)aux[stk[i]].push_back(stk[i+1]);
		dfs_aux(1,k);
		sz[1]=0;
	}
	vector<int>pos[maxn];
	int main(){
		dfs(1);
		init_ST();
		for(int i=1;i<=n;i++){
			int u=dfnid[i];
			for(int x:vt[u]){
				pos[x].push_back(u);
			}
		}
		static int idx[maxn],tmp[maxn],len;
		memset(sz,0,sizeof(sz));
		for(int now=1;now<=idcnt;now++)for(int a=0;a<m;a++){
			len=0;
			for(int u:pos[now]){
				int k=vt[u][a];
				if(!idx[k])tmp[++len]=k,idx[k]=len;
				S[idx[k]].push_back(u);
			}
			for(int i=1;i<=len;i++){
				cnt=0;
				for(int x:S[i])p[++cnt]=x,sz[x]=1;
				build(A);
			}
			for(int i=1;i<=len;i++){
				idx[tmp[i]]=0;
				S[i].clear();
			}
		}
		for(int a=0;a<m;a++){
			len=0;
			for(int i=1;i<=n;i++){
				int u=dfnid[i],k=vt[u][a];
				if(!idx[k])tmp[++len]=k,idx[k]=len;
				S[idx[k]].push_back(u);
			}
			for(int i=1;i<=len;i++){
				cnt=0;
				for(int x:S[i])p[++cnt]=x,sz[x]=1;
				build(B);
			}
			for(int i=1;i<=len;i++){
				idx[tmp[i]]=0;
				S[i].clear();
			}
		}
		int prod=1;
		for(int i=1;i<=n;i++)prod=1ll*prod*ans[i]%mod;
		cout<<prod<<'\n';

		return 0;
	}
}
int main(){

	cin>>n>>m>>A>>B>>C;
	A%=mod,B%=mod,C%=mod;
	if(A<0)A+=mod;
	if(B<0)B+=mod;
	if(C<0)C+=mod;
	for(int i=1;i<=n;i++)vt[i].reserve(m);
	for(int x=0,k;x<m;x++){
		cin>>k;
		for(int i=1,u,v;i<=k;i++){
			cin>>u>>v;
			G[u].push_back(v),G[v].push_back(u);
		}
		for(int i=1;i<=n;i++){
			if(vis[i])continue ;
			idcnt++;
			find(i);
		}
		for(int i=1;i<=n;i++)G[i].clear(),vis[i]=0;
	}
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		G[u].push_back(v),G[v].push_back(u);
	}
	lim=3000;
	if(n<=lim)Solve1::main();
	else Solve2::main();
	
	return 0;
}
```
