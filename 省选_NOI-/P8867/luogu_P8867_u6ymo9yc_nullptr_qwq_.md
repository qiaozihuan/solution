与连通性强相关，对于无向图先用边双缩点成一棵树。

对于一个边双大点内部的边，设总共有 $t$ 条，由于只断一条边，这 $t$ 条无论选不选都不会影响任何一种方案的连通性，最终的答案乘上 $2^t$ 即可。

记缩完点后的图每个边双连通分量的大小为 $a_i$，那么我们只关心整个边双是否有点，如果有点的该边双的选点方案数就是 $2^{a_i}-1$，假设缩点后一共有 $m$ 个边双连通分量，方便起见从 $1$ 编号。

总体方案数看起来很烦，但是发现选点方案相同的可以归为一类，我们需要求选边方案数。整理一下问题，就是对于所有 $S\subseteq\lbrace1,2,\cdots,m\rbrace$ 的非空子集 $S$，考虑对于所有 $S_i\ne S_j$ 的路径上的所有边标记为关键边。对于所有关键边，必须选入看守的道路，否则断掉某个未被看守的关键边就寄了。那么就记有 $q$ 条关键边，算上选点的方案数就是：

$$2^{m-1-q}\prod_{i\in S}(2^{a_i}-1)$$

换一种对于关键边的描述：**选中点集的虚树上的所有边**。考虑用树上 DP 的形式来统计，并且用虚树的根来划分种类。记 $f_{u,0/1/2}$ 为：选出点集 $S$ 构成的虚树的根为 $u$，在虚树中 $u$ 的根的度数为 $0,1,\geq 2$ 的权值总和，讨论范围为 $u$ 的子树内。这三种度数分别对应：儿子子树中都没有 $S$ 中的点，恰有一个儿子的子树内存在 $S$ 中的点，以及多个儿子的子树内都存在 $S$ 中的点。

之所以要单独拉出来 $\ge 2$ 的情况，是因为此时 $u$ 是可以不选的，选点可以乘上 $(a_u+1)$ 也就是加上不选的情况，这不影响虚树。前两种在选点上就只能乘 $a_u$，这个放到遍历完儿子 $v$ 再乘。

每次合并儿子 $v$ 到 $u$ 时需要讨论 $v$ 子树内是否有点。

- $v$ 子树中没有 $S$ 中的点的情况直接乘上 $2^{\text{subtreesize}(v)}$ 即可，因为这些边都不会成为关键边。
- $v$ 子树中有 $S$ 中的点，这很麻烦。因为仅考虑 $S$ 在 $v$ 子树中的点集 $S'$ 时，$S'$ 的根可能是任意一个 $v$ 中的点 $w$，但是 $w$ 到 $v$ 的路径却需要都被守护。考虑这个用另一个 $dp_u$ 来记录，表示 $u$ 中选点集 $S$，考虑将除了虚树的关键边之外，将虚树的根到 $u$ 的路径也设为关键边，此时剩余边的权值乘上 $S$ 的权值之和。求出真正的 $u$ 的子树大小后，令 $dp_u=f_{u,0}+f_{u,1}+f_{i,2}$，再加上 $\sum_{v\in \text{son}(u)}2^{\text{subtreesize}(u)-1-\text{subtreesize}(v)}dp_v$ 即可，后者表示直接添加 $(u,v)$ 作为关键边，但是 $u$ 子树剩余不管。

统计答案时注意对 $f_{u,0}+f_{u,1}+f_{u,2}$ 再乘上 $2^{m-\text{subtreesize}(u)}$，因为没有考虑 $u$ 子树外面的边。

时间复杂度 $O(n)$。


```cpp
void solve(){
	n=read(),m=read(),pw[0]=1;
	F(i,1,1000000)pw[i]=add(pw[i-1],pw[i-1]);
	F(_,1,m){
		const int u=read(),v=read();
		e[u].push_back(v),e[v].push_back(u);
	}
	auto dfs=[&](auto self,int u,int fa)->void{
		dfn[u]=low[u]=++tim,ins[u]=1,stk[++top]=u;
		for(int v:e[u])if(v^fa){
			if(!dfn[v])self(self,v,u),chkmin(low[u],low[v]);
			else if(ins[v])chkmin(low[u],dfn[v]);
		}
		if(low[u]^dfn[u])return;
		++cnt;
		for(;;){
			const int v=stk[top--];
			++sizV[col[v]=cnt],ins[v]=0;
			if(u==v)break;
		}
	}; dfs(dfs,1,0);
	F(u,1,n)for(int v:e[u])if(u<v&&col[u]==col[v])++sizE[col[u]];
	F(u,1,n)for(int v:e[u])if(col[u]^col[v])g[col[u]].push_back(col[v]);
	auto dfs1=[&](auto self,int u,int fa)->void{
		siz[u]=1,f[u][0]=1;
		for(int v:g[u])if(v^fa){
			self(self,v,u),siz[u]+=siz[v];
			const int A=f[u][0],B=f[u][1],C=f[u][2];
			mul(f[u][0],pw[siz[v]]),mul(f[u][1],pw[siz[v]]),mul(f[u][2],pw[siz[v]]);
			inc(f[u][1],1ll*A*dp[v]%mod),inc(f[u][2],1ll*B*dp[v]%mod),inc(f[u][2],1ll*C*dp[v]%mod);
		}
		int sum=0;
		for(int v:g[u])if(v^fa)inc(sum,1ll*dp[v]*pw[siz[u]-siz[v]-1]%mod);
		mul(f[u][0],pw[sizV[u]]-1),mul(f[u][1],pw[sizV[u]]-1),mul(f[u][2],pw[sizV[u]]);
		dp[u]=add(f[u][0],add(f[u][1],f[u][2])),inc(dp[u],sum);
	}; dfs1(dfs1,1,0);
	int ans=0;
	F(u,1,cnt)inc(ans,1ll*pw[cnt-siz[u]]*add(f[u][0],add(f[u][1],f[u][2]))%mod);
	F(i,1,cnt)mul(ans,pw[sizE[i]]);
	printf("%d",ans);
}
```
