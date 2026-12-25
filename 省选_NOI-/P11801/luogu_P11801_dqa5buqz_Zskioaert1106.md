题目传送门：[P11801 【MX-X9-T5】『GROI-R3』Star Trip](https://www.luogu.com.cn/problem/P11801)

模拟赛 T2，推完所有然后卡在最小生成树上了？？

### 题目分析

称遇到一个新的前缀 $\max$ 为被刺激了一次。那显然在只刺激 $k$ 次的情况下 $s$ 可达连通块大小随 $k$ 单调增。贪心方法是从连通块外边缘选最大的点 $to_s$，显然最初的选点 $to^0_s$ 就是所有与 $s$ 相连的点中最大的，记为 $mx_s$。

我们记 $s$ 刺激 $k$ 次后，边缘选的最大点是 $to^k_i$，那从 $to^k_i$ 再刺激一次得到的就是 $to^{k+1}_i$。

由此我们可以预处理出每个点的 $to^0$，方法是用并查集加边维护。当加入了两端点都在 $[1,i]$ 之间的所有边时，可以得到关于点 $i$ 的 $to^0$ 就是 $i$ 所在连通块内所有点 $mx$ 的最大值。这个好做，每次合并将 $mx$ 较小的集合接到 $mx$ 较大的集合即可。

发现这个 $to$ 是可以倍增的。用 $to^k_i$ 和 $to^k_{to^k_i}$ 可以倍增到 $to^{2k}_i$，然后就只剩判定此时 $t$ 能不能通过不超过 $to^x_i$ 的点到达了。这个等于是[货车运输](https://www.luogu.com.cn/problem/P1967)（注意本题需要算上 LCA 本身）。你建出来最小生成树然后看 $s,t$ 之间的路径 $\max$ 是否不超过 $to^x_i$ 即可。

### 代码实现

```cpp
for(int u,v;m--;){
  cin>>u>>v;
  if(u==v)continue;
  if(u<v)swap(u,v);
  e[u].push_back(v);
  mx[v]=max(mx[v],u);
}
for(int i=1;i<=n;i++)f[i]=i;
for(int i=1;i<=n;i++){
  for(int j:e[i]){
    int x=find(i),y=find(j);
    if(x==y)continue;
    e1[i].push_back(j),e1[j].push_back(i);
    if(mx[x]>mx[y])swap(x,y);
    f[x]=y;
  }
  to[0][i]=mx[find(i)];
}
dfs(1);
for(int i=1;i<=lg[n];i++)
  for(int j=1;j<=n;j++)
    to[i][j]=to[i-1][to[i-1][j]], // 边缘选点
    fa[i][j]=fa[i-1][fa[i-1][j]], // 祖先
    w[i][j]=max(w[i-1][j],w[i-1][fa[i-1][j]]); // 路径 max
while(q--){
  int s,t,lim,ans=1;
  cin>>s>>t;
  lim=get(s,t); // 倍增求路径 max
  if(s<lim){
    ans++;
    for(int i=lg[n];i>=0;i--)
      if(to[i][s]<lim)s=to[i][s],ans+=1<<i;
  }
  cout<<ans<<'\n';
}
```

[AC 记录](https://www.luogu.com.cn/record/308558700)。
