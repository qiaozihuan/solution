很好的 tarjan 练习题，但是我怎么又没有场切啊，我好菜 qwq。

首先暴力就是 dfs 枚举一个点能到达的点，然后建一遍反图再枚举一遍，最后看两次 dfs 能到达的点个数之和是否为 $n+1$，复杂度 $O(nm)$，期望得分 $30$。

观察数据范围后的提示：对于奇数编号测试点，保证给定的图没有**不同点数 $>1$ 的环**，容易想到缩点，变成一个 DAG 后处理。然后对每个点开一个 bitset，第 $i$ 位表示这个点能不能到达点 $i$。然后在缩点后的 DAG 上跑一遍拓扑排序，转移时把两个点的 bitset 按位或一下，拓扑排序后 bitset 中 $1$ 的个数就是该点能到达的点的个数，复杂度为 $O(\frac{nm}{w})$，期望得分 $60$。当然我赛时就是卡在了这里，只获得了 $60pts$。

发现如果一条路径上有分岔，那么这两条岔路上的点自然不可能互相到达。因此如果同时有两个入度为 $0$ 的点，那么这两个点不能互相到达。所以先拓扑排序一次得到每个点的拓扑序，然后按照拓扑序从大到小加边，每次加边更新一下其他点的入度情况和当前入度为 $0$ 的点的个数。如果入度为 $0$ 的点超过一个，则该点不能到达比他拓扑序大的所有点。然后再从小到大操作一次，得到比该点拓扑序小的所有点是否能到达该点，最后统计答案即可。

```cpp
//前面缩点部分省略，f[i]表示i属于的强连通分量编号
for(int i=1;i<=n;i++) for(int j:v[i]) if(f[i]!=f[j]) in[f[j]]++,G[f[i]].push_back(f[j]);
for(int i=1;i<=SCC;i++) if(!in[i]) q.push(i);
memset(dfn,0,sizeof(dfn));
cnt=0;
while(!q.empty())//预处理每个点的拓扑序
{
  int x=q.front();
  dfn[++cnt]=x;//dfn[i]表示拓扑序为i的点的编号
  q.pop();
  for(int y:G[x])
  {
    in[y]--;
    if(in[y]==0) q.push(y);
  }
}
sum=0;
memset(in,0,sizeof(in));
for(int i=SCC;i>=1;i--)
{
  //加入点dfn[i]
  for(int now:G[dfn[i]])//枚举该点能到达的点，更新入度
  {
    if(in[now]==0) sum--;
    in[now]++;
  }
  sum++;
  if(sum==1) vis1[dfn[i]]=1;
}
sum=0;
memset(in,0,sizeof(in));
for(int i=1;i<=SCC;i++) G[i].clear();
for(int i=1;i<=n;i++) for(int j:v[i]) if(f[i]!=f[j]) G[f[j]].push_back(f[i]);
//建反图再跑一遍
for(int i=1;i<=SCC;i++)
{
  for(int now:G[dfn[i]])
  {
    if(in[now]==0) sum--;
    in[now]++;
  }
  sum++;
  if(sum==1) vis2[dfn[i]]=1;
}
for(int i=1;i<=SCC;i++) if(vis1[i]&&vis2[i]) ans+=sz[i];
cout<<ans;
```
