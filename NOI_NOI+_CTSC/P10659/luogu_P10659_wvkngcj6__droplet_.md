## $\Large\textup{\textmd{Solution} }$

对于树上问题，通常先进行树剖。

因为有区间翻转，所以考虑文艺平衡树。

前 $4$ 个操作非常容易做，在平衡树上维护某节点值，子树内和、最值就可以。

接下来考虑如何做 $5$ 操作。

![](https://cdn.luogu.com.cn/upload/image_hosting/074ztj7j.png)

如果我们需要翻转 $\{1,3,6,9\}$ 这 $4$ 个节点，首先需要树剖，接下来发现只需要翻转以下两段节点：

![](https://cdn.luogu.com.cn/upload/image_hosting/fgj412rf.png)

我们按照其 dfs 序构建平衡树。

:::info[$\textup{\textbf{Dfn} }$]
```
node=1, dfn=1
node=2, dfn=7
node=3, dfn=2
node=4, dfn=8
node=5, dfn=9
node=6, dfn=3
node=7, dfn=4
node=8, dfn=5
node=9, dfn=6
```
:::

![](https://cdn.luogu.com.cn/upload/image_hosting/g7xlz0yb.png)

接下来我们可以将这 $4$ 个点分裂出来，然后在根节点打上旋转标记并交换其左右子树。

![](https://cdn.luogu.com.cn/upload/image_hosting/ajgg6yal.png)

接下来把两棵树合并。（注：下图已经将标记下放至叶子节点）

![](https://cdn.luogu.com.cn/upload/image_hosting/pxogr8mg.png)

所以由以上过程可以得出 $5$ 操作的方法：

- 先把所有要旋转的节点分裂出来。
- 将这些节点旋转。
- 把这些节点合并到树上。

## $\Large\textup{\textmd{Code} }$

:::info[$\textup{\textbf{Reference Code} }$]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1000010;
int n,m,r,rnk[N];
vector<int>g[N]; 
struct treap{
	int tc,rt,ls[N],rs[N],sz[N],pri[N],rev[N],tag[N],vl[N],sm[N],mn[N],mx[N]; 
	void pushup(int x){
		sz[x]=1; 
		sm[x]=mx[x]=mn[x]=vl[x];
		if(ls[x]){
			sz[x]+=sz[ls[x]]; 
			sm[x]+=sm[ls[x]];
			mx[x]=max(mx[ls[x]],mx[x]);
			mn[x]=min(mn[ls[x]],mn[x]);
		}
		if(rs[x]){
			sz[x]+=sz[rs[x]]; 
			sm[x]+=sm[rs[x]];
			mx[x]=max(mx[rs[x]],mx[x]);
			mn[x]=min(mn[rs[x]],mn[x]);
		}
	}
	void pushdown(int x){
		if(rev[x]){
			if(ls[x]) swap(ls[ls[x]],rs[ls[x]]),rev[ls[x]]^=1;
			if(rs[x]) swap(ls[rs[x]],rs[rs[x]]),rev[rs[x]]^=1;
			rev[x]=0;
		}
		if(ls[x]){
			sm[ls[x]]+=tag[x]*sz[ls[x]];
			mx[ls[x]]+=tag[x];
			mn[ls[x]]+=tag[x];
			vl[ls[x]]+=tag[x];
			tag[ls[x]]+=tag[x];
		}
		if(rs[x]){
			sm[rs[x]]+=tag[x]*sz[rs[x]];
			mx[rs[x]]+=tag[x];
			mn[rs[x]]+=tag[x];
			vl[rs[x]]+=tag[x];
			tag[rs[x]]+=tag[x];
		}
		tag[x]=0;
	}
	void split(int x,int k,int &a,int &b){
		if(!x){
			a=b=0;
			return;
		}
		pushdown(x);
		if(k<=sz[ls[x]]) b=x,split(ls[x],k,a,ls[x]);
		else a=x,split(rs[x],k-sz[ls[x]]-1,rs[x],b);
		pushup(x);
	}
	int merge(int x,int y){
		if(!x||!y) return x|y;
		if(pri[x]>=pri[y]){
			pushdown(x);
			rs[x]=merge(rs[x],y);
			pushup(x);
			return x; 
		}else{
			pushdown(y);
			ls[y]=merge(x,ls[y]);
			pushup(y);
			return y;
		}
	}
	void build(){
		for(int i=1;i<=n;i++){
			tc++;
			sz[tc]=1;
			pri[tc]=rand();
			ls[tc]=rs[tc]=tag[tc]=rev[tc]=vl[tc];
			sm[tc]=mx[tc]=mn[tc]=0;
			rt=merge(rt,tc);
		}
	}
	void update(int l,int r,int v){
		int a,b,c;
		split(rt,r,a,c);
		split(a,l-1,a,b);
		vl[b]+=v;mx[b]+=v;mn[b]+=v;
		sm[b]+=v*sz[b];
		tag[b]+=v;
		rt=merge(merge(a,b),c);
	}
	int qrysm(int l,int r){
		int a,b,c;
		split(rt,r,a,c);
		split(a,l-1,a,b);
		int ans=sm[b];
		rt=merge(merge(a,b),c);
		return ans;
	}
	int qrymx(int l,int r){
		int a,b,c;
		split(rt,r,a,c);
		split(a,l-1,a,b);
		int ans=mx[b];
		rt=merge(merge(a,b),c);
		return ans;
	}
	int qrymn(int l,int r){
		int a,b,c;
		split(rt,r,a,c);
		split(a,l-1,a,b);
		int ans=mn[b];
		rt=merge(merge(a,b),c);
		return ans;
	}
	void print(int x){
		if(!x) return;
		pushdown(x);
		cout<<x<<" "<<ls[x]<<" "<<rs[x]<<"|"<<tag[x]<<" "<<rev[x]<<" "<<vl[x]<<" "<<sm[x]<<" "<<mx[x]<<" "<<mn[x]<<"\n";
		print(ls[x]);
		print(rs[x]);
	}
}tr;
struct hcd{
	int fa[N],dep[N],hs[N],sz[N],dfn[N],tp[N],dc;
	void dfson(int u,int faa){
		fa[u]=faa;
		dep[u]=dep[faa]+1;
		sz[u]=1;
		for(auto v:g[u]){
			if(v==faa) continue;
			dfson(v,u);
			sz[u]+=sz[v];
			if(!sz[u]||sz[hs[u]]<sz[v]) hs[u]=v;
		}
	}
	void dfschain(int u,int top){
		rnk[++dc]=u;
		dfn[u]=dc;
		tp[u]=top;
		if(hs[u]) dfschain(hs[u],top);
		for(auto v:g[u]){
			if(v==fa[u]||v==hs[u]) continue;
			dfschain(v,v);
		}
	}
	void updchain(int x,int y,int v){
		while(tp[x]!=tp[y]){
			if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
			tr.update(dfn[tp[x]],dfn[x],v);
			x=fa[tp[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		tr.update(dfn[x],dfn[y],v);
	}
	pair<int,int>v[N];
	void revchain(int x,int y){
		int len=0;
		while(tp[x]!=tp[y]){
			if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
			v[++len]={dfn[tp[x]],dfn[x]};
			x=fa[tp[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		v[++len]={dfn[x],dfn[y]};
		int a,b,c,del=0,nw=0;
		for(int i=len;i>=1;i--){
			int l=v[i].first,r=v[i].second;
			tr.split(tr.rt,r-del,a,c);
			tr.split(a,l-del-1,a,b);
			del+=tr.sz[b];
			nw=tr.merge(nw,b);
			tr.rt=tr.merge(a,c);
		}
		tr.rev[nw]^=1;
		swap(tr.ls[nw],tr.rs[nw]);
		for(int i=len;i>=1;i--){
			int l=v[i].first,r=v[i].second;
			tr.split(tr.rt,l-1,a,c);
			tr.split(nw,r-l+1,b,nw);
			tr.rt=tr.merge(tr.merge(a,b),c);
		}
	}
	int qrysm(int x,int y){
		int ans=0;
		while(tp[x]!=tp[y]){
			if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
			ans+=tr.qrysm(dfn[tp[x]],dfn[x]);
			x=fa[tp[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		ans+=tr.qrysm(dfn[x],dfn[y]);
		return ans;
	}
	int qrymx(int x,int y){
		int ans=-1e18;
		while(tp[x]!=tp[y]){
			if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
			ans=max(ans,tr.qrymx(dfn[tp[x]],dfn[x]));
			x=fa[tp[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		ans=max(ans,tr.qrymx(dfn[x],dfn[y]));
		return ans;
	}
	int qrymn(int x,int y){
		int ans=1e18;
		while(tp[x]!=tp[y]){
			if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
			ans=min(ans,tr.qrymn(dfn[tp[x]],dfn[x]));
			x=fa[tp[x]];
		}
		if(dep[x]>dep[y]) swap(x,y);
		ans=min(ans,tr.qrymn(dfn[x],dfn[y]));
		return ans;
	}
}t;

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	srand(time(0));
	cin>>n>>m>>r;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	t.dfson(r,0);
	t.dfschain(r,r);
	tr.build();
	while(m--){
		string op;
		int x,y,w;
		cin>>op>>x>>y;
		if(op=="Increase"){
			cin>>w;
			t.updchain(x,y,w);
		}if(op=="Sum")  cout<<t.qrysm(x,y)<<"\n";
		if(op=="Major") cout<<t.qrymx(x,y)<<"\n";
		if(op=="Minor") cout<<t.qrymn(x,y)<<"\n";
		if(op=="Invert") t.revchain(x,y);
	}
	return 0;
}
```
:::
