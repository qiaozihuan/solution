考虑逐位贪心。

不难发现对于每个节点，它可以选择的 $p_i$ 一定是一个区间。

当一个节点选择了一个 $p_i$ 后，它子树内的 $siz_i$ 个数一定放在了 $i$ 位置及以后。

加入一个节点的时候，自然就要求钦定 $p_i$ 后加入了 $siz_i$ 个数后所有位置的要求均满足。也就是说，对于每个位置的限制 $lim_i$，我们要求 $\sum_{j=i}^nlim_i\leq n-i+1$。

不难想到先给每个位置一个初始要求 $n,n-1,\dots,1$，每加入一条限制给前缀要求减去 $siz_i$。查询最后一个可以插入的位置可以使用线段树二分。

找到可选择的区间后，使用另一个线段树维护区间最小值位置，贪心选择最小值加入即可。

总复杂度 $O(n\log n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
#define s(i,j) ((i-1)*m+j)
using namespace std;
struct node2{
	int minv,minpos;
};
int siz[1000005],p[1000005],dep[1000005],cpos[1000005],ff[1000005],n;
vector<int> vc[1000005],lev[1000005];
struct sgt{
	int minv[2000005],lzt[2000005];
	void pushdown(int i){
		lzt[i*2]+=lzt[i];
		lzt[i*2+1]+=lzt[i];
		minv[i*2]+=lzt[i];
		minv[i*2+1]+=lzt[i];
		lzt[i]=0;
	}
	void build(int i,int l,int r){
		if(l==r){
			minv[i]=n-l+1;
			return ;
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		minv[i]=min(minv[i*2],minv[i*2+1]);
	}
	void change(int i,int l,int r,int ql,int qr,int cg){
		if(ql<=l&&r<=qr){
			minv[i]+=cg;
			lzt[i]+=cg;
			return ;
		}
		pushdown(i);
		if(ql<=mid) change(i*2,l,mid,ql,qr,cg);
		if(qr>mid) change(i*2+1,mid+1,r,ql,qr,cg);
		minv[i]=min(minv[i*2],minv[i*2+1]);
	}
	int qlpos(int i,int l,int r,int lim){
		if(l==r){
			if(minv[i]<lim) return l-1;
			else return l;
		}
		pushdown(i);
		if(minv[i*2]<lim) return qlpos(i*2,l,mid,lim);
		else return qlpos(i*2+1,mid+1,r,lim);
	}
}tree;
struct sgt2{
	node2 f[2000005];
	node2 merge(node2 x,node2 y){
		if(x.minv<y.minv) return x;
		return y;
	}
	void build(int i,int l,int r){
		if(l==r){
			f[i].minv=p[l];
			f[i].minpos=l;
			return ;
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	void change(int i,int l,int r,int pos){
		if(l==r){
			f[i].minv=1e9;
			return ;
		}
		if(pos<=mid) change(i*2,l,mid,pos);
		else change(i*2+1,mid+1,r,pos);
		f[i]=merge(f[i*2],f[i*2+1]);
	}
	node2 qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(qr<=mid) return qry(i*2,l,mid,ql,qr);
		if(ql>mid) return qry(i*2+1,mid+1,r,ql,qr);
		return merge(qry(i*2,l,mid,ql,qr),qry(i*2+1,mid+1,r,ql,qr));
	}
}tree2;
void dfs(int now,int fa){
	ff[now]=fa;
	siz[now]=1,dep[now]=dep[fa]+1,lev[dep[now]].push_back(now);
	for(auto v:vc[now]){
		if(v==fa) continue;
		dfs(v,now);
		siz[now]+=siz[v];
	}
}
signed main(){
	cin>>n; for(int i=1;i<=n;i++) cin>>p[i];
	for(int i=1;i<n;i++){
		int u,v; cin>>u>>v;
		vc[u].push_back(v);
		vc[v].push_back(u);
	}
	dfs(1,0);
	vector<int> ans;
	for(int i=1;i<=n;i++) sort(lev[i].begin(),lev[i].end());
	tree.build(1,1,n);
	tree2.build(1,1,n);
	for(int i=1;i<=n;i++){
		if(!lev[i].size()) break;
		for(auto v:lev[i]){
			if(ff[v]!=0) tree.change(1,1,n,1,cpos[ff[v]],siz[v]);
			int lpos=cpos[ff[v]]+1,rpos=tree.qlpos(1,1,n,siz[v]);
			cpos[v]=tree2.qry(1,1,n,lpos,rpos).minpos;
			tree2.change(1,1,n,cpos[v]);
			tree.change(1,1,n,1,cpos[v],-siz[v]);
			ans.push_back(p[cpos[v]]);
		}
	}
	for(auto v:ans) cout<<v<<" ";
	return 0;
}
```
