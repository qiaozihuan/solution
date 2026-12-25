[P4745 [CERC2017] Gambling Guide](https://www.luogu.com.cn/problem/P4745)。

题意：

> 无向图上随机游走，每次确定游走方向后可以选择不游走。求最优决策下从 $1$ 到 $n$ 的期望步数。

考虑设 $f_u$ 表示 $u$ 游走到 $n$ 的期望步数。$f_n=0$。

容易列出方程 $f_u=1+\frac{1}{deg_u}\sum \min(f_u,f_v)$。

考虑 $n$ 的一个邻域的点 $u$。

$deg_u=1$ 就是 $f_u=1$。对于 $deg_u=2$，假如除了 $n$ 以外的那个点 $v$ 不在 $n$ 邻域里，那么显然我们不会选择去游走那边。

同理，如果 $v$ 在 $n$ 里且 $deg_v>2$，那游走到 $v$ 一定会劣。

这启发我们考虑 $n$ 邻域的度数最小值 $mn$。邻域所有 $deg_u=mn$ 的点的 $f_u$ 一致且都可以视为保留原地。所以 $f_u=mn$。然后把求出 $f_u$ 的点并一起形成集合 $S$，$S$ 始终是一个连通块。

考虑下一步转移。结合上面的思路，考虑一个点 $u$ 与 $S$ 相邻且最优决策是除了游走到 $S$ 否则原地踏步。

综上我们可以提出一个算法：用 $S$ 表示 $f$ 已知的点，初始 $S=\{n\}$。其余点的权值定义为：选到 $f$ 未知的点就原地不动，选到 $f$ 已知的点就游走，解出来的期望。每次选权值最小的扩展。

接下来直接模拟即可。注意到可以化简为 $f_u=\frac{deg_u+\sum f_v}{cnt}$，其中 $cnt$ 是邻域中 $f_v$ 已知的点数，上面 $\sum f_v$ 也只考虑已知。时刻用 `set` 维护 $S$ 邻域中的所有点（非邻域 $cnt=0$ 不转移）的权值，每次加入一个点后把它邻域的点删除，修改权值后重新加入即可。

当然，注意到对于已知的点满足 $f_v\le f_u$，所以上面的 $f_u$ 一定在变小。直接优先队列，多加一个 $vis$ 判断 $u$ 是否松弛过了即可。发现和 dij 的实现很像。

复杂度 $O(m\log m)$，部分代码如下：

```cpp
int n,m,deg[N],cnt[N];
vector<int>G[N];
double f[N],sum[N];
bl vis[N];
std::priority_queue<pair<double,int>,vector<pair<double,int> >,greater<pair<double,int> > >q;
signed main(){
	n=read(),m=read();
	for(int i=1,u,v;i<=m;i++){
		u=read(),v=read();
		G[u].pb(v),G[v].pb(u);
		++deg[u],++deg[v];
	}
	f[n]=0;
	q.push(make_pair(0,n));
	while(!q.empty()){
		int u=q.top().se;q.pop();
		if(u==1)break;
		if(vis[u])continue;vis[u]=1;
		for(int v:G[u])if(!vis[v]){
			++cnt[v],sum[v]+=f[u];
			f[v]=(deg[v]+sum[v])/cnt[v];
			q.push(make_pair(f[v],v));
		}
	}
	printf("%.7lf",f[1]);
	return 0;
}
```

---

关于本算法的正确性：可以说明每次扩展的点都是 $f$ 最小的点，而一个游走方向变优显然不劣，故算法成立。
