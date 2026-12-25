### [题目传送门](https://www.luogu.com.cn/problem/solution/P9808)
## 思路
其他的两篇题解已经说的很清楚，所求的答案和式可化简为：
$$(2k - 2) \times \sum _ {i = 1} ^ n dep_{i}- 4 \times \sum _ {i = 1} ^ k \sum _ {j = i + 1} ^ k dep_{LCA(i, j)}$$
此处不再赘述。与此题类似的有 [P4211](https://www.luogu.com.cn/problem/P4211)，容易发现两道题目的相同点：都是通过对复杂和式的拆解，将不容易求得的两点距离，转化为容易获取的 LCA、到根的距离等子问题。同时，此处的和式化简也告诉我们树上距离与 LCA 的奇妙转化关系。

我们解决一道题目，不能因为 AC 了就不了了之，而是应该学习其解法的精髓。

但是，对 $\sum _ {i = 1} ^ k \sum _ {j = i + 1} ^ k dep_{LCA(i, j)}$ 的处理也需要一定技巧。先将所有的边权设为 $0$。我们可以从每一个城堡的位置出发，将其到根节点的路径全部进行“染色”，也就是把每条边的边权加上原来的边权。然后每次累加城堡到根的距离，可以发现路径重复部分累加的结果就是所要求得的上式，采用重链剖分进行维护即可。

## 完整代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define lr(x) (x<<1)
#define rr(x) (x<<1|1)
using namespace std;
struct Edge{
	int u,v,w,nxt;
}a[200005];
int ct,head[100005];
inline void add(int u,int v,int w){
	a[++ct]={u,v,w,head[u]};
	head[u]=ct;
}
int f[100005],dep[100005],si[100005],son[100005];
void dfs1(int u,int fa){
	dep[u]=dep[fa]+1,si[u]=1,f[u]=fa;
	for(int i=head[u];i;i=a[i].nxt){
		int v=a[i].v;
		if(v==fa)continue;
		dfs1(v,u);si[u]+=si[v];
		if(si[son[u]]<si[v])son[u]=v;
	}
}
int top[100005],w[100005],id[100005],cnt,dfn[100005];
void dfs2(int u,int topf){
	top[u]=topf,dfn[u]=++cnt,id[cnt]=u;
	if(son[u])dfs2(son[u],topf);
	for(int i=head[u];i;i=a[i].nxt){
		int v=a[i].v;
		if(v==f[u])continue;
		w[v]=a[i].w;
		if(v==son[u])continue;
		dfs2(v,v);
	}
}
int n,k,tr[400005],tag[400005],yuan[400005];//yuan指原边权，tr 指现在的边权
inline void pushup(int p){
	tr[p]=tr[lr(p)]+tr[rr(p)];
}
inline void ff(int p,int l,int r,int d){
	tag[p]+=d;
	tr[p]+=d*yuan[p];
}
inline void pushdown(int p,int l,int r){
	int mid=(l+r)>>1;
	if(!tag[p])return;
	ff(lr(p),l,mid,tag[p]);
	ff(rr(p),mid+1,r,tag[p]);
	tag[p]=0;
}
void build(int p,int l,int r){
	if(l==r){
		yuan[p]=w[id[l]];
		return;
	}
	int mid=(l+r)>>1;
	build(lr(p),l,mid);
	build(rr(p),mid+1,r);
	yuan[p]=yuan[lr(p)]+yuan[rr(p)];
}
inline void add(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y){
		ff(p,l,r,1);
		return;
	}
	int mid=(l+r)>>1;
	pushdown(p,l,r);
	if(x<=mid)add(lr(p),l,mid,x,y);
	if(y>mid)add(rr(p),mid+1,r,x,y);
	pushup(p);
}
inline int query(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y){
		return tr[p];
	}
	int mid=(l+r)>>1,ans=0;
	pushdown(p,l,r);
	if(mid>=x)ans+=query(lr(p),l,mid,x,y);
	if(mid<y)ans+=query(rr(p),mid+1,r,x,y);
	return ans;
}
inline int query1(int p,int l,int r,int x,int y){
	if(x<=l&&r<=y)
		return yuan[p];
	int mid=(l+r)>>1,ans=0;
	pushdown(p,l,r);
	if(mid>=x)ans+=query1(lr(p),l,mid,x,y);
	if(mid<y)ans+=query1(rr(p),mid+1,r,x,y);
	return ans;
}
inline int query(int x,int y){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		ans+=query(1,1,n,dfn[top[x]],dfn[x]);
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	ans+=query(1,1,n,dfn[x]+1,dfn[y]);
	return ans;
}
inline int query1(int x,int y){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		ans+=query1(1,1,n,dfn[top[x]],dfn[x]);
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	ans+=query1(1,1,n,dfn[x]+1,dfn[y]);
	return ans;
}
inline void add(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		add(1,1,n,dfn[top[x]],dfn[x]);
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	add(1,1,n,dfn[x]+1,dfn[y]);
}
int a1,a2,d;
signed main(){
	ios::sync_with_stdio(0);cin.tie(nullptr);cout.tie(nullptr);
	cin>>n>>k;int x,y,z;
	for(int i=1;i<n;i++){
		cin>>x>>y>>z;
		add(x,y,z);
		add(y,x,z);
	}
	dfs1(1,0);dfs2(1,1);
	build(1,1,n);
	for(int i=1;i<=k;i++){
		cin>>d;
		a1+=query1(1,d);
		a2+=query(1,d);
		add(1,d);
		cout<<2*i*a1-4*a2<<'\n';
	}
	return 0;
}
```
