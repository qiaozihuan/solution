糖糖。

设 $i$ 的 rating 为 $a_i$。考虑 $w_j$ 最小的 $(u_j,v_j,w_j)$，如果 $a_{v_j}=w_j-1$ 那么有 $a_{u_j}<w_j-1$，$u_j$ 的入边 $<w_j$，矛盾。所以必定有 $a_{v_j}=w_j+1$。每次取出最小的 $v_j$ 没有染色的边 DFS 染色即可。

```cpp
void dfs(int u,int w){
	if(a[u]==w)return;
	if(a[u]!=-1)cout<<"NO\n",exit(0);
	a[u]=w;
	for(auto [v,w]:G[u]){
		if(w==a[u]||w==a[u]+1)cout<<"NO\n",exit(0);
		dfs(v,w>a[u]?w-1:w+1);
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cin>>n>>m;
	rep(i,1,n)a[i]=-1;
	vector<pair<int,int>> e;
	rep(i,1,m){
		int u,v,w;cin>>u>>v>>w;
		G[u].emplace_back(v,w);
		e.emplace_back(w+1,v);
	}
	sort(allc(e));
	for(auto [w,x]:e)if(a[x]==-1)dfs(x,w);
	cout<<"YES\n";
	rep(i,1,n)cout<<a[i]<<' ';cout<<'\n';
}
