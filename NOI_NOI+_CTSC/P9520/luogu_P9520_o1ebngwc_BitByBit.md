双倍经验 https://www.luogu.com.cn/problem/P13921

不难发现如果 $x$ 的起点在 $y$ 的路径上则 $x$ 必须比 $y$ 先走，如果 $x$ 的终点在 $y$ 的路径上则 $y$ 必须比 $x$ 先走。（否则一定会撞上，详细的证明可以看[这里](https://www.luogu.com.cn/article/0j0s14pz)）。

那么对每对 $x$ 必须比 $y$ 先走的 $(x,y)$，连边 $x \rightarrow y$，然后跑拓扑排序，如果有环就无解，否则有解。

考虑优化，用树链剖分把每条路径剖成 $\Omicron(\log n)$ 条重链，每条重链的 dfn 对应一段连续的区间，可以线段树优化建图。

建两棵树 $A,B$ 分别表示起点的约束和终点的约束。在 $A$ 上人 $x$ 向其路径的起点连边，路径上其他点向 $x$ 连边；在 $B$ 上反过来，人 $x$ 的路径的终点向 $x$ 连边，$x$ 向路径上其他点连边：分别表示以上约束条件。

代码：

```
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	START_MULTITEST
	cin>>n;
	for(int i=1;i<=n;i++)Tree[i].clear();//原树边
	for(int i=1;i<=n<<3;i++)Adj[i].clear();//新图的边
	for(int i=1;i<=n-1;i++)
	{
		int x,y;
		cin>>x>>y;
		Tree[x]+=y;Tree[y]+=x;
	}
	dfn=0;
	fill(Son+1,Son+n+1,0);
	dfs(1,0);
	hld(1,1);//树链剖分
	SegtG.resize(n<<1);
	SegtG.build_up();
	SegtG.build_down();//线段树优化建图
	cin>>m;
	auto add1=[&](int p,int s,int t)//跳重链
	{
		if(s==t)return;
		auto jump=[&](int x,int dep)
		{
			while(Dep[Top[x]]>=dep)
			{
				SegtG.add_rtop(p,Dfn[Top[x]],Dfn[x],0);
				x=Fa[Top[x]];//range to point
			}
			if(Dep[x]>=dep)SegtG.add_rtop(p,Dfn[x]-(Dep[x]-dep),Dfn[x],0);
		};
		int a=lca(s,t);
		if(a!=s)jump(t,Dep[a]),jump(Fa[s],Dep[a]);
		else jump(t,Dep[a]+1);
	};
	auto add2=[&](int p,int s,int t)
	{
		if(s==t)return;
		auto jump=[&](int x,int dep)
		{
			while(Dep[Top[x]]>=dep)
			{
				SegtG.add_ptor(p,Dfn[Top[x]]+n,Dfn[x]+n,0);
				x=Fa[Top[x]];//point to range
			}
			if(Dep[x]>=dep)SegtG.add_ptor(p,Dfn[x]-(Dep[x]-dep)+n,Dfn[x]+n,0);
		};
		int a=lca(s,t);
		if(a!=t)jump(Fa[t],Dep[a]),jump(s,Dep[a]);
		else jump(s,Dep[a]+1);
	};
	for(int i=1;i<=m;i++)
	{
		int s,t;
		cin>>s>>t;
		Adj[i+SegtG.v]+=Dfn[s];
		Adj[Dfn[t]+n]+=i+SegtG.v;
		add1(i+SegtG.v,s,t);
		add2(i+SegtG.v,s,t);
	}
	if(topological_sort(SegtG.v+m))cout<<"Yes\n";//拓扑排序找是否有环
	else cout<<"No\n";
	END_MULTITEST
	return 0;
}
```
