知道最短路树但是没做过任意一道例题导致的模拟赛 T4 只能乱搞做法得分远小于预计得分 ./ll。

$n ,m \le 200$
---

考虑枚举边 $i$ 和 $j$，替换后最短路即可，时间复杂度 $\mathcal O(m^3 \log n)$。

$n ,m \le 2000$
---

考虑枚举 $i$，显然 $j$ 要选编号大于 $i$ 的边权最大的边，我们只关心这个边权，记作 $suf_i$，那么 $j$ 的边权即为 $suf_{i + 1}$，所以预处理即可。

时间复杂度为 $\mathcal O(m^2 \log n)$。

$m = n - 1$
---

此时是一棵树，考虑找出 $1\rightsquigarrow n$ 的唯一路径，找到路径上编号最小的编号 $Mn$，用 $suf_{Mn + 1}$ 替代即可。

我们发现不用重新最短路，记原 $1\rightsquigarrow n$ 最短路为 $d$，那么答案即为 $d + suf_{Mn + 1}$。

$m = n$
---

此时最坏情况有 $2$ 条路径，假设路径长度为 $d_1 ,d_2$（$d_1 \le d_2$）。

- 仍然找 $d_1$ 上的 $Mn$ 但是不与 $d_2$ 相交的边的最小编号，此时答案为 $\min\{d_1 + suf_{Mn + 1} ,d_2\}$。

- 记 $d_1$ 和 $d_2$ 相交的部分最小编号为 $Mn'$，那么此时答案为 $\min\{d_1 + suf_{Mn' + 1} ,d_2 + suf_{Mn' + 1}\}$。

两者的 $\max$ 即为答案。

$n ,m \le 3\times 10^5$
---

由上面的启发，启发我们提出一条最短路出来。

由此可以建最短路树康康，记最短路树 $T = (V' ,E')$，原图 $G = (V ,E)$。

对于一条 $(u ,v) \in E ,(u ,v) \notin E'$，不妨令 $dep_u < dep_v$，同时我们枚举 $1\rightsquigarrow n$ 最短路上的一条边 $i$。

此时对于最短路上的一条边 $i$，有两种路径：

- $1\rightsquigarrow n$ 的路径上一边用 $suf_{i + 1}$ 复制：$dis_n + suf_{i + 1}$。
- $1 \rightsquigarrow u \rightarrow v \rightsquigarrow n$：钦定这条路径不经过 $i$（$i$ 被复制了，考虑另外的路径），$dis_u + w(u ,v) + dis(v ,n)$，$dis(v ,n)$ 从 $n$ 开始跑最短路即可得到。

我们记 $u ,v$ 分别与 $1\rightsquigarrow n$ 最短路径相交的最深节点为 $x ,y$，那么路径 $1 \rightsquigarrow u \to v \rightsquigarrow n $ 即为 $1 \rightsquigarrow x \rightsquigarrow u \to v \rightsquigarrow y \rightsquigarrow n$。

由于不经过 $i$，此时有 $dep_x < dep_u < dep_v < dep_y$。

根据深度，我们用 multiset 维护可删堆即可，记堆的堆顶为 $v$（小根堆），答案即为 $\min \{ dis_n + suf_{i + 1} ,v\}$ 的最大值。

:::success[实现]
```cpp
inline int dij(int s ,int *dis ,int op){
	up(i ,1 ,n) dis[i] = inf ,vis[i] = 0 ; 
	dis[s] = 0 ; q.push(Mp(0 ,s)) ;
	while(!q.empty()){
		int u = q.top().sec;
		q.pop(); 
		if(vis[u]) continue;
		vis[u] = 1;
		for(auto i : edge[u]){
			int v = i.v ,w = i.w ,id = i.id;
			if(dis[v] > dis[u] + w){
				dis[v] = dis[u] + w;
				if(op) fath[v] = u ;
				q.push(Mp(dis[v] ,v));
			}
		}
	} return dis[n];
}

namespace lolcrying {
	
	signed main(){
		
		n = read() ,m = read();
		up(i ,1 ,m){
			int u = read() ,v = read() ,w = read();
			edge[u].push_back((node){u ,v ,w ,i}) ;
			edge[v].push_back((node){v ,u ,w ,i}) ;
			e[i] = w;
		}
		
		dn(i ,m ,1) suf[i] = max(suf[i + 1] ,e[i]);
		
		dij(1 ,dis1 ,1) ,dij(n ,dis2 ,0);
		
		int p = n ;
		up(i ,1 ,n) vis[i] = 0 ;
		
		int idx = 0 ;
		while(p) {
			nearest[p] = p ,vis[p] = 1 ,path[++ idx] = p ,p = fath[p];
		}
		up(i ,1 ,idx >> 1) swap(path[i] ,path[idx - i + 1]);
		
		up(i ,2 ,n){
			int j = i ;
			while(!nearest[j]) sta[++ tp] = j ,j = fath[j];
			while(tp) nearest[sta[tp]] = nearest[j] ,-- tp;
		}
		
		p = n ,dep[n] = idx;
		while(p){
//			cout << p << endl;
			for(auto i : edge[p]){
				int v = i.v ,id = i.id;
				if(v ^ fath[p]) continue;
				ver[v] = id ,dep[v] = dep[p] - 1;
				break; 
			}
			p = fath[p];
		}
		
		up(u ,1 ,n){
			for(auto val : edge[u]){
				int v = val.v ,w = val.w;
				if(fath[u] == v || fath[v] == u || nearest[u] == nearest[v] || dep[nearest[u]] > dep[nearest[v]]) continue;
				vec1[dep[nearest[u]]].push_back(dis1[u] + w + dis2[v]);
				vec2[dep[nearest[v]]].push_back(dis1[u] + w + dis2[v]);
			}
		}
		
		multiset <int> st;
		int ans = 0;
		up(i ,1 ,idx - 1){
			for(auto v : vec1[i]) st.insert(v);
			for(auto v : vec2[i]) st.erase(st.lower_bound(v));
			int res1 = dis1[n] + suf[ver[path[i]] + 1] ,res2 = (!st.empty() ? *st.begin() : (int)inf);
			ans = max(ans ,min(res1 ,res2));
		} writeln(ans);
		
		return 0 ; 
	}
}
```
:::
