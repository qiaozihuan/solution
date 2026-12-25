黑白网格单点反转，求动态黑色和白色连通块个数，考虑分开求解，将一个网格的生效区间在对应的时间线段树上永久化标记，最后在线段树上 dfs，叶子处处理询问即可，需要用到回滚并查集。
```cpp
#include <bits/stdc++.h>
#define ls (i<<1)
#define rs (i<<1|1)
using namespace std;
inline int read(){
	int ans=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		ans=(ans<<1)+(ans<<3)+ch-'0';
		ch=getchar();
	}
	return w*ans;
}
int n,m;
int u[10005],v[10005];
int t[505][505];
int ch[505][505];
int now[505][505];
inline int get(int x,int y){
	return (x-1)*n+y;
}
struct Stack{
	int u,v;
}stk[200005];
int top;
struct dsu{
	int fa[40005],sz[40005];
	inline void init(){
		for(int i=1;i<=n*n;i++)fa[i]=i,sz[i]=1;
	}
	inline int find(int x){
		while(fa[x]!=x)x=fa[x];
		return x;
	}
	inline void Union(int x,int y,int &ans){
		int rt_x=find(x),rt_y=find(y);
		if(rt_x==rt_y)return;
		if(sz[rt_x]<sz[rt_y])swap(rt_x,rt_y);
		stk[++top]={rt_x,rt_y};
		fa[rt_y]=rt_x;
		sz[rt_x]+=sz[rt_y];
		--ans;
	}
	inline void back(int now){
		fa[stk[now].v]=stk[now].v;
		sz[stk[now].u]-=sz[stk[now].v];
	}
}d;
int sum[10005][2];
struct tree{
	int l,r;
	vector<pair<int,int> >ed;
}tree[200005];
void build(int i,int l,int r){
	tree[i].l=l,tree[i].r=r;
	tree[i].ed.clear();
	if(l==r)return;
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
}
void add(int i,int l,int r,int x,int y){
	if(tree[i].l>r||tree[i].r<l)return;
	if(tree[i].l>=l&&tree[i].r<=r){
		tree[i].ed.push_back({x,y});
		return;
	}
	add(ls,l,r,x,y),add(rs,l,r,x,y);
}
void dfs(int i,int ans,int opt){
	int nowtop=top;
	for(pair<int,int> j:tree[i].ed){
		int u=j.first,v=j.second;
		now[u][v]=1;
		++ans;
		if(now[u-1][v])d.Union(get(u-1,v),get(u,v),ans);
		if(now[u+1][v])d.Union(get(u+1,v),get(u,v),ans);
		if(now[u][v-1])d.Union(get(u,v-1),get(u,v),ans);
		if(now[u][v+1])d.Union(get(u,v+1),get(u,v),ans);
	}
	if(tree[i].l==tree[i].r){
		sum[tree[i].l][opt]=ans;
	}else{
		dfs(ls,ans,opt),dfs(rs,ans,opt);
	}
	for(pair<int,int> j:tree[i].ed){
		int u=j.first,v=j.second;
		now[u][v]=0;
	}
	while(top!=nowtop)d.back(top--);
}
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)ch[i][j]=read();
	}
	m=read();
	for(int i=1;i<=m;i++)u[i]=read(),v[i]=read();
	build(1,1,m);
	//black
	d.init();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(ch[i][j]==1)t[i][j]=1;
		}
	}
	for(int i=1;i<=m;i++){
		int x=u[i],y=v[i];
		if(t[x][y]){
			add(1,t[x][y],i-1,x,y);
			t[x][y]=0;
		}else{
			t[x][y]=i;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(t[i][j])add(1,t[i][j],m,i,j),t[i][j]=0;
		}
	}
	dfs(1,0,0);

	//white
	build(1,1,m);
	d.init();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(ch[i][j]==0)t[i][j]=1;
		}
	}
	for(int i=1;i<=m;i++){
		int x=u[i],y=v[i];
		if(t[x][y]){
			add(1,t[x][y],i-1,x,y);
			t[x][y]=0;
		}else{
			t[x][y]=i;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(t[i][j])add(1,t[i][j],m,i,j),t[i][j]=0;
		}
	}
	dfs(1,0,1);
	for(int i=1;i<=m;i++){
		cout<<sum[i][0]<<' '<<sum[i][1]<<'\n';
	}
} 
```
