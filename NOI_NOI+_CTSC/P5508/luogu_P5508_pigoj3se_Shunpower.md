思维链条很短的题。

考虑我们是要做一个最短路问题，边有两种：

- 区间向区间连边。
- 点向全局连边，边权为一个一次函数。

前者不管怎么说我们都可以直接写线段树优化建图，主要考虑后者我们怎么做。

考虑 Dijkstra 的过程。当有一个点被拿出来的时候我们要更新它的所有出点的 $d$。于是我们顺理成章地想到李超线段树。

用李超线段树维护 Dijkstra 的过程。每次我们从中取出 $d$ 最小的点 $x$，然后进行：

- $[1,x]$ 和 $[x,n]$ 的 $d$ 各自对一个一次函数取 $\min$。
- 删除点 $x$。

当然还需要维护取出 $d$ 最小的点。

在李超线段树上多维护区间 $\min$ 和取到区间 $\min$ 的点和直线即可。注意到能在一个区间上取到 $\min$ 的点只有这个区间内最左端或最右端的还存在的点。总而言之这是可以简单维护的。

删除一个点只影响它到根路径上那些直线的 $\min$ 是不是在它这里取到。直接设置它为不存在然后将它到根的链 `pushup` 一遍就好了。

然后考虑前者，也就是区间连区间我们怎样简单地做。众所周知，Dijkstra 同时进行了 Distance Ordering，也就是说取出来的点一定是按 $d$ 升序的。所以一个点被取出的时候所有包含它的区间一定在这一次被更新，之后就没用了。同理这些区间抵达的那些区间也在这一次被更新，之后就没用了，进一步地实际上这意味着这一组边都没用了。

此外，使一个区间的点对 $d_x+w_i$ 取 $\min$ 可以看成是一条斜率为 $0$ 的直线。所以我们可以直接用现成的李超线段树维护。

于是我们可以不用显式地线段树优化建图。我们只需把 $[s_l,s_r]$ 拆在线段树的区间上。每次更新时只需把点在线段树的结构上从叶子往上跳，保证不跳到重复的线段树节点，然后在每个节点上暴力向该节点上的边组的目标区间加直线即可。加完之后需要清空一下这个边组以保证复杂度。

这样做显然是 2log 的，并且非常好写。

