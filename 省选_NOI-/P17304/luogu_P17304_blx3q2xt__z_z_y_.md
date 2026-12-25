# P17304 [ICPC 2026 Xi'an I] XOR and LCA
## 题意简述
给定一棵包含 $M=2^n$ 个节点的树，节点编号为 $0,1,\dots,2^n-1$。
$\operatorname{lca}_r(u,v)$ 表示以 $r$ 为根时 $u,v$ 的最近公共祖先。求：
$$
\operatorname{ans}= \bigoplus_{0\le u<v<M} \operatorname{lca}_{u\oplus v}(u,v)
$$
多组测试数据，保证 $\sum 2^n \le 2^{21}$。

异或和有一个关键性质：一个数 $x$ 对答案有贡献，当且仅当满足 $\operatorname{lca}_{u\oplus v}(u,v)=x$ 的无序点对 $(u,v)$ 的总数是奇数；如果出现偶数次，则直接抵消，不影响答案。
于是问题转化：对每个点 $x$，只需要判断合法点对数量的奇偶性，奇数则答案异或上 $x$。

## 思路
固定树上一点 $x$，删除 $x$ 后树会分裂成若干连通块。我们把 $x$ 本身视作一个大小为 $1$ 的虚拟连通块，记所有块两两之间的跨块点对总数为 $G(x)$。

设 $\operatorname{cnt}(x)$ 为满足 $\operatorname{lca}_{u\oplus v}(u,v)=x$ 的点对数量，则：
$$
\operatorname{cnt}(x)\equiv G(x)\pmod 2
$$

**证明：**
定义命题 $P(u,v)$：$\operatorname{lca}_{u\oplus v}(u,v)=x$。
$P(u,v)$ 成立的必要条件：$u,v$ 在带上 $x$ 的扩充分块中属于不同块；若两点在同一个块，$P(u,v)$ 一定不成立。
令集合 $U$ 为所有满足两点分属不同块的点对。

任取一组不合法点对 $(u,v)$，满足 $r=u\oplus v$ 和 $u$ 在同一个连通块。我们拿出另一组点对 $(u\oplus v,\;v)$：
$$
(u,v) \longleftrightarrow (u\oplus v,\;v)
$$
可以验证两点：
1. 对点对 $(u\oplus v, v)$，它对应的异或值是 $(u\oplus v)\oplus v = u$，而 $u$ 和 $u\oplus v$ 在同一个连通块，不满足条件，因此它同样是不合法点对；
2. 对 $(u\oplus v,v)$ 重复这个配对方式，就回到原本的 $(u,v)$，不会出现一组点对自己和自己配对的情况。

同理，如果 $(u,v)$ 是合法点对，配对得到的 $(u\oplus v,v)$ 也一定合法。
合法、不合法的点对都会两两配对，每一对贡献是 $0$ 或者 $2$，都是偶数。模 $2$ 下不改变总数奇偶。
所以合法点对数量的奇偶等于 $|U|=G(x)$。

---
以 $0$ 为根进行后序 DFS，求出每个点的子树大小 $\mathit{sz}[u]$。
删掉 $u$ 后真实连通块分为：
- $s_1,s_2,\dots,s_t$：$u$ 的各个儿子对应的子树大小；
- $\mathit{s_{up}}=M-\mathit{sz}[u]$：向父节点方向外侧连通块的大小，$M=2^n$。

$b=\sum_{i=1}^t s_i=\mathit{sz}[u]-1$。

$G(u)$ 是带上 $u$ 这个虚拟块之后所有块两两跨块点对总数：
$$
G(u)=\sum_{i<j} s_i s_j + b\cdot \mathit{s_{up}} + (b+\mathit{s_{up}})
$$
化简：
$$
G(u)=\sum_{i<j} s_i s_j + (b+1)\cdot \mathit{s_{up}}=\sum_{i<j} s_i s_j + \mathit{sz}[u]\cdot \mathit{s_{up}}
$$

然后在遍历过程中求即可。

### 关键代码
```cpp
void dfs(int u,int fa){
	sz[u]=1;
	int res=0,son=0;
	for(int v:g[u]){
		if(v==fa)continue;
		dfs(v,u);
		sz[u]+=sz[v];
		res+=son*sz[v];
		son+=sz[v];
	}
	res+=son*((1<<n)-sz[u])+(1<<n)-sz[u];
	if(res&1)ok[u]=1;
}
