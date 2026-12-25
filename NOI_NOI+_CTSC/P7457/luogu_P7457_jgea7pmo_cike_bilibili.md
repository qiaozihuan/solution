注意到 $V \le 10$，考虑扫描线将边插入，由于操作序列中有删边操作，考虑用线段树分治加回滚并查集。具体是在线段树区间上打上每条边的永久化标记，最后离线 dfs 在叶子处回答询问即可。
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
unordered_map<int,int>t[100005];
int n,m;
int ans[100005];
int vis[100005];
struct edge{
	int opt,x,y,w;
}q[2000005];
struct Stack{
	int u,v;
}stk[200005];
int top;
struct dsu{
	int fa[100005],sz[100005];
	inline void init(){
		for(int i=1;i<=n;i++)fa[i]=i,sz[i]=1;
	}
	inline int find(int x){
		while(fa[x]!=x)x=fa[x];
		return x;
	}
	inline void Union(int x,int y){
		int rt_x=find(x),rt_y=find(y);
		if(rt_x==rt_y)return;
		if(sz[rt_x]<sz[rt_y])swap(rt_x,rt_y);
		stk[++top]={rt_x,rt_y};
		fa[rt_y]=rt_x;
		sz[rt_x]+=sz[rt_y];
	}
	inline void back(int now){
		fa[stk[now].v]=stk[now].v;
		sz[stk[now].u]-=sz[stk[now].v];
	}
}d;
struct tree{
	int l,r;
	vector<pair<int,int> >ed;
}tree[2000005];
void build(int i,int l,int r){
	tree[i].l=l,tree[i].r=r;
	tree[i].ed.clear();
	if(l==r)return;
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
}
void add(int i,int l,int r,int u,int v){
	if(tree[i].l>r||tree[i].r<l)return;
	if(tree[i].l>=l&&tree[i].r<=r){
		tree[i].ed.push_back({u,v});
		return;
	}
	add(ls,l,r,u,v),add(rs,l,r,u,v);
}
void ask(int i,int val){
	int nowtop=top;
	for(pair<int,int> j:tree[i].ed){
		d.Union(j.first,j.second);
	}
	if(tree[i].l==tree[i].r){
		if(vis[tree[i].l]&&ans[tree[i].l]==-1){
			int u=q[tree[i].l].x,v=q[tree[i].l].y;
			if(d.find(u)==d.find(v))ans[tree[i].l]=val;
		}
	}else{
		ask(ls,val),ask(rs,val);
	}
	while(top!=nowtop)d.back(top--);
}
int main(){
	n=read(),m=read();
	for(int i=1;i<=m;i++)ans[i]=-1;
	for(int i=1;i<=m;i++){
		q[i].opt=read();
		if(q[i].opt==0){
			q[i].x=read(),q[i].y=read(),q[i].w=read();
		} 
		if(q[i].opt==1||q[i].opt==2){
			q[i].x=read(),q[i].y=read();
			if(q[i].opt==2)vis[i]=1;
		}
	}
	for(int V=0;V<=10;V++){
		d.init();
		build(1,1,m);
		for(int i=1;i<=m;i++){
			if(q[i].opt==0&&q[i].w<=V)t[q[i].x][q[i].y]=t[q[i].y][q[i].x]=i;
			if(q[i].opt==1&&t[q[i].x][q[i].y]){
				add(1,t[q[i].x][q[i].y],i-1,q[i].x,q[i].y);
				t[q[i].x][q[i].y]=t[q[i].y][q[i].x]=0;
			}
		}
		for(int i=1;i<=m;i++){
			if(q[i].opt==0&&q[i].w<=V){
				if(t[q[i].x][q[i].y])add(1,t[q[i].x][q[i].y],m,q[i].x,q[i].y);
			}
		}
		ask(1,V);
		for(int i=1;i<=n;i++)t[i].clear();
	}
	for(int i=1;i<=m;i++){
		if(vis[i])cout<<ans[i]<<'\n';
	}
} 
```
