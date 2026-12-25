首先发现只有最小生成树内的边是有用的，其余边选了只会更劣。对于将 $[\ell,r]$ 中的点接入岸边的操作，相当于删去生成树上一些边 $(x,y)$，其中 $\ell \le x < y \le r$，然后求被删过的树上所有边的边权和。这个删边操作好像很难做。

考虑将路径边权问题转化成树上点权问题，把问题放到 Kruskal 重构树上，此时我们发现，答案相当于原来重构树点权和减去节点 $[\ell,r]$ 两两之间 $\operatorname{lca}$ 的点权和。

为什么是这样？kruskal 重构树上非叶子节点的代表着，对应到最小生成树中，从它的一个子树的某个叶子节点走到另一个子树的某个叶子节点要经过这个非叶子节点对应的边。而两两之间的 $\operatorname{lca}$ 覆盖的非叶子节点，恰好对应了之前在最小生成树上要删去的所有边！

那问题就转化为了求编号在 $[\ell,r]$ 之间的点两两 $\operatorname{lca}$ 的点权和。对于重构树上每个非叶子节点 $u$ 考虑，设 $x<y$，若编号为 $x$ 和 $y$ 的叶子节点分别在 $u$ 的两棵子树内，则所有 $\ell \le x <y \le r$ 的询问都要贡献上 $u$ 的点权。

既然是包含 $[x,y]$ 的区间贡献上 $u$ 的点权，我们肯定要让 $[x,y]$ 区间尽量小，那么有许多区间是没有用的，我们可以找 $u$ 的“支配点对”。即对于某个 $x$，让其对应的 $y$ 尽量小；对于某个 $y$，让其对应的 $y$ 尽量大。

可以启发式合并求这个东西。把点 $u$ 重子树包含的叶子节点加入集合，另一棵子树里的点在此集合中找前驱后继即可。根据树上启发式合并过程，支配点对的总数是 $O(n \log n)$ 的。（每个点只有在作为 $u$ 的轻儿子的子树内点时才会增加支配点对数）

支配点对已经求出来了，现在只用求存在支配点对被一个区间 $[\ell,r]$ 包含的 $u$ 的点权和了。右端点扫描线，树状数组维护单点加区间求和，对于每个 $u$ 只保留目前最靠右的左端点，扫到一个支配点对 $[x,y]$ 时，判断是否在 $x$ 重新加入 $u$ 的点权。查询时区间求和即可。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
int n,m,x,y,Q,sum,rt,tot;
struct node{int x,y,z;}e[N];
bool cmp(node q,node p){return q.z<p.z;}
int fa[N],val[N];
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
vector<int>v[N];
void Kruskal(){ 
	sort(e+1,e+1+m,cmp);
	for(int i=1;i<=2*n;i++) fa[i]=i;
	tot=n;
	for(int i=1;i<=m;i++){
		int ax=find(e[i].x),ay=find(e[i].y);
		if(ax!=ay){
			fa[ax]=fa[ay]=++tot,rt=tot;
			v[tot].push_back(ax);
			v[tot].push_back(ay);
			val[tot]=e[i].z,sum+=e[i].z;
		}
	}
}
int df,mson[N],siz[N],lx[N],rx[N],bel[N];
void pre(int u){
	lx[u]=++df,bel[df]=u,siz[u]=1;
	for(int to:v[u]){
		pre(to);
		siz[u]+=siz[to];
		if(siz[to]>siz[mson[u]]) mson[u]=to;
	}
	rx[u]=df;
}
set<int>st,st2;
//st:节点u子树内的叶子节点编号集合
//st2:节点u轻儿子内的叶子节点编号集合 
set<int>::iterator it,it2;
vector<pair<int,int> >d[N];
void add(int u,int l,int r){
	d[r].push_back({l,u});
}
void gets(int u){ 
	for(int i=lx[u];i<=rx[u];i++)
	  if(bel[i]<=n) st2.insert(bel[i]);
}
void dfs(int u,int k){
	if(u<=n){
		if(k) st.insert(u);
		return ;
	}
	for(int to:v[u])
	  if(to!=mson[u]) dfs(to,0);
	if(mson[u]) dfs(mson[u],1);
	for(int to:v[u])
	  if(to!=mson[u]){
	  	gets(to);
	  	for(it=st2.begin();it!=st2.end();it++){
	  		it2=st.lower_bound(*it);
	  		if(it2!=st.end()) add(u,*it,*it2);
	  		if(it2!=st.begin()){
	  			it2--;
	  			add(u,*it2,*it);
			}//找支配点对 
		}
		for(it=st2.begin();it!=st2.end();it++) st.insert(*it);
		st2.clear();
	  }
	if(!k) st.clear();
}
int ans[N],tr[N],mx[N];//mx[u]:扫描线过程中u节点支配点对中最靠右的左端点 
vector<pair<int,int> >qry[N];
void add(int x,int y){
	for(int i=x;i<=n;i+=(i&(-i))) tr[i]+=y;
}
int query(int x){
	if(x==0) return 0;
	int s=0;
	for(int i=x;i;i-=(i&(-i))) s+=tr[i];
	return s;
}
signed main(){
	cin>>n>>m>>Q;
	for(int i=1;i<=m;i++)
		scanf("%lld%lld%lld",&e[i].x,&e[i].y,&e[i].z),e[i].x++,e[i].y++;
	Kruskal();
	pre(rt); 
	dfs(rt,0);
	for(int i=1;i<=Q;i++)
		scanf("%lld%lld",&x,&y),x++,y++,qry[y].push_back({x,i});
	for(int r=1;r<=n;r++){
		for(pair<int,int>t:d[r]){
			int l=t.first,u=t.second;
			if(l<=mx[u]) continue;
			if(mx[u]) add(mx[u],-val[u]);
			mx[u]=l,add(mx[u],val[u]);//扔掉旧的左端点，加入新的左端点 
		}
		for(pair<int,int>t:qry[r]){
			int l=t.first,id=t.second;
			ans[id]=query(r)-query(l-1);
		}
	}
	for(int i=1;i<=Q;i++) printf("%lld\n",sum-ans[i]);
	return 0;
}
```
