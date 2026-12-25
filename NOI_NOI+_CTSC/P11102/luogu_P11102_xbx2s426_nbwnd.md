### P11102 [ROI 2022] 搬货 (Day 2)

首先我觉得最关键的应该是不要考虑把货物放下，这样会大大的增加思考量，直接思考在状态不变的情况下转移。

例如我们需要从 $u\to v$ 发现首先你需要一个点 $x$ 作为货物的中转点，然后考虑我们需要在 $v$ 举起来，那么就还需要一条路径 $P$ 使得 $u\to v$ 不需要经过 $x$。

这不就是点双吗，那么就是对于在同一个点双内的两个点，如果他们侑公共的邻居，那么说明我们可以直接花费 $2$ 的代价直接转移。

那么我们就能得到一个 $O(n^2)$ 条边的图。

套路地考虑优化，发现每条边只和中间的中转点有关，我们新建一个点 $x'$ 把 $u\to v$ 的边拆为 $u\to x\to v$，那么我们的边数就变为 $O(n)$ 的了。

然后你直接暴力遍历每个点双内的每个点，以及它相邻的边显然会炸，经典的解法就是直接利用边栈求点双。

时间复杂度 $O(n)$。

::::info[Code]
```cpp
void tarjan(int u,int last)
{
	stk[++top]=u;
	low[u]=dfn[u]=++tim;
	for(int i=h[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(i==(last^1)) continue;
		if(!dfn[v])
		{
			stkl[++topl]={i,{u,v}};
			tarjan(v,i);
			low[u]=min(low[u],low[v]);
			if(low[v]>=dfn[u])
			{
				int now;
				cnt++;
				do
				{
					now=stk[top--];
					scc[cnt].push_back(now);
				}while(now!=v);
				scc[cnt].push_back(u);
				do
				{
					now=stkl[topl].first;
					sccl[cnt].push_back(stkl[topl].second);
					topl--;
				}while(now!=i);
			}
		}
		else if(dfn[v]<dfn[u])
		{
			stkl[++topl]={i,{u,v}};
			low[u]=min(low[u],dfn[v]);
		}
	}
}

void bfs()
{
	queue<int> q;
	q.push(1);
	dis[1]=0;
	while(!q.empty())
	{
		int u=q.front();
		q.pop();
		for(auto &v:mp[u])
		{
			if(dis[v]!=-1) continue;
			dis[v]=dis[u]+1;
			q.push(v);
		}
	}
}

void solve()
{
	cin>>n>>m;
	clear();
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	for(int i=1;i<=n;i++)
		if(!dfn[i]) tarjan(i,0);
	for(int i=1;i<=cnt;i++)
	{
		for(auto &v:scc[i])	p[v]=++tot;
		for(auto &l:sccl[i])
		{
			int u=l.first;
			int v=l.second;
			mp[u].push_back(p[v]);
			mp[p[v]].push_back(u);
			mp[v].push_back(p[u]);
			mp[p[u]].push_back(v);
		}
	}
	bfs();
	for(int i=2;i<=n;i++) cout<<dis[i]<<" ";
	cout<<endl;
}

signed main()
{
	memset(h,-1,sizeof h);
	memset(dis,-1,sizeof dis);
	int T=1;
	cin>>T;
	while(T--)
		solve();
	return 0;
}
```
::::
