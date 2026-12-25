验题人题解。

[其他题](https://www.luogu.com.cn/article/pyto8k88/)

# C - 无念无想，泡影断灭	

简化题意，即为查询断掉每个边之后最短路长短。建出最短路树，显然断非树边不影响答案。

当树边被断的时候，原树被分为两个连通块，而所有的横跨边都将可能出现在新的最短路上。所以我们让非树边贡献给树边，然后每条树边就是对所有能贡献到它的非树边的答案取最小值。而根据树上两点间路径唯一，非树边能作为横跨边的范围是两端点在树上的路径。故对于一非树边 $(u,v,w)$：
- 其对 $u$ 至 $\text{LCA}(u,v)$ 间各**边**的贡献为 $dis(1,v)+w+dis(u,n)$。
- 其对 $v$ 至 $\text{LCA}(u,v)$ 间各**边**的贡献为 $dis(1,u)+w+dis(v,n)$。

其中 $dis(i,j)$ 表示原图中 $i,j$ 两点间最短路。

此时预处理从 $1$ 出发的和从 $n$ 出发的最短路并拿树剖维护一下最短路树已经做完了。但其实可以直接对两个贡献取 $\min$ 然后丢掉整个路径上，也是对的，~~虽然我个人其实感觉没什么区别，因为树剖本身就得从两端点跳到 LCA~~。

为了方便维护，我们可以用每个点表示其连向其父亲的边，然后就可以转化到点上维护了。**但注意这样的话不能更新 LCA 了**。

大坨预警。笔者写了约 5KB。

:::success[代码]
```cpp
struct node{
	ll now,dis,lst,pos;
};
struct tree{
	ll ls,rs,mn;
};
bool operator <(node x,node y){
	return x.dis>y.dis;
}
ll n,m,diss[300010],dist[300010],u,v,w,vis[300010],lst[300010],ans[300010],is[300010],pos[300010],p;
ll top[300010],dfn[300010],dfr[300010],dep[300010],sz[300010],fa[300010][20],c[300010],pnt[300010];
vector<ll> aa[300010],bb[300010],a[300010],id[300010];
priority_queue<node> q;
tree t[600010];
ll getlca(ll x,ll y){
	if(dep[x]<dep[y]){
		swap(x,y);
	}
	while(dep[x]>dep[y]){
		x=fa[x][__lg(dep[x]-dep[y])];
	}
	if(x==y)return x;
	for(int i=__lg(dep[x]);i>=0;i--){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
bool cmp(ll x,ll y){
	return sz[x]>sz[y];
}
void dijkstra(){
	fill(diss,diss+n+1,1000000000000000000ll);
	fill(dist,dist+n+1,1000000000000000000ll);
	memset(vis,0,sizeof(vis));
	q.push({1,0,0,0});
	diss[1]=0;
	dist[n]=0;
	while(!q.empty()){
		node tmp=q.top();
		q.pop();
		if(vis[tmp.now])continue;
		vis[tmp.now]=1;
		lst[tmp.now]=tmp.lst;
		pos[tmp.now]=tmp.pos;
		for(int i=0;i<aa[tmp.now].size();i++){
			if(!vis[aa[tmp.now][i]]&&tmp.dis+bb[tmp.now][i]<diss[aa[tmp.now][i]]){
				diss[aa[tmp.now][i]]=tmp.dis+bb[tmp.now][i];
				q.push({aa[tmp.now][i],tmp.dis+bb[tmp.now][i],tmp.now,i});
			}
		}
	}
	memset(vis,0,sizeof(vis));
	q.push({n,0,0,0});
	while(!q.empty()){
		node tmp=q.top();
		q.pop();
		if(vis[tmp.now])continue;
		vis[tmp.now]=1;
		for(int i=0;i<aa[tmp.now].size();i++){
			if(!vis[aa[tmp.now][i]]&&tmp.dis+bb[tmp.now][i]<dist[aa[tmp.now][i]]){
				dist[aa[tmp.now][i]]=tmp.dis+bb[tmp.now][i];
				q.push({aa[tmp.now][i],tmp.dis+bb[tmp.now][i],tmp.now,i});
			}
		}
	}
	for(int i=2;i<=n;i++){
		a[i].push_back(lst[i]);
		a[lst[i]].push_back(i);
		fa[i][0]=lst[i];
		if(lst[i])is[id[lst[i]][pos[i]]]=1;
	}
}
void dfs1(ll now,ll lst){
	fa[now][0]=lst;
	sz[now]=1;
	dep[now]=dep[lst]+1;
	for(int i=0;i<a[now].size();i++){
		if(a[now][i]!=lst){
			dfs1(a[now][i],now);
			sz[now]+=sz[a[now][i]];
		}
	}
}
void dfs2(ll now,ll lst,bool istop){
	dfn[now]=(++p);
	pnt[dfn[now]]=now;
	if(istop)top[now]=now;
	else top[now]=top[lst];
	bool flg=0;
	sort(a[now].begin(),a[now].end(),cmp);
	for(int i=0;i<a[now].size();i++){
		if(a[now][i]!=lst){
			if(!flg){
				dfs2(a[now][i],now,0);
				flg=1;
			}
			else dfs2(a[now][i],now,1);
		}
	}
	dfr[now]=p;
}
void build(ll now,ll l,ll r){
	t[now].mn=1000000000000000000ll;
	if(l==r){
		return ;
	}
	ll mid=(l+r>>1);
	t[now].ls=p;
	build(p++,l,mid);
	t[now].rs=p;
	build(p++,mid+1,r);
}
void chkmin(ll now,ll l,ll r,ll L,ll R,ll x){
	if(l>=L&&r<=R){
		t[now].mn=min(t[now].mn,x);
		return ;
	}
	ll mid=(l+r>>1);
	if(R<=mid){
		chkmin(t[now].ls,l,mid,L,R,x);
	}
	else if(L>mid){
		chkmin(t[now].rs,mid+1,r,L,R,x);
	}
	else{
		chkmin(t[now].ls,l,mid,L,mid,x);
		chkmin(t[now].rs,mid+1,r,mid+1,R,x);
	}
}
ll query(ll now,ll l,ll r,ll x){
	if(l==r){
		return t[now].mn;
	}
	ll mid=(l+r>>1);
	if(x<=mid){
		return min(t[now].mn,query(t[now].ls,l,mid,x));
	}
	else{
		return min(t[now].mn,query(t[now].rs,mid+1,r,x));
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin>>n>>m;
	for(int i=0;i<m;i++){
		cin>>u>>v>>w;
		aa[u].push_back(v);
		bb[u].push_back(w);
		id[u].push_back(i);
		aa[v].push_back(u);
		bb[v].push_back(w);
		id[v].push_back(i);
	}
	fa[1][0]=1;
	dijkstra();
	if(diss[n]==1000000000000000000ll){
		for(int i=0;i<m;i++){
			cout<<"T_T"<<endl;
		}
		return 0;
	}
	dfs1(1,1);
	dfs2(1,1,1);
	for(int i=1;i<20;i++){
		for(int j=1;j<=n;j++){
			fa[j][i]=fa[fa[j][i-1]][i-1];
		}
	}
	p=2;
	build(1,1,n);
	for(int i=1;i<=n;i++){
		for(int j=0;j<aa[i].size();j++){
			if(dep[i]<dep[aa[i][j]]){
				continue;
			}
			if(!is[id[i][j]]){
				ll v=i,w=aa[i][j],z=min(diss[i]+dist[aa[i][j]]+bb[i][j],dist[i]+diss[aa[i][j]]+bb[i][j]);
				ll lca=getlca(v,w);
				ll now=v;
				while(1){
					if(top[now]==top[lca]){
						if(now!=lca)chkmin(1,1,n,dfn[lca]+1,dfn[now],z);
						break;
					}
					else chkmin(1,1,n,dfn[top[now]],dfn[now],z);
					now=fa[top[now]][0];
				}
				now=w;
				while(1){
					if(top[now]==top[lca]){
						if(now!=lca)chkmin(1,1,n,dfn[lca]+1,dfn[now],z);
						break;
					}
					else chkmin(1,1,n,dfn[top[now]],dfn[now],z);
					now=fa[top[now]][0];
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<aa[i].size();j++){
			if(dep[i]>dep[aa[i][j]]){
				continue;
			}
			ans[id[i][j]]=diss[n];
		}
	}
	ll now=n;
	while(now!=1){
		ans[id[lst[now]][pos[now]]]=query(1,1,n,dfn[now]);
		now=lst[now];
	}
	for(int i=0;i<m;i++){
		if(ans[i]==1000000000000000000ll){
			cout<<"T_T"<<endl;
			continue;
		}
		cout<<ans[i]<<endl;
	}
	return 0;
}
```
:::

# 视频题解

![](bilibili:BV1oxHJzXEtH)
