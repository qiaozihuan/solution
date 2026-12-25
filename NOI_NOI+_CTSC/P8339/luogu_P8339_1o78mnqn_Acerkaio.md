## 题解：P8339 [AHOI2022] 钥匙

考虑让钥匙和宝箱配对，发现这就是个括号匹配类物，但是直接做肯定会爆，大概是 $O(n^2)$ 的，我们考虑建出虚树，那么再去做就是 $O(n)$ 级别的，建树过程是 $O(n \log n)$ 的。

要去配对，因为考虑每次题目只给定一段路径，配对后就可以直接计算贡献。你考虑怎么才会发生贡献。

1. 二者无祖先关系

![](https://cdn.luogu.com.cn/upload/image_hosting/0ooum3pe.png)

可以发现 $s_i$ 在钥匙的子树，$e_i$ 在宝箱的子树的时候会产生贡献。

2. 钥匙是宝箱的祖先

![](https://cdn.luogu.com.cn/upload/image_hosting/cotaivny.png)

图丑轻喷，红色是钥匙，蓝色是宝箱，则 $s_i$ 在绿色处，$e_i$ 在黄色处才有贡献。

即：$s_i$ 在钥匙在 钥匙到宝箱的路径上的儿子 的子树 之外的点，$e_i$ 在宝箱的子树。

同义来说，那个点也可表述成钥匙到宝箱的路径上除钥匙外离钥匙最近的点。怎么怎么找到这个点呢，考虑我们是让宝箱树剖跳链，在跳到同一个重链时分类讨论，若直接跳到了钥匙则是前一轮跳链时宝箱的 `top` 节点，否则则是钥匙的重儿子。

代码如下：

```cpp
int fd(int x,int y){
  if(dep[x]>dep[y])swap(x,y);
  int las;
  while(top[x]!=top[y])las=top[y],y=fa[top[y]];
  if(x==y)return las;
  else return hs[x];
}
```

3. 宝箱是钥匙的祖先

与 2 大致类似。

容易知道一个点的子树的 `dfs` 序在数轴上是连续的，所以每次考虑一个点是不是在一个子树内显然是容易的。

现在我们的问题就是判断两个点分别是不是在两个节点的子树内。我们将数轴扩展成平面，`x` 轴考虑钥匙，`y` 轴考虑宝箱，则这就是一个二位数点问题，每找到一对配对就会把一个矩形或者一个大矩形减一个小矩形内的二位点对贡献加一，树状数组统计之。

```
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=5e5+10,M=1e6+10;
vector<int>e[N],xv[N];
vector<int>jb;
void add(int x,int y){
	e[x].pb(y),e[y].pb(x);
}
void XDD(int x,int y){
	// cout<<x<<' '<<y<<'\n';
	jb.pb(x);jb.pb(y);
	xv[x].pb(y),xv[y].pb(x);
}
int n,m,fa[N],dfn[N],hs[N],sz[N],dep[N],top[N],nod,col[N],nd[N],ans[M];
vector<int>bx[N],ky[N];
vector<pair<int,int>>q[N];
namespace LCA{
	void pdfs1(int x,int F){
		fa[x]=F,dep[x]=dep[F]+1,sz[x]=1;
		for(auto to:e[x]){
			if(to==F)continue;pdfs1(to,x);
			sz[x]+=sz[to];if(sz[hs[x]]<sz[to])hs[x]=to;
		}
	}
	void pdfs2(int x,int T){
		top[x]=T,dfn[x]=++nod;if(hs[x])pdfs2(hs[x],T);
		for(auto to:e[x]){if(to==fa[x]||to==hs[x])continue;pdfs2(to,to);}
	}
	int LCA(int x,int y){
		while(top[x]!=top[y])if(dep[top[x]]>dep[top[y]])x=fa[top[x]];else y=fa[top[y]];
		return dep[x]<dep[y]?x:y;
	}
	int fd(int x,int y){
		if(dep[x]>dep[y])swap(x,y);
		int las;
		while(top[x]!=top[y])las=top[y],y=fa[top[y]];
		if(x==y)return las;
		else return hs[x];
	}
}
namespace VirtualTree{
	int key[N],m,a[N],len;
	vector<int>fin;
	void clear(){
		key[1]=1,m=1,len=0;
		// for(int i=0;i<=::n;i++)xv[i].clear();
		while(!jb.empty()){
			xv[jb.back()].clear();
			jb.pop_back();
		}
	}
	bool cmp(int x,int y){return dfn[x]<dfn[y];}
	void ins(int x){
		key[++m]=x;
	}
	void Build(){
		sort(key+1,key+m+1,cmp);
		for(int i=1;i<m;i++){
			a[++len]=key[i];
			a[++len]=LCA::LCA(key[i],key[i+1]);
		}
		a[++len]=key[m];
		sort(a+1,a+len+1,cmp);
		len=unique(a+1,a+len+1)-a-1;
		for(int i=1;i<len;i++){
			int lc=LCA::LCA(a[i],a[i+1]);
			XDD(lc,a[i+1]);
		}
	}
	void dfs(int x,int fa,int now,int o){
		if(now<0)return ;
		for(auto to:xv[x]){
			if(to==fa)continue;
			if(!now&&col[to]==o&&nd[to]==2){
				fin.pb(to);
				continue;
			}
			int f=now;
			if(col[to]==o&&nd[to]==2)f--;
			if(col[to]==o&&nd[to]==1)f++;
			dfs(to,x,f,o);
		}
	}
}
struct BIT{
	int c[N];
	int lowbit(int x){return (x&(-x));}
	void clear(){for(int i=1;i<=::n;i++)c[i]=0;}
	void add(int x,int val){
		for(int i=x;i<N;i+=lowbit(i))c[i]+=val;
	}
	int qry(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))res+=c[i];
		return res;
	}
}c;
vector<pair<int,int>>raw[N];
void ins(int x1,int x2,int y1,int y2){
	if(x1>x2||y1>y2)return ;
	raw[x1].pb({  y1,   1});
	raw[x1].pb({  y2+1,-1});
	raw[x2+1].pb({y1  ,-1});
	raw[x2+1].pb({y2+1, 1});
}
void rd(int u,int v){
	int lc=LCA::LCA(u,v);
	if(lc==u){
		int w=LCA::fd(u,v);
		ins(1,dfn[w]-1,    dfn[v],dfn[v]+sz[v]-1);
		ins(dfn[w]+sz[w],n,dfn[v],dfn[v]+sz[v]-1);
	}else if(lc==v){
		int w=LCA::fd(u,v);
		ins(dfn[u],dfn[u]+sz[u]-1,    1,dfn[w]-1);
		ins(dfn[u],dfn[u]+sz[u]-1,dfn[w]+sz[w],n);
	}else{
		ins(dfn[u],dfn[u]+sz[u]-1,dfn[v],dfn[v]+sz[v]-1);
	}
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	// cerr<<clock()-st<<'\n';
	for(int i=1;i<=n;i++){
		int op,c;cin>>op>>c;
		col[i]=c,nd[i]=op;
		if(!(op^1))ky[c].pb(i);
		else bx[c].pb(i);
	}
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;add(u,v);
	}
	// cerr<<clock()-st<<'\n';
	LCA::pdfs1(1,1);LCA::pdfs2(1,1);
	for(int i=1;i<=m;i++){
		int s,t;cin>>s>>t;
		q[dfn[s]].pb({dfn[t],i});
	}
	for(int i=1;i<=n;i++){
		if(!ky[i].empty()&&!bx[i].empty()){
			double fk=clock();
			VirtualTree::clear();
			for(auto it:ky[i])VirtualTree::ins(it);
			for(auto it:bx[i])VirtualTree::ins(it);
			
			VirtualTree::Build();
			for(auto it:ky[i]){
				VirtualTree::fin.clear();
				VirtualTree::dfs(it,it,0,i);
				for(auto boxes:VirtualTree::fin)rd(it,boxes);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(auto it:raw[i])c.add(it.first,it.second);
		for(auto it:q[i])ans[it.second]=c.qry(it.first);
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
	return 0;
} 
```
