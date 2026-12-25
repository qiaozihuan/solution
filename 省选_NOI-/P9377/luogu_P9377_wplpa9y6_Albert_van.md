容易想到加辅助点建图直接最短路。稍微做一些尝试，发现只加 $n=2^k$ 甚至 $k$ 个点是无法满足要求的。考虑加 $nk$ 个点，$(u,j)$ 表示当前在 $u$，这一次传送已经修改了 $j$ 位。保留原图 $m$ 条边，连边 $u\to (u,0),(u,j)\to (u\oplus 2^i,j+1)$（边权均为 $0$），$(u,j)\to u$ 边权 $a_j$。问题来了，一个位置 $i$ 可能被修改两次。

考虑再阔一点，直接加 $nk^2$ 个辅助点，$(u,i,j)$ 表示当前在 $u$，现在考虑第 $i$ 位，这一次传送已经修改了 $j$ 位。这允许我们不重复地枚举 $i$。连边

- $u\to(u,0,0)$
- $(u,i,j)\to(u\oplus 2^i,i+1,j+1)$
- $(u,i,j)\to(u,i+1,j)$
- $(u,k,j)\to u$，边权 $a_j$

加原图 $m$ 条边跑最短路即可。然而该图边数 $\mathcal O(nk^2)$，Dij 复杂度 $\mathcal O(nk^3)$ 无法接受。

考虑边权不为 $0$ 的边只有 $\mathcal O(nk)$ 条。这启发我们对辅助点部分的求解过程做出优化。具体地，对于原图点 $u$，暴力搜出它能**不经过其它原图点**到达的所有辅助点，拿 $f_u+a_j$ 直接更新接下来的原图点即可。搜的过程中对辅助点做上标记，遇到标记过的点就不继续搜。正确性显然，dij 是基于贪心的。

于是复杂度降为 $\mathcal O(nk\log(nk)+nk^2)=\mathcal O(nk^2)$。

```cpp
void dij(int s){
	memset(f,63,sizeof(f));
	q.push((nod){s,f[s]=0});
	while(!q.empty()){
		int now=q.top().x;q.pop();if(vis[now]) continue;
		vis[now]=1;for(auto[v,w]:vc[now]) if(f[now]+w<f[v]) q.push((nod){v,f[v]=f[now]+w});
		qx.push((xzr){now,0,0});while(!qx.empty()){
			auto[u,i,j]=qx.front();qx.pop();
			vix[i][j][u]=1;if(i==k){
				if(f[now]+a[j]<f[u]) q.push((nod){u,f[u]=f[now]+a[j]});
				continue;
			}
			if(!vix[i+1][j][u]) qx.push((xzr){u,i+1,j});
			if(!vix[i+1][j+1][u^(1<<i)]) qx.push((xzr){u^(1<<i),i+1,j+1});
		}
	}
}
```
