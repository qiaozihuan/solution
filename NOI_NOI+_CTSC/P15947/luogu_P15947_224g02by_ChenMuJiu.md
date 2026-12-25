## 1. Description

给定一棵树 $T$，对于每一个 $u\in T$，询问有多少点 $v\in T$ 满足 $\operatorname{dist}(u,v)\le D$ 且 $\exist x\in \operatorname{path}(x,y),\operatorname{dist}(u,x)\ge T_x$。

## 2. Solution

首先我们发现需要统计所有路径，所以果断考虑点分治。  
不妨假设点分治之后，此时树的根为 $rt$，$u,v$ 是两个来自 $rt$ 不同子树的节点，我们希望判断 $v$ 对 $u$ 的贡献，设 $dep_x$ 表示当根为 $rt$ 时，节点 $x$ 的深度。  
根据条件，我们希望 $\exist x\in \operatorname{path}(x,y),\operatorname{dist}(u,x)\ge T_x$，分类讨论，如果 $x$ 是在 $v$ 到 $rt$ 的路径上，则 $dep_x+dep_u\ge T_x$，也即 $dep_u\ge T_x-dep_x$，显然可以利用一个数据结构维护。如果 $x$ 是在 $u$ 到 $rt$ 的路径上，则 $dep_{u}-dep_{x}\ge T_x$，也即 $dep_{u}\ge dep_{x}+T_x$，这个可以在 dfs 的过程中计算出。  
现在我们需要加入 $dep_u+dep_x\le D$ 的限制，也就是 $dep_x\le D-dep_u$，所以可以将所有点按照深度排序后，从小到大枚举所有点，然后利用双指针维护所有合法的点，实时加入贡献即可。  
注意，为了保证时间复杂度，我们先将所有点合在一次算一次贡献，然后再把每一个子树内部的贡献容斥掉，具体实现可以看代码。  

