# [P10278](https://www.luogu.com.cn/article/_new?problem=P10278)

思路：一道考验码力的题。这题的思路很简单，相同 $x$ 轴或相同 $y$ 轴上一定有偶数个柱子，将他们相邻的两个连边，建出一张图，破环成链，差分即可，因为值域很大所以可以离散化，我偷懒用了 map，每个 map 里塞了一个 set。同时把奶牛的位置也塞进 map 里一起处理，可以减少很多码量。时间复杂度 $\mathcal{O}((n+m)\log (n+m))$。

### code

```cpp
map<int,set<int> > row,col;
int n,m;
map<pii,int> id;
pii point[N<<2];
int a[N<<1],a_id[N<<1];
vector<int> e[N];
void add(int x,int y){
	e[x].pb(y);
	e[y].pb(x);
}
int cnt=0;
ll d[N<<1];
bool vis[N<<1];
int c[N<<1];
void dfs(int x){
	a[++cnt]=x;
	vis[x]=1;
	for(auto to:e[x]){
		if(vis[to]) continue;
		dfs(to);
	}
}
inline void solve(){
	read(m,n);
	for(int i=1;i<=n;++i){
		read(point[i].fi,point[i].se);
		id[point[i]]=i;
		row[point[i].fi].insert(point[i].se);
		col[point[i].se].insert(point[i].fi);
	}
	for(int i=1;i<=m;++i){
		read(point[n+i].fi,point[n+i].se);
		read(point[n+m+i].fi,point[n+m+i].se);
		if(!id.count(point[n+i])){
			id[point[n+i]]=n+i;
		}
		if(!id.count(point[n+m+i])){
			id[point[n+m+i]]=n+m+i;
		}
		row[point[n+i].fi].insert(point[n+i].se);
		col[point[n+i].se].insert(point[n+i].fi);
		row[point[n+m+i].fi].insert(point[n+m+i].se);
		col[point[n+m+i].se].insert(point[n+m+i].fi);
	}
	for(auto [x,S]:row){
		auto it=S.begin();
		while(it!=S.end()){
			for(;it!=S.end();++it) if(id[mp(x,*it)]<=n) break;
			auto k=it;
			it++;
			for(;it!=S.end();++it) if(id[mp(x,*it)]<=n) break;
			if(it==S.end()) break;
			for(;k!=it;++k) add(id[mp(x,*k)],id[mp(x,*(next(k)))]);
			++it;
		}
	}
	for(auto [x,S]:col){
		auto it=S.begin();
		while(it!=S.end()){
			for(;it!=S.end();++it) if(id[mp(*it,x)]<=n) break;
			auto k=it;
			it++;
			for(;it!=S.end();++it) if(id[mp(*it,x)]<=n) break;
			if(it==S.end()) break;
			for(;k!=it;++k) add(id[mp(*k,x)],id[mp(*(next(k)),x)]);
			++it;
		}
	}
	dfs(1);
	for(int i=1;i<=cnt;++i) a[cnt+i]=a[i],a_id[a[i]]=i;
	for(int i=2;i<=cnt+cnt;++i) d[i]=abs(point[a[i]].fi-point[a[i-1]].fi)+abs(point[a[i]].se-point[a[i-1]].se),d[i]+=d[i-1];
	for(int i=1;i<=m;++i){
		int u=a_id[id[point[n+i]]],v=a_id[id[point[n+m+i]]];
		if(d[u]<d[v]){
			ll dis=d[v]-d[u],dis1=d[cnt+u]-d[v];
			if(dis>dis1){
				c[v]++,c[cnt+u+1]--;
			}else{
				c[u]++,c[v+1]--;
			}
		}else{
			ll dis=d[u]-d[v],dis1=d[cnt+v]-d[u];
			if(dis>dis1){
				c[u]++,c[cnt+v+1]--;
			}else{
				c[v]++,c[u+1]--;
			}
		}
	}
	for(int i=1;i<=cnt+cnt;++i) c[i]+=c[i-1];
	for(int i=1;i<=n;++i){
		write(c[a_id[i]]+c[cnt+a_id[i]]);
		putchar('\n');
	}
}

```
