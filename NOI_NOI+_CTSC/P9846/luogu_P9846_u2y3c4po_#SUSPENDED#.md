派蒙可爱捏！但是没有芙芙可爱！


---

Solution：

考虑一个很有用的问题。

假如钦定 $u$ 到 $v$ 的路径为直径，如何让直径最长？

那么现在这个问题就变为：选择一个起点开始向左右扩展，没扩展一个点就会多出一些无关的边用来存放不需要的 $a_i$，每次的 $a_i$ 可以选择被留下，也可以选择不要；留下就会往左或者往右扩展一个点，扔掉的话需要保证当前无关的边还没有被用完。

设 $u$ 到 $v$ 的路径长为 $L$，第 $i$ 个点能够提供 $b_i$ 个无关的边，$f_{l,r,i}$ 表示用掉了前 $i$ 条边，当前扩展到了区间 $[l,r]$ 的答案。可以写出如下转移式：

$$f_{l,r,i} = \max \begin{cases} f_{l-1,r,i-1}+a_i & l<r \\ f_{l,r-1,i-1}+a_i & l<r \\ f_{l,r,i-1} & r-l+\sum\limits^r_{i=l}b_i \geq i \end{cases}$$

答案就是 $f_{1,L,n}$。枚举 $u,v$ 然后 dp，时间复杂度 $O(n^5)$，无法通过。

考虑怎样把区间 dp 搬到树上做。由于每次端点可以向任意一个相邻点扩展，扩展方向不同，可用的无关边就不同，所以需要想办法把扩展的方向计入状态。

设 $nxt_{a,b}$ 表示从 $a$ 往 $b$ 的方向走时 $a$ 的下一个点，$f_{u,v,i,k}(k\in \left\{0,1,2,3\right\})$ 用以维护更多的信息：

1. 其中 $k=0$ 时表示不会再往两侧拓展时， $u$ 到 $v$ 的最大长度。
2. $k=1$ 时表示会往 $u$ 扩展，不会往 $v$ 扩展时， $nxt_{u,v}$ 到 $v$ 的最大长度。
3. $k=2$ 时表示会往 $v$ 扩展，不会往 $u$ 扩展时， $u$ 到 $nxt_{v,u}$ 的最大长度；
4. $k=3$ 时表示 $nxt_{u,v}$ 到 $nxt_{v,u}$ 的最大长度，并且之后会往 $u,v$ 扩展。

转移是类似且容易的。

最后注意，要按路径长度从小到大算。

时间复杂度 $O(n^3)$，跑的挺快。



---

Main code：

```cpp
void dfs(int u, int fa) {
	siz[u] = 1;
	for(auto &v : G[u]) {
		if(v == fa) continue;
		dfs(v, u);
		siz[u] += siz[v];
	}
}
void dfs2(int u, int fa, int x, int y) {
	sum[x][u][0] = n;
	sum[x][u][1] = siz[y] - 1;
	sum[x][u][2] = siz[u] - 1;
	sum[x][u][3] = siz[y] - siz[u] - 1;
	dis[x][u] = dis[x][fa] + 1, nxt[x][u] = y;
	for(auto &v : G[u]) {
		if(v == fa) continue;
		dfs2(v, u, x, y);
	}
}
void solve() {
	n = read();
	for(int i = 1; i <= n; i++) a[i] = read();
	for(int i = 1; i <= n + 1; i++) G[i].clear();
	for(int i = 1; i <= n; i++) {
		int u = read(), v = read();
		G[u].eb(v), G[v].eb(u);
	}
	for(int u = 1; u <= n + 1; u++) {
		dfs(u, 0);
		for(auto &v : G[u]) dfs2(v, u, u, v);
	}
	for(int u = 1; u <= n + 1; u++) 
		for(int v = 1; v <= n + 1; v++) 
			for(int i = 0; i <= n; i++) 
				memset(f[u][v][i], -0x3f, sizeof f[u][v][i]);
	for(int u = 1; u <= n + 1; u++) 
		for(int i = 1; i <= n; i++) f[u][u][i][0] = 0;
  	for(int d = 1; d <= n; ++d) 
  		for(int u = 1; u <= n + 1; u++) 
	  		for(int v = 1; v <= n + 1; v++) 
		  		if(dis[u][v] == d) {
	    			if(d == 1) {
	      				int mx = 0;
	      				for(int i = 0; i <= n; i++) mx = max(mx, a[i]), f[u][v][i][0] = mx;
	      				for(int i = 0; i <= sum[u][v][1]; i++) f[u][v][i][1] = 0;
	      				for(int i = 0; i <= sum[u][v][2]; i++) f[u][v][i][2] = 0;
	    			} 
					else {
				      	if(d == 2) f[u][v][0][3] = 0;
				      	for(int i = 1; i <= n; i++) {
				        	f[u][v][i][0] = max(f[u][v][i - 1][0], max(f[u][v][i - 1][1], f[u][v][i - 1][2]) + a[i]);
				        	f[u][v][i][1] = f[u][v][i - 1][3] + a[i];
				        	if(sum[u][v][1] >= i) f[u][v][i][1] = max(f[u][v][i][1], f[u][v][i - 1][1]);
				        	f[u][v][i][2] = f[u][v][i - 1][3] + a[i];
				        	if(sum[u][v][2] >= i) f[u][v][i][2] = max(f[u][v][i][2], f[u][v][i - 1][2]);
				        	f[u][v][i][3] = max(f[u][nxt[v][u]][i - 1][3], f[nxt[u][v]][v][i - 1][3]) + a[i];
				        	if(sum[u][v][3] >= i) f[u][v][i][3] = max(f[u][v][i][3], f[u][v][i - 1][3]);
				      	}
	    			}
	  			}
	LL ans = 0;
	for(int u = 1; u <= n + 1; u++) 
		for(int v = 1; v <= n + 1; v++) 
			ans = max(ans, f[u][v][n][0]);	
	printf("%lld\n", ans);
}
```
