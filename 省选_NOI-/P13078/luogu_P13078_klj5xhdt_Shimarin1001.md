好题，建议评**蓝**或**紫**

---
### 前置知识
---
[并查集](https://www.luogu.com.cn/problem/P3367)，[最近公共祖先](https://www.luogu.com.cn/problem/P3379)。

---
### 题目性质
---
最小生成树有一个很重要的性质：

- 令边 $e=(u,v,w)$，其中 $u$ 和 $v$ 为其两顶点，$w$ 为其边权。
- 那么，生成树 $G'(V',E')$ 是图 $G(V,E)$ 的最小生成树，当且仅当：$\forall e=(u,v,w) \in E$ 且 $e \notin E'$，设点 $u$ 到点 $v$ 在 $G'$ 上的唯一路径集合为 $R(u,v)$，则 $\forall e'=(u',v',w') \in R$，有 $w \geq w'$。（本题中各边权不相同，因此可以进一步推出 $w>w'$。）

> 证明：若 $\exists e' \in R,w<w'$，则一定可以从 $E'$ 中删除 $e'$ 并加入 $e$，形成一棵比 $G'$ 边权和更小的最小生成树，与原题意矛盾。

简单来说就是，对于任意非树边，其两顶点 $u$ 和 $v$ 在树上的路径中的任意一条边的边权一定小于等于该非树边的边权。

---
### 分析
---
贪心地想，希望最终的 $W$ 字典序最小，就需要尽量让编号更小的 $W_i$ 更小。以给出的 $R$ 为边建立一棵树，并按编号大小依次处理每条边的边权即可。

先对第一个样例进行分析：

![初始状态](https://cdn.luogu.com.cn/upload/image_hosting/7l51r2nm.png)

（图中加粗边为树边）

处理第一条边 $(3,4)$。在路径 $3 \rightarrow 4$ 上有 $(1,3),(1,4)$ 两条边，由最小生成树的性质可得：$(3,4)$ 的边权一定要大于这两条边。如果 $(3,4)$ 的边权要取最小值，只有让边 $(1,3),(1,4)$ 的边权在区间 $[1,2]$ 内才能满足性质，此时 $(3,4)$ 的边权 $W_1$ 为 $3$。

![第一次处理后](https://cdn.luogu.com.cn/upload/image_hosting/ey02tn57.png)

处理第二条边 $(1,2)$。由于 $(1,2)$ 为树边，我们不需要像考虑非树边那样考虑这条边。由于此时 $[1,3]$ 内的边权都已经被赋予给了其他边，$(1,2)$ 的最小边权 $W_2$ 只能为 $4$。

![第二次处理后](https://cdn.luogu.com.cn/upload/image_hosting/i5abpo8d.png)

处理第三条边 $(2,3)$。由于其他边都已被赋了一个 $[1,4]$ 内的边权，且路径 $2 \rightarrow 3$ 上的所有边的边权也在这个区间内，因此 $(2,3)$ 的最小边权 $W_3$ 显然是 $5$。

处理第四条边 $(1,3)$。在处理边 $(3,4)$ 时我们已经将这条边的边权放在了区间 $[1,2]$ 内，显然 $(1,3)$ 的最小边权 $W_4=1$。

处理第五条边 $(1,4)$。同边 $(1,3)$ 的分析方法，其最小边权 $W_5=2$。

于是我们得出了最终答案 $W=\{3,4,5,1,2\}$。

观察上述过程，可得出本题解法。

---
### 解法
---

定义 $maxn$ 为所有已赋值边的边权最大值，$col_i$ 为第 $i(1 \leq i < N)$ 条边所在的组，$minn_i$ 为第 $i$ 组中已赋值的边权最小值，$tot$ 为总组数。每次处理非树边，都需要将其两顶点路径上的未分组或赋权边进行一次分组（参考样例中第一、三条边的处理）。

假设我们已经处理好了第 $1$ 至 $(i-1)$ 条边，那么对于边 $e_i=(u_i,v_i,w_i),(1 \leq i \leq E)$：

1. 若其为非树边：    
   先计算 $W_i$，已赋值边的边权均在 $[1,maxn]$ 内，则只需要统计路径 $u_i \rightarrow v_i$ 上的未分组或赋权边数 $sum$，就可以得出：

   $$ W_i = maxn + sum +1 $$

   同时，需要处理该路径上的未分组边：开辟一个新的组：

   $$tot \leftarrow tot+1$$

   并将所有未分组边放入该组：

   $$col_i \leftarrow tot$$

   显然该组中所有边的边权区间应为 $(maxn,sum]$，因此更新该组已赋值边权最小值 $minn_{tot}$ 为 $maxn$（即该组中还没有边被赋过权）。

   最后更新 $maxn \leftarrow W_i$ 即可。

3. 若其为树边：    
   若其还没有被分组，则其边权最小值显然是 $(maxn+1)$；

   若其已经被分组，则查找其所在组的边权最小值 $minn_{col_i}$，该边边权最小值 $W_i=minn_{col_i}+1$。最后更新 $minn_{col_i} \leftarrow minn_{col_i}+1$。

总结一下，我们只需要开一堆变量和数组维护每个组的边权，并对树上节点进行染色即可。

---
### 代码实现
---
首先，维护点权显然比维护边权更简单，于是我们记录每个节点的深度 $dep_i$ 并将每条边的边权转移到其深度更深的顶点上。这样路径 $u \rightarrow v$ 上的边染色就转化成了点染色（一定要注意两点的 LCA 不能进行染色，因为其代表的边并不在该路径上）。

对于树链染色问题，有一种很经典的**并查集**做法：

- 若当前节点未被染色，则先将当前节点并查集数组指向其父节点：

$$father_i \leftarrow father_{fa_i}$$

- 将当前节点染色。
- 向当前节点的父节点跳跃，其一定是一个未被染色的节点。
- 重复上述过程直到两点在 LCA 处相交。
- 注意不要跳到 LCA 以上的地方。

代码实现方面，由于需要求出 $dep_i$ 和 $fa_i$ 并查找 LCA，我使用树链剖分预处理整棵树，也可以使用其他方式。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=3e5+5,INF=0x3f3f3f3f3f3f3f3f;
int N,E,A[MAXN],B[MAXN],R[MAXN];//含义如题所示
bool T[MAXN];//记录每条边是否为树边
int head[MAXN],cnt=1;
struct edge{
	int next,to;
}e[MAXN*2];
inline void addedge(int u,int v){
	e[++cnt]=(edge){head[u],v};
	head[u]=cnt;
}
//树剖记录dep和fa并求LCA
int id,dfn[MAXN],dep[MAXN],to[MAXN],son[MAXN],siz[MAXN],top[MAXN],fa[MAXN];
inline void dfs1(int u,int f){
	fa[u]=f;
	siz[u]=1;
	dep[u]=dep[f]+1;
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to;
		if(v!=f){
			dfs1(v,u);
			siz[u]+=siz[v];
			if(siz[v]>=siz[son[u]])son[u]=v;
		}
	}
}
inline void dfs2(int u,int t){
	top[u]=t;
	dfn[u]=++id;
	to[id]=u;
	if(son[u])dfs2(son[u],t);
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].to;
		if(v!=fa[u]&&v!=son[u]){
			dfs2(v,v);
		}
	}
}
inline int LCA(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	return u;
}
int fat[MAXN],col[MAXN],tot,minn[MAXN],maxn;
//fat:并查集中每个点的父亲 注意和树剖中的fa区分
//col:每条边所在的组
//tot:组的总数
//minn:每个组中已赋值的边权最小值
//maxn:已赋值的边权最大值
inline int find(int u){
	if(u==fat[u])return u;
	return fat[u]=find(fat[u]);
}
inline void combine(int a,int b){
	fat[find(a)]=find(b);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>N>>E;
	for(int i=1;i<=E;i++){
		cin>>A[i]>>B[i];
		fat[i]=i;
	}
	for(int i=1;i<N;i++){
		cin>>R[i];
		T[R[i]]=1;
		addedge(A[R[i]],B[R[i]]);
		addedge(B[R[i]],A[R[i]]);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1,ans;i<=E;i++){
		int u=A[i],v=B[i];
		if(T[i]){//树边
			if(dep[u]>dep[v])swap(u,v);
			if(col[v]>0&&col[v]!=INF){//已分组
				ans=++minn[col[v]];
			}else{//未分组
				ans=++maxn;
			}
			col[v]=INF;
		}else{//非树边
			tot++;
			int sum=0,lca=LCA(u,v);
			while(u!=v){
				//注意是将边权转移到了点上
				//所以不能对<u,v>的lca染色
				if(dep[u]<dep[v]||u==lca)swap(u,v);
				if(!col[u]){
					col[u]=tot;
					sum++;
				}
				combine(u,fa[u]);
				u=(dep[find(u)]<dep[lca]?lca:fat[u]);
			}
			minn[tot]=maxn;
			maxn+=sum+1;
			ans=maxn;
		}
		cout<<ans<<" ";
	}
}
```
[AC记录](https://www.luogu.com.cn/record/226174037)

---
### 后记
---

参考文献：[经典模型——并查集解决区间/树链染色问题](https://blog.csdn.net/atxe89425/article/details/101816301?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522a3054c5ce1521ad7274187f9c69cf37b%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=a3054c5ce1521ad7274187f9c69cf37b&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-4-101816301-null-null.142^v102^pc_search_result_base7&utm_term=%E6%A0%91%E9%93%BE%E6%9F%93%E8%89%B2&spm=1018.2226.3001.4187)。    
特别鸣谢：[@wlight](https://www.luogu.com.cn/user/1022804) 为我找到了树链染色的做法~~不然我得写一下午线段树~~。    
事实上也存在一种不需要求 LCA 的方法~~但我没看明白~~。