```cpp
int n,m;
int v[N],w[N];
ll dis[N];
#define mid (l+r>>1)
struct Line{
	ll k,b;
	int id;
} L[N*300];
int tot;
int las[N];
vector <pii> group[N];
vector <pii> tmp;
int leaf[N];
int newline(ll k,ll b,int x){
	tot++;
	L[tot]={k,b,x};
	return tot;
}
struct LCTree{
	int lid[N<<2];
	ll minn[N<<2];
	int minid[N<<2],minl[N<<2];
	int lef[N<<2],rig[N<<2];
	vector <int> E[N<<2];
	bool vis[N<<2];
	il ll gety(int id,int x){
		if(!id) return 4e18;
		if(x<1||x>n) return 4e18;
		return 1ll*L[id].k*x+L[id].b;
	}
	void pushup(int p){
		lef[p]=min(lef[p<<1],lef[p<<1|1]);
		rig[p]=max(rig[p<<1],rig[p<<1|1]);
		minn[p]=min({minn[p<<1],minn[p<<1|1],gety(lid[p],lef[p]),gety(lid[p],rig[p])});
		if(minn[p]==minn[p<<1]) minid[p]=minid[p<<1],minl[p]=minl[p<<1];
		else if(minn[p]==minn[p<<1|1]) minid[p]=minid[p<<1|1],minl[p]=minl[p<<1|1];
		else{
			minl[p]=lid[p];
			if(L[lid[p]].k<0) minid[p]=rig[p];
			else minid[p]=lef[p];
		}
	}
	void build(int p,int l,int r){
		lef[p]=n+1,rig[p]=0;
		if(l==r){
			leaf[l]=p;
			minn[p]=dis[l];
			minid[p]=l;
			lef[p]=rig[p]=l;
			return;
		}
		build(p<<1,l,mid);
		build(p<<1|1,mid+1,r);
		pushup(p);
	}
	void insert(int p,int l,int r,int x){
		// cerr<<p<<" "<<l<<" "<<r<<" "<<x<<endl;
		if(l==r){
			if(gety(lid[p],l)>gety(x,l)){
				lid[p]=x;
				if(lef[p]==l) minn[p]=gety(lid[p],l);
				minl[p]=x;
			}
			return;
		}
		if(gety(lid[p],mid)>gety(x,mid)){
			if(L[lid[p]].k>L[x].k) insert(p<<1,l,mid,lid[p]);
			else insert(p<<1|1,mid+1,r,lid[p]);
			// cerr<<lid[p]<<"?"<<x<<endl;
			lid[p]=x;
		}
		else{
			if(L[lid[p]].k>L[x].k) insert(p<<1|1,mid+1,r,x);
			else insert(p<<1,l,mid,x);
		}
		pushup(p);
	}
	void modify(int p,int l,int r,int ml,int mr,int x){
		if(ml<=l&&r<=mr) return insert(p,l,r,x),void();
		if(ml<=mid) modify(p<<1,l,mid,ml,mr,x);
		if(mid<mr) modify(p<<1|1,mid+1,r,ml,mr,x);
		pushup(p);
	}
	void deletp(int p,int l,int r,int d){
		if(l==r){
			lef[p]=n+1,rig[p]=0;
			minn[p]=4e18;
			return;
		}
		if(d<=mid) deletp(p<<1,l,mid,d);
		else deletp(p<<1|1,mid+1,r,d);
		pushup(p);
	}
	void cut_segment(int p,int l,int r,int ml,int mr){
		if(ml<=l&&r<=mr) return tmp.pb(mp(l,r)),void();
		if(ml<=mid) cut_segment(p<<1,l,mid,ml,mr);
		if(mid<mr) cut_segment(p<<1|1,mid+1,r,ml,mr); 
	}
	void add_edge(int p,int l,int r,int ml,int mr,int x){
		if(ml<=l&&r<=mr) return E[p].pb(x),void();
		if(ml<=mid) add_edge(p<<1,l,mid,ml,mr,x);
		if(mid<mr) add_edge(p<<1|1,mid+1,r,ml,mr,x); 
	}
	void UPdate(int x,ll dis,int from){
		if(!x) return;
		if(vis[x]) return;
		vis[x]=1;
		for(auto i:E[x]){
			// cerr<<x<<","<<i<<endl;
			for(auto j:group[i]){
				// cerr<<j.fi<<":"<<j.fi<<" "<<j.se<<endl;
				modify(1,1,n,j.fi,j.se,newline(0,dis+w[i],from));
			}
			group[i].clear();
		}
		UPdate(x>>1,dis,from);
	}
} T;
#undef mid
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>n>>m;
	fr1(i,1,n) cin>>v[i];
	fr1(i,1,m){
		int sl,sr,tl,tr;
		tmp.clear();
		cin>>sl>>sr>>tl>>tr>>w[i];
		T.cut_segment(1,1,n,tl,tr);
		group[i]=tmp;
		T.add_edge(1,1,n,sl,sr,i);
	}
	fr1(i,1,n) dis[i]=4e18;
	dis[1]=0;
	T.build(1,1,n);
	while(T.minn[1]!=4e18){
		// T.draw(1,1,n);
		int x=T.minid[1];
		dis[x]=T.minn[1];
		las[x]=L[T.minl[1]].id;
		// cerr<<x<<" "<<dis[x]<<endl;
		if(v[x]){
			T.modify(1,1,n,x,n,newline(v[x],dis[x]-1ll*x*v[x],x));
			// cerr<<"?"<<endl;
			T.modify(1,1,n,1,x,newline(-v[x],dis[x]+1ll*x*v[x],x));
		}
		T.UPdate(leaf[x],dis[x],x);
		T.deletp(1,1,n,x);
		// ET;
	}
	if(dis[n]==4e18){
		cout<<"-1\n";
		ET;
	}
	cout<<dis[n]<<'\n';
	vector <int> ans;
	while(n) ans.pb(n),n=las[n];
	reverse(ans.begin(),ans.end());
	cout<<ans.size()<<'\n';
	for(auto i:ans) cout<<i<<" ";
	cout<<'\n';
	ET;
}
```
