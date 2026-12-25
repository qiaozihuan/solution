### P11904 [NHSPC 2023] C. 與自動輔助駕駛暢遊世界

很深刻呀？

先来考虑 DAG 怎么做，发现可以直接 dp 呀，然后你发现不太对，正着 dp 的后效性非常的严重，具体而言就是当前的分岔口 $v_1,v_2$ 由于你不知道它们后面会怎么走，你就不知道要不要支付代币。

那我们考虑倒过来，建反图，设 $f_u$ 表示 $u\to t$ 需要的最小花费，初值为 $f_t=0$ 其余的点为 $inf$。

考虑转移就是 $f_{u}=\min(\min_{\{u,v\}\in E}f_v+1,\max_{\{u,v\}\in E} f_v)$。

由于没有环，这个东西显然是对的，就是说我们可以容易得到它的转移顺序就是拓扑排序，而有环的情况我们是不容易得到它的转移顺序的。

考虑影响转移正确性的是环，那我们没有环不就对了吗？考虑缩点，那么我们就知道每个强连通的转移顺序了。

现在我们就只需要解决每个强连通内部的点即可。

考虑所有连向一个强连通的边，如果说我们设连入 SCC 内部的点为 $v_1,v_2...v_k$，那么我们就可以借此选出某一些点的 dp 值，不过这些 dp 值并不是最终的 dp 值。

我们设这些点的最大最小值为 $maxx,minn$。

考虑如果说我们的 $maxx=minn$，就是说你从哪里出去的代价都一样，那么我们有 $\forall u\in SCC \ f_u=minn$。

如果不同，不妨设该点为 $v$，连向的点为 $u$，我们得到 $f_u=f_v+1$，如何说明正确性？

考虑如果说其余所有离开该强连通分量的边 $\{x,y\}$，都有 $f_y>f_v$，我们容易说明如果我们从当前的位置出去一定是不劣的，因为你从其他位置出去的代价至少比 $f_v$ 大 $1$，那么我们不如直接用这个代价确定路线。

如果相同，那么它们是互不影响的，也就是说知道到达这些点我一定选择花费 $1$ 的代价离开该强连通分量。

于是此时我们就能逐步确定每个点的 $dp$ 值。

但是注意我们确定了一些 $dp$ 值后，我们就要重新缩点，因为去除这些确定了 $dp$ 值的点后，原来得强连通分量就有可能不再强连通了。

具体而言就是会分裂成多个强连通分量，而且它们直接存在转移的先后顺序，但是由于我们需要确保正确性，我们就必须按照顺序来，所以我们需要重新缩点得到正确的顺序。 

复杂度是 $O(n(n+m))$，可以通过。

::::info[Code]
```cpp
signed main()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		li[i]={u,v};
		mp[u].push_back(v);
		rmp[v].push_back(u);
	}
	cin>>st>>ed;
	for(int i=1;i<=n;i++) f[i]=inf;
	f[ed]=0,fl[ed]=1;
	while(!fl[st])
	{
		for(int i=1;i<=n;i++) dfn[i]=low[i]=stk[i]=0,in_stk[i]=0,bel[i]=0;
		for(int i=1;i<=tot;i++) scc[i].clear(),deg[i]=0;
		tot=0,tim=0,top=0;
		for(int i=1;i<=n;i++)
		{
			if(fl[i]) continue;
			if(!dfn[i]) tarjan(i);
		}
		for(int i=1;i<=m;i++)
		{
			int u=li[i].u,v=li[i].v;
			if(!bel[u]||!bel[v]) continue;
			if(bel[u]==bel[v]) continue;
			deg[bel[u]]++;
		}
		int loc=0;
		for(int i=1;i<=tot;i++)
			if(!deg[i])
			{
				loc=i;
				break;
			}
		int minn=inf,maxx=-inf,pos=-1;
		for(auto &u:scc[loc])
			for(auto &v:mp[u])
			{
				if(bel[v]==loc) continue;
				maxx=max(maxx,f[v]);
				if(f[v]<minn)
				{
					minn=f[v];
					pos=u;
				}
			}
		if(pos==-1)
		{
			for(auto &v:scc[loc]) f[v]=inf,fl[v]=1;
		}
		else if(minn==maxx)
		{
			for(auto &v:scc[loc]) f[v]=minn,fl[v]=1;
		}
		else f[pos]=minn+1,fl[pos]=1;
	}
	if(f[st]==inf) cout<<-1<<endl;
	else cout<<f[st]<<endl;
	return 0;
}
```
::::