## 3. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
const int N=4e5+5;
int n,D,ans;
int T[N];
vector<int>e[N];
namespace Subtask1{
void dfs(int u,int fa,int dis,bool flag){
	if(dis>=T[u])flag=1;
	if(flag)ans++;
	if(dis==D)return ;
	for(int v:e[u]){
		if(v==fa)continue;
		dfs(v,u,dis+1,flag);
	}
}
void solve(){
	for(int rt=1;rt<=n;rt++){
		ans=0;
		dfs(rt,0,0,0);
		write(ans),Nxt;
	}
}
}
namespace Subtask2{
const int inf=0x3f3f3f3f;
int S,rt;
int ans[N];
int siz[N],f[N];
int dep[N];
bool vis[N];
struct Binary_tree{
	int c[N];
	#define lowbit(x) (x&-x)
	void add(int x,int v){
		for(int i=x;i<=n+1;i+=lowbit(i))
			c[i]+=v;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))
			res+=c[i];
		return res;
	}
	#undef lowbit
}bit;
void init(int u,int fa){
	siz[u]=1;
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		dep[v]=dep[u]+1; 
		init(v,u);
		siz[u]+=siz[v];
	}
}
void getroot(int u,int fa){
	siz[u]=1,f[u]=0;
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		getroot(v,u);
		siz[u]+=siz[v];
		tomax(f[u],siz[v]); 
	}
	tomax(f[u],S-siz[u]);
	if(rt==-1||f[rt]>f[u])
		rt=u;
}
void insert(int u,int fa,int mi,int tp){
	tomin(mi,max(0,T[u]-dep[u]));
	bit.add(mi+1,tp);
	
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		insert(v,u,mi,tp);
	}
}
void cal(int u,int fa,int mi,int _siz){
	tomin(mi,T[u]+dep[u]);
	if(dep[u]>=mi)ans[u]+=_siz;
	else ans[u]+=bit.query(dep[u]+1);
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		cal(v,u,mi,_siz);
	}
}
void dfs(int u){
	vis[u]=1;
	
	dep[u]=0;
	init(u,0);
	
	for(int v:e[u]){
		if(vis[v])continue;
		insert(v,u,n+1,1);
	}
	if(T[u]!=0)ans[u]+=bit.query(1);
	else ans[u]+=siz[u];
	bit.add(T[u]+1,1);
	for(int v:e[u]){
		if(vis[v])continue;
		insert(v,u,n+1,-1);
		cal(v,u,T[u],siz[u]-siz[v]);
		insert(v,u,n+1,1); 
	}
	bit.add(T[u]+1,-1);
	for(int v:e[u]){
		if(vis[v])continue;
		insert(v,u,n+1,-1);
	}

	for(int v:e[u]){
		if(vis[v])continue;
		S=siz[v],rt=-1;
		getroot(v,u);
		dfs(rt);
	}
}
void solve(){
	S=n,rt=-1;
	getroot(1,0);
	dfs(rt);
	
	for(int i=1;i<=n;i++)
		write(ans[i]),Nxt;
}
}
namespace Subtask3{
const int inf=0x3f3f3f3f;
int S,rt;
int ans[N];
int siz[N],f[N];
int dep[N],mi1[N],mi2[N];
bool vis[N];
vector<int>idx[N];
struct Binary_tree{
	int c[N];
	#define lowbit(x) (x&-x)
	void add(int x,int v){
		for(int i=x;i<=n+1;i+=lowbit(i))
			c[i]+=v;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))
			res+=c[i];
		return res;
	}
	#undef lowbit
}bit;
bool cmp(const int &x,const int &y){
	return dep[x]<dep[y];
}
void getroot(int u,int fa){
	siz[u]=1,f[u]=0;
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		getroot(v,u);
		siz[u]+=siz[v];
		tomax(f[u],siz[v]); 
	}
	tomax(f[u],S-siz[u]);
	if(rt==-1||f[rt]>f[u])
		rt=u;
}
void init(int u,int fa,int rt,int _mi1,int _mi2){
	tomin(_mi1,max(0,T[u]-dep[u]));
	tomin(_mi2,T[u]+dep[u]);
	mi1[u]=_mi1,mi2[u]=_mi2;
	
	idx[0].push_back(u);
	idx[rt].push_back(u);
	
	siz[u]=1;
	for(int v:e[u]){
		if(v==fa||vis[v])continue;
		dep[v]=dep[u]+1; 
		init(v,u,rt,_mi1,_mi2);
		siz[u]+=siz[v];
	}
}
void cal(int p,int tp){
	vector<int> &x=idx[p];
	sort(x.begin(),x.end(),cmp);

	int siz=x.size(),cnt=siz;
	for(int i=0;i<siz;i++)
		bit.add(mi1[x[i]]+1,1);
	
	int j=siz-1;
	for(int i=0,u;i<siz;i++){
		u=x[i];
		while(~j&&dep[u]+dep[x[j]]>D){
			cnt--;
			bit.add(mi1[x[j]]+1,-1);
			j--;
		}
		if(dep[u]>=mi2[u])ans[u]+=tp*cnt;
		else ans[u]+=tp*bit.query(dep[u]+1);
	}
	
	while(~j){
		bit.add(mi1[x[j]]+1,-1);
		j--;
	}
}
void dfs(int u){
	vis[u]=1,dep[u]=0;
	mi1[u]=T[u],mi2[u]=T[u];
	
	idx[0].push_back(u);
	for(int v:e[u]){
		if(vis[v])continue;
		dep[v]=1;
		init(v,0,v,inf,T[u]);
	}
	
	cal(0,1);
	idx[0].clear();
	
	for(int v:e[u]){
		if(vis[v])continue;
		cal(v,-1);
		idx[v].clear();
	}
	
	for(int v:e[u]){
		if(vis[v])continue;
		S=siz[v],rt=-1;
		getroot(v,u);
		dfs(rt);
	}
}
void solve(){
	S=n,rt=-1;
	getroot(1,0);
	dfs(rt);

	for(int i=1;i<=n;i++)
		write(ans[i]),Nxt;
}
}
signed main(){
	read(n),read(D);
	for(int i=1;i<=n;i++)
		read(T[i]);
	for(int i=2,u,v;i<=n;i++){
		read(u),read(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	Subtask3::solve();
}
```
