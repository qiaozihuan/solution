注意到有贡献条件为子树中序遍历不降。

那么判断一个点合法就简单了。按中序遍历标号后判断一个区间是否不降只要记录 $S$ 为满足 $a_i>a_{i+1}$ 的集合即可，修改对于 $S$ 的影响是 $O(1)$ 的。

从这个角度入手。我们发现点就对应若干个区间。并且成不交或包含关系，即树，考虑位置 $x$，包含他的区间正好是一条由 $1$ 开始的长链。考虑维护每个点（对应区间）有多少个在 $S$ 中。

那么问题变成链 $\pm 1$，求子树内为 $0$ 的个数。

经典例题树剖序列化后直接拍线段树即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int l,r;
}t[200005];
struct SGT{
	int l,r;
	int tag,sum;
}v[800005];
int L[200005],R[200005],tid[200005];
vector<int>vec[200005];
int dfn[200005],siz[200005];
int tot,n,q,K,id[200005],fa[200005],p[200004],a[200005];
int hson[200005],top[200005];
void dfs(int u){
	siz[u]=1;
	L[u]=tot+1;
	int l=t[u].l,r=t[u].r;
	if(l!=0){
		fa[l]=u;
	//	dep[l]=dep[u]+1;
		dfs(l);
		siz[u]+=siz[l];
		hson[u]=l;
		tid[tot]=u;
	}
	id[u]=++tot;p[tot]=u;
	if(r!=0){
		tid[tot]=u;
		fa[r]=u;
	//	dep[r]=dep[u]+1;
		dfs(r);
		if(siz[r]>=siz[hson[u]])hson[u]=r;
		siz[u]+=siz[r];
	}
	R[u]=tot-1;
}
void dfs2(int u,int to){
	dfn[u]=++tot;top[u]=to;
	if(hson[u]){
		dfs2(hson[u],to);
	}
	for(auto v:vec[u]){
		if(hson[u]==v)continue;
		dfs2(v,v);
	}
}
void build(int rt,int l,int r){
//	cout<<rt<<" "<<l<<" "<<r<<"\n";
	v[rt].l=l;v[rt].r=r;v[rt].sum=r-l+1;
	if(l==r)return ;
	int mid=(l+r)>>1;
	build(rt<<1,l,mid);build(rt<<1|1,mid+1,r);
}
void pu(int rt){
	if(v[rt].tag!=0){
		v[rt].sum=0;
		return ;
	}
	if(v[rt].l==v[rt].r)v[rt].sum=1;
	else v[rt].sum=v[rt<<1].sum+v[rt<<1|1].sum;
}
void pt(int rt,int k){
	v[rt].tag+=k;
	pu(rt);
}
void add(int rt,int l,int r,int k){
//	cout<<"add"<<rt<<" "<<l<<" "<<r<<" "<<k<<'\n';
	if(l<=v[rt].l&&v[rt].r<=r){
		pt(rt,k);return;
	}
	int mid=(v[rt].l+v[rt].r)>>1;
	if(l<=mid)add(rt<<1,l,r,k);
	if(r>mid)add(rt<<1|1,l,r,k);
	pu(rt);
}
void modify(int rt,int val){
	while(rt){
		int u=top[rt];
		add(1,dfn[u],dfn[rt],val);
		rt=fa[u];
	}
}
int query(int rt,int l,int r){
	if(v[rt].tag!=0)return 0;
	if(l<=v[rt].l&&v[rt].r<=r)return v[rt].sum;
	int mid=(v[rt].l+v[rt].r)>>1;
	int ans=0;
	if(l<=mid)ans+=query(rt<<1,l,r);
	if(r>mid)ans+=query(rt<<1|1,l,r);
	return ans;
}
int main(){
	// freopen("tree.in","r",stdin);
	// freopen("tree.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		int l,r;
		cin>>l>>r;
		t[i]={l,r};
		if(l!=0)vec[i].push_back(l);
		if(r!=0)vec[i].push_back(r);
	}
	for(int i=1;i<=n;i++)cin>>a[i];
//	dep[1]=1;
	dfs(1);tot=0;
	dfs2(1,1);
	build(1,1,n);
	for(int i=1;i<n;i++){
		if(a[p[i]]>a[p[i+1]])modify(tid[i],1);
	}
	while(q--){
		int opt=1,x,c;
		cin>>x;
		if(opt==1){
			cin>>c;
			int now=id[x];
			if(a[x]>a[p[now+1]])modify(tid[now],-1);
			if(now>0&&a[p[now-1]]>a[x])modify(tid[now-1],-1);
			a[x]=c;
			if(a[x]>a[p[now+1]])modify(tid[now],1);
			if(now>0&&a[p[now-1]]>a[x])modify(tid[now-1],1);
		}
		int ans=query(1,1,n);
			cout<<ans<<"\n";

	}
	return 0;
}


```
