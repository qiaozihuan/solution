考虑对操作序列分块。

对于每个整块，去掉块内被修改过的点后跑一下换根 dp 就可以求出一部分答案。然后再暴力枚举所有被修改过的点就可以求出所有答案。

每次换根 dp 不用 dfs 用循环就可以卡过。

时间复杂度 $O(n\sqrt n+n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
using namespace std;
const int N=2e5+10,S=3e6,inf=1e9+7;
struct segtree{
	#define lc(n) n<<1
	#define rc(n) n<<1|1
	int t[N<<2];
	void build(int l,int r,int n,int *a){
		if(l==r)return t[n]=a[l],(void)0;
		int mid=l+r>>1;
		build(l,mid,lc(n),a);
		build(mid+1,r,rc(n),a);
		t[n]=min(t[lc(n)],t[rc(n)]);
	}
	int ask(int l,int r,int n,int lx,int rx){
		if(l>rx||r<lx)return inf;
		if(l>=lx&&r<=rx)return t[n];
		int mid=l+r>>1;
		return min(ask(l,mid,lc(n),lx,rx),ask(mid+1,r,rc(n),lx,rx));
	}
}T;
int n,m,tot;
vector<int> e[N];
int dfn[N],idx,siz[N],son[N],fa[N],top[N],dep[N],mi[20][N],nfd[N];
void dfs1(int u,int f){
	fa[u]=f;
	dep[u]=dep[f]+1;
	siz[u]=1;
	for(int v:e[u])if(v!=f){
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>=siz[son[u]])son[u]=v;
	}
}
void dfs2(int u,int tp){
	top[u]=tp,dfn[u]=++idx;nfd[dfn[u]]=u;
	mi[0][idx]=fa[u];
	if(son[u])dfs2(son[u],tp);
	for(int v:e[u])if(v!=fa[u]&&v!=son[u])dfs2(v,v);
}
int get(int x,int y){return dfn[x]<dfn[y]?x:y;}
int LCA(int u,int v){
	if(u==v)return u;
	if((u=dfn[u])>(v=dfn[v]))swap(u,v);
	int k=__lg(v-u++);
	return get(mi[k][u],mi[k][v-(1<<k)+1]);
}
int dis(int u,int v){
	return dep[u]+dep[v]-dep[LCA(u,v)]*2;
}
void init(){
	dfs1(1,0);
	dfs2(1,1);
	for(int j=1;j<=__lg(n);j++)for(int i=1;i+(1<<j)-1<=n;i++)mi[j][i]=get(mi[j-1][i],mi[j-1][i+(1<<j-1)]);
}
struct que{int op,x,y;}q[N];
bool vis[N],b[N];
int val[N];
int a[N],c[N];
int ask(int u,int v){
	int ans=inf;
	while(top[u]!=top[v]){
		if(dep[top[v]]>dep[top[u]])swap(u,v);
		ans=min(ans,a[dfn[u]]);
		u=fa[top[u]];
	}
	if(dfn[u]>dfn[v])swap(u,v);
	ans=min(ans,T.ask(1,n,1,dfn[u],dfn[v]));
	return ans;
}
void work(){
	memset(vis,false,sizeof(vis));
	int idx=0;
	for(int i=1;i<=tot;i++)if(q[i].op==1)vis[q[i].x]=1,c[++idx]=q[i].x;
	for(int i=n;i>=1;i--){
		int u=nfd[i];
		if(!vis[u]&&b[u])val[u]=0;
		else val[u]=inf;
		for(int v:e[u])if(v!=fa[u])val[u]=min(val[u],val[v]+1);
	}
	for(int i=1;i<=n;i++){
		int u=nfd[i];
		for(int v:e[u])if(v!=fa[u])val[v]=min(val[v],val[u]+1);
	}
	for(int i=1;i<=n;i++)a[dfn[i]]=val[i]*2;
	T.build(1,n,1,a);
	for(int i=2;i<=n;i++)if(dfn[fa[nfd[i]]]==i-1)a[i]=min(a[i],a[i-1]);
	for(int i=1;i<=tot;i++){
		if(q[i].op==1)b[q[i].x]=!b[q[i].x];
		else{
			int ans=ask(q[i].x,q[i].y)+dis(q[i].x,q[i].y);
			for(int j=1;j<=idx;j++)if(b[c[j]])ans=min(ans,dis(c[j],q[i].x)+dis(c[j],q[i].y));
			if(ans>=inf)cout<<"-1\n";
			else cout<<ans<<endl;
		}
	}
	tot=0;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	init();
	int s1=0,s2=0;
	for(int i=1;i<=m;i++){
		tot++;
		cin>>q[tot].op;
		if(q[tot].op==1)cin>>q[tot].x,s1++;
		else cin>>q[tot].x>>q[tot].y,s2++;
		if(s1*s2>S)work(),s1=s2=0;
	}
	work();
}	
```
