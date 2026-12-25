### 基本定义

1. 定义名词“网络”为 $G=(V,E)$，其中 $V$ 是点集， $E$ 为边集。
2. 对于一条边 $u\to v$，$c(u,v)$ 为其容量，$f(u,v)$ 为其流量，**流量必须不大于容量**。
3. 对于 $G=(V,E)$，令 $s\in V$ 为其**源点**， $t\in V$ 为其**汇点**。
4. 特殊地，$s$ 无入度， $t$ 无出度。
5. 对于任意点 $u\in V$，定义其净流量为所有流入减所有流出。
6. **流守恒**：对于除了 $s$ 或 $t$ 的任意点，其净流量为 $0$。
7. 定义一个点的**剩余流量**为其容量减流量。
8. 定义剩余流量不为 $0$ 的边组成的图为**残留网络**。
9. 对于 $G=(V,E)$，其整张网络的流为源点流出的量。

## 最大流

### 定义

1. **增广路**：注意到只要残留网络中只要有一条 $s\to t$ 的路径，就可以对路径上的流量都增加而不违背流守恒与流量不大于容量的限制，这条路就叫增广路。

2. **反向边**：注意到如果我们单纯找到增广路就增广显然是一个伪的贪心，所以考虑让其能自然地反悔。

   我们令 $u\to v$ 的反向边 $v\to u$ 的 $f(v,u)=-f(u,v),c(v,u)=0$，于是正向边剩余流量的减少就是反向边流量的增加，反之亦然。

   不难发现**反向边的增广**就能**抵消正向边的操作**，并且**只要进行增广**，**图的流肯定会变大**，于是就可以通过反向边的思路求最大流。

这里挂一张 OIwiki 的图：

   ![img](https://oi-wiki.org/graph/flow/images/flow2.png)

### Dinic

Dinic 的本质是对暴力的优化。

#### 朴素 Dinic

考虑增广前对图按找到 $s$ 的距离进行分层，每次只增广最短的增广路。

具体地，通过 bfs 对图分层后用 dfs 找增广路。
```cpp
bool bfs(){
	for(int i=1;i<=n;i++){
		dep[i]=0;
	}
	while(!q.empty()) q.pop();
	q.push(s);
	dep[s]=1;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].w;
			if(w>0&&dep[v]==0){
				dep[v]=dep[x]+1;
				if(v==t){
					return 1;
				}
				q.push(v);
			}
		}
	}
	return 0;
} 
int dfs(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=head[x];i;i=e[i].nxt){
		int v=e[i].to,w=e[i].w;
		if(w>0&&dep[v]==dep[x]+1){
			int t=dfs(v,min(rest,w));
			rest-=t;
			e[i].w-=t;
			e[i^1].w+=t;
		}
	}
	return flow-rest;
}
```
#### 完全体 Dinic

朴素 Dinic 确实强悍，但还是太暴力了，所以我们考虑进行优化。

##### 当前弧优化

这个最重要，能直接把复杂度降为 $O(n^2m)$，证明~~不会~~略。

注意到对节点 $u$ dfs 时我们肯定将当前边之前的边都增广到了极限，没有继续增广的价值，所以对于 dfs 到任意一条边后都将起点的 $head$ 更新到当前边。

##### 剩余流量判断

显然有：如果上一层节点传递的流量已经消耗完了，就不用再进行 dfs。

##### 无用节点删除

如果我们将一些流量传给下一层节点，但是下一层节点返回的流量为 0，意味着这个节点无法再进行增广，我们将它删除，这个正确性也挺显然的。

具体地，可以把其放到第 0 层。

```cpp
bool bfs(){
	for(int i=1;i<=n;i++){
		dep[i]=0;lead[i]=head[i];
	}
	while(!q.empty()) q.pop();
	q.push(s);
	dep[s]=1;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].w;
			if(w>0&&dep[v]==0){
				dep[v]=dep[x]+1;
				if(v==t){
					return 1;
				}
				q.push(v);
			}
		}
	}
	return 0;
} 
int dfs(int x,int flow){
	if(x==t) return flow;
	int rest=flow;
	for(int i=lead[x];i&&rest;i=e[i].nxt){
		lead[x]=i;
		int v=e[i].to,w=e[i].w;
		if(w>0&&dep[v]==dep[x]+1){
			int t=dfs(v,min(rest,w));
			if(!t) dep[v]=0;
			rest-=t;
			e[i].w-=t;
			e[i^1].w+=t;
		}
	}
	return flow-rest;
}
```
### ISAP

完全体 Dinic 确实强悍，但维护深度每次都重新 bfs 看起来还是太愚蠢了，考虑继续优化。

好吧其实 ISAP 的常数不见得比 Dinic 小。


##### 算法实现

* 只跑一遍从 $t$ 到 $s$ 的 bfs，显然这个虽然倒着了但是不影响正确性。

* 对于任意点，如果从上个点传来的流量它没有用完，那它显然是被榨干了，没有剩余价值了，我们将这个点的 $dep$ 加一，这样它就不会从上一个点再次转移过来了。
* 我们动态维护每一层的节点数，如果有一层没有节点，那么就结束算法。

* 如果 $dep_s>n$ 那么也结束算法，因为一共就 $n$ 个点。

##### 详细揭秘

因为只有 $dep$ 连续才能转移，所以我们的第一条增广路肯定是最短的。

当我们的一条增广路增广完后，我们想找一条比他更长的增广路，那么我们就要将当前点的 $dep$ 增加加到能到别的节点，也就是 $dep_x\leftarrow \min(dep_v)+1$，但有注意到**如果当前点都被榨干了**，**那它的儿子肯定也被榨干了**，所以它的儿子的 $dep$ 必然也已经增加了，所以只用让 $dep_x\leftarrow dep_x+1$ 即可。

```cpp
void bfs(){
	while(!q.empty()) q.pop();
	q.push(t);
	dep[t]=1;
	gap[1]++;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(!dep[v]){
				dep[v]=dep[x]+1;
				q.push(v);
				gap[dep[v]]++;
			}
		}
	}
}
int dfs(int x,int flow){
	if(x==t||flow==0) return flow;
	int rest=flow;
	for(int i=lead[x];i&&rest;i=e[i].nxt){
		lead[x]=i;
		int v=e[i].to,w=e[i].w;
		if(dep[x]==dep[v]+1&&w>0){
			int t=dfs(v,min(rest,w));
			rest-=t;
			e[i].w-=t;
			e[i^1].w+=t;
		}
	}
	if(rest){
		gap[dep[x]]--;
		if(!gap[dep[x]]){
			dep[s]=t+1;
		}
		dep[x]++;
		gap[dep[x]]++;
	}
	return flow-rest;
}
int ISAP(){
	int ans=0;
	memset(dep,0,sizeof(dep));
	memset(gap,0,sizeof(gap));
	bfs();
	while(dep[s]<=t){
		for(int i=1;i<=t;i++){
			lead[i]=head[i];
		}
		ans+=dfs(s,1e18);
	}
	return ans;
}
```
