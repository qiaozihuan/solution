PS：缩点思想+最小生成树好题。
# Solution

## Step1：缩点

我们发现，这 $m$ 条边中有很多是废的，故考虑缩点。

具体地：

记：原图中 $m$ 条边的边集为 $E_1$，这 $k$ 条需要赋权值的边集为 $E_2$。

此时，$E_1$ 已经按照边权从小到大排序。
### 求出最后一定在最小生成树中的 $E_1$ 中的边
记：这个边集为 $E_1'$。

先把 $E_2$ 中的所有边加入最小生成树。  
再把 $E_1$ 中能加的边都从小到大加入最小生成树，加入的边构成的集合为 $E_1'$。

### 缩点

注意到 $E_1'$ 会构成一个森林，因为他们一定会在最终的最小生成树中，所以可以缩点。

把森林中的每一棵树缩成一个点。

那么这样缩的话，点数是 $O(k)$ 这个量级的。

然后把 $E_1$ 中的一条边 $(u,v,w)$ 就改造为 $(F_u,F_v,w)$，其中 $F$ 是 forest
的简写，$F_i$ 表示 $i$ 所在的树在森林中的编号。

类似的：把 $E_2$ 中的边改造为 $(F_u,F_v)$。

然后把改造后的 $E_1$ 再跑 Kruskal，这棵树上的边才是真正对答案有影响的，记这个边集为 $EE_1$。

## Step2：枚举一定加入答案的边

注意到 $k \le 20$，所以我们完全可以子集枚举每一条边选不选。

## Step3：计算枚举的边集的答案
记：枚举的边集为 $EE_2$。

如果 $EE_2$ 中有重边和自环，或其中有环那就直接排除掉这个边集。

结论：对于一颗最小生成树，如果想加入某条边 $(u',v')$，那么，$(u',v')$ 的边权不超过原最小生成树的 $(u',v')$ 的路径上的最大的边权。

