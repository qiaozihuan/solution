说明了妙妙题是需要手玩的（确信）。

# 分析

考虑会不会出现循环，很明显是有的。不妨把原图视作一颗以 $1$ 为根的有根树。那么“循环”就可以认为是从 $1$ 开始，经过一些路线回到 $1$，且每个点的指示器方向不变。据此，每个点的指示器最终一定指向其父亲。简单思考发现这样确实是一个循环。

考虑进入循环前的一部分，已经可以循环的点一定是从根开始，逐步扩大的，且已经开始循环的点经过一次完整的遍历不会再改变了。所以，我们可以维护每进行新一轮遍历，新增了哪些点进入循环。因为每个点只会被新增一次，所以复杂度是有保证的。

用主席树维护这个神奇的遍历序列就好。主要难点可能在走出第一步和优美地求出新增的点。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=8e5+10;
int n,m,q,fa[N],tot,pf[N],a[N<<1],len,root[N],nw[N];
ll s[N];
vector<int>G[N],hav,ne,pos[N];
struct node{
	int ls,rs,sum;
}tr[N<<6];
inline void build(int &u,int l,int r){
	u=++tot;
	if(l==r) return ;
	int mid=l+r>>1;
	build(tr[u].ls,l,mid);
	build(tr[u].rs,mid+1,r);
}
inline void mdf(int &u,int v,int l,int r,int x){
	u=++tot;
	tr[u]=tr[v];
	++tr[u].sum;
	if(l==r) return ;
	int mid=l+r>>1;
	if(x<=mid) mdf(tr[u].ls,tr[v].ls,l,mid,x);
	else mdf(tr[u].rs,tr[v].rs,mid+1,r,x);
}
inline int query(int u,int l,int r,int x){
	if(l==r) return l;
	int mid=l+r>>1;
	if(x<=tr[tr[u].ls].sum) return query(tr[u].ls,l,mid,x);
	return query(tr[u].rs,mid+1,r,x-tr[tr[u].ls].sum);
}
inline int go(int u,int i){
	return i==(int)G[u].size()-1?0:i+1;
}
inline void dfs(int u){
	for(int i=0;i<G[u].size();++i){
		int v=G[u][i];
		if(v!=fa[u]){
			fa[v]=u;
			dfs(v);
		}
		else pf[u]=i;
	}
}
inline void dfs1(int u){
	if(u>1) a[++len]=u,pos[u].push_back(len);
	for(int i=go(u,pf[u]);(u!=1&&i!=pf[u])||(u==1&&len<2*n-2);i=go(u,i)){
		int v=G[u][i];
		dfs1(v);
		a[++len]=u,pos[u].push_back(len);
	}
}
inline void dfs2(int u,int gd){
	nw[u]=go(u,nw[u]);
	if(u!=gd) mdf(root[m],root[m],1,len,pos[u].back()),pos[u].pop_back();
	if(nw[u]==pf[u]&&u!=gd) return (void)ne.push_back(u);
	int tmp=nw[u];
	for(int &i=nw[u];i!=pf[u];i=go(u,i)){
		int v=G[u][i];
		dfs2(v,gd);
		mdf(root[m],root[m],1,len,pos[u].back()),pos[u].pop_back();
	}
	if(u==1) dfs2(G[u][nw[u]],gd),mdf(root[m],root[m],1,len,pos[u].back()),pos[u].pop_back();
	pf[u]=tmp;
	if(!pos[u].empty()) ne.push_back(u);
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1,k,x;i<=n;++i){
		scanf("%d",&k);
		while(k--){
			scanf("%d",&x);
			G[i].push_back(x);
		}
	}
	dfs(1);dfs1(1);
	hav.push_back(1);
	build(root[0],1,len);
	for(m=1;tr[root[m-1]].sum<len;++m){
		root[m]=root[m-1];
		for(int i:hav) dfs2(i,i);
		swap(hav,ne);
		ne.clear();
		s[m]=s[m-1]+tr[root[m]].sum;
	}
	--m;
	while(q--){
		ll x;
		scanf("%lld",&x);
		int p=lower_bound(s+1,s+1+m,x)-s;
		x-=s[p-1];
		if(p<m) printf("%d\n",a[query(root[p],1,len,x)]);
		else printf("%d\n",a[(x-1)%len+1]);
	}
	return 0;
}
```