例题：[这里](https://www.luogu.com.cn/problem/P4180)。

但是，我们发现删边是没前途的，因为你不知到 $EE_2$ 和你要删的边的对应关系 。

那么，我们不妨和 Step2 一样，我们把 $EE_2$ 先加入最小生成树，再考虑 $EE_1$ 中的边，那么我们就知道了删掉的是哪些边。

由刚才的结论可以得出：如果删除了原树的一边 $(u,v,w)$，并加入了一条新边，那么操作完后的树 $(u,v)$ 路径上的边的最大值应小于等于 $w$。

也就是说可以初始把 $EE_2$ 中的边设为 $inf$。  
然后把删掉的边 $(u,v,w)$ 做 $(u,v)$ 的路径对 $w$ 取 $\min$。

为什么是对的？  
注意没有重边和自环，考虑反证，如果是错的，那就是说被删的 $(u,v,w)$，路径上有 $w$ 比它大的，且在 $EE_1$ 中的边，那么有，我求出来的还是最小生成树？那就不是了呀。

那么我们可以暴力做，$O(k^2)$。

## Step4：分析时间复杂度

缩点：$O(m \log m + n + k \log k)$。

枚举边集并统计答案：$O(2^k k^2)$。

忽略 $k \log k + n$ 的时间。  
那么总时间复杂度为 $O(m \log m + 2^k k^2)$。

# Code
```cpp
#include<bits/stdc++.h>
#define ll long long 
const int N = 3e5+5,K = 25;
int n,m,k; 
struct Union_Find_Set{
	int fa[N];
	inline void init(int n){
		for(int i = 1;i<=n;++i) fa[i] = i;
	}
	inline int Find(int u){
		if(u == fa[u]) return u;
		return fa[u] = Find(fa[u]);
	}
}S;
struct Edge{
	int u,v,w;
}E1[N],E2[K],EE1[K],EE2[K],tmp[K];
inline bool cmp(Edge a,Edge b){return a.w < b.w;}
std::vector<int> T[N];
int a[N],F[N],now,cnt;
ll val[K];
inline void dfs1(int u,int f){
	F[u] = now;
	val[now] += a[u];
	for(int v : T[u]){
		if(v == f) continue;
		dfs1(v,u);
	}
}
inline void Kruskal(void){
	S.init(n);
	std::sort(E1+1,E1+m+1,cmp); 
	for(int i = 1;i<=k;++i){
		int rtU = S.Find(E2[i].u),rtV = S.Find(E2[i].v);
		S.fa[rtU] = rtV;
	}
	for(int i = 1;i<=m;++i){
		int rtU = S.Find(E1[i].u),rtV = S.Find(E1[i].v);
		if(rtU ^ rtV){
			T[E1[i].u].push_back(E1[i].v);
			T[E1[i].v].push_back(E1[i].u);
			S.fa[rtU] = rtV;
		}
	}
	for(int i = 1;i<=n;++i)
		if(!F[i]){
			++now;
			dfs1(i,0);
		}
	for(int i = 1;i<=n;++i) T[i].clear();
	for(int i = 1;i<=k;++i) EE2[i] = {F[E2[i].u],F[E2[i].v],0};
	S.init(now);
	for(int i = 1;i<=m;++i){
		int u = F[E1[i].u],v = F[E1[i].v];
		int rtU = S.Find(u),rtV = S.Find(v);
		if(rtU ^ rtV){
			EE1[++cnt] = {u,v,E1[i].w};
			S.fa[rtU] = rtV;
		}
	}
}
ll siz[K];
bool used[K];
int dep[K],w[K],fa[N];
inline void dfs2(int u,int f){
	siz[u] = val[u];
	dep[u] = dep[f] + 1;
	fa[u] = f; 
	for(int v : T[u]){
		if(v == f) continue;
		dfs2(v,u);
		siz[u] += siz[v];
	}
}
inline void clear(void){
	for(int i = 1;i<=cnt;++i) used[i] = 0;
	for(int i = 1;i<=now;++i) T[i].clear();
	S.init(now);	
} 
inline void Update(int u,int v,int ww){
	while(u^v){
		if(dep[u]<dep[v]) std::swap(u,v);
		w[u] = std::min(w[u],ww),u = fa[u];
	}
}
inline ll Solve(int SS){
	clear();
	int tot = 0;
	int popc = 0;//pop_count
	for(int i = 1;i<=k;++i)
		if(SS>>(i-1)&1){
			int rtU = S.Find(EE2[i].u);
			int rtV = S.Find(EE2[i].v);
			if(rtU == rtV) return 0;
			S.fa[rtU] = rtV;
			tmp[++tot] = {EE2[i].u,EE2[i].v,(int)1e9};
			++popc;
		}
	for(int i = 1;i<=cnt;++i){
		int u = EE1[i].u,v = EE1[i].v;
		int rtU = S.Find(u),rtV = S.Find(v);
		if(rtU ^ rtV){
			tmp[++tot] = {u,v,EE1[i].w}; 
			used[i] = 1;
			S.fa[rtU] = rtV;
		}
	}
	for(int i = 1;i<=tot;++i){
		T[tmp[i].u].push_back(tmp[i].v);
		T[tmp[i].v].push_back(tmp[i].u);
	}
	dfs2(1,0);
	for(int i = 1;i<=tot;++i){
		if(tmp[i].u ^ fa[tmp[i].v]) std::swap(tmp[i].u,tmp[i].v);
		w[tmp[i].v] = tmp[i].w;
	}
	for(int i = 1;i<=cnt;++i){
		if(used[i]) continue;
		Update(EE1[i].u,EE1[i].v,EE1[i].w);
	}
	ll ans = 0;
	for(int i = 1;i<=popc;++i)
		ans += 1ll * w[tmp[i].v] * siz[tmp[i].v];
	return ans; 
}
int main(){
	std::scanf("%d %d %d",&n,&m,&k); 
	for(int i = 1;i<=m;++i) std::scanf("%d %d %d",&E1[i].u,&E1[i].v,&E1[i].w);
	for(int i = 1;i<=k;++i) std::scanf("%d %d",&E2[i].u,&E2[i].v);
	for(int i = 1;i<=n;++i) std::scanf("%d",a+i);
	Kruskal(); 
	ll ans = 0;
	for(int SS = 0;SS<(1<<k);++SS)
		ans = std::max(ans,Solve(SS));
	printf("%lld",ans);
	return 0;
}
 
```
