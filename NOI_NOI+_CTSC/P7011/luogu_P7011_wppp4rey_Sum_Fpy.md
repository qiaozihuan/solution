### Problem

给你一棵树，点有点权，从 1 号节点开始游走，首次经过某个点将其点权加入总贡献中，任意时刻的总贡献不能为负数。问能否到达节点 t。
### Solution
合并子树信息。

好复杂啊。

首先先通一下题意，我们的策略有可能是这样的：假如现在在点 $x$，那么它可以先走进一个子树 $A$ 的连通子图，获得一些贡献，然后再回去，走进另一个子树 $B$，再走回去，以此类推，任意搜索，来获得尽可能优的贡献，发现：

- 我们最终只会遍历有收益的连通块。
- 这些连通块是按照拓扑序排列的。
- 当前面有若干可以走进的正收益连通块时，你会先进那个花费小的。

正确性是显然的，想想游走的过程。

在遍历的过程中，我们发现，若想要进入一个能获得收益的小连通块，需要让先前获得的收益满足条件，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/iudx6vjc.webp)

显然，这时候我们先前的收益要 $\ge 6$ 才能得到 $z$ 的贡献。
  
那不妨可以维护这样一个集合 $S_x$，对于 $S_x$ 内的任一元素 $(a,b)$，表示若进入 $x$ 时，已获得收益 $\ge a$，则遍历完子树后能获得 $b$ 的新收益，也就是把那些足够优秀的连通块存下来，为什么用集合呢？因为有的收益虽然大，但是要求也比较高，肯定能让若干个小一点的贡献，在满足条件的情况下，去拼出更好的收益，所以我们要把合法的所有方案全记录下来。那么对于一个 $x$ 的最优选择，一定是由它的若干个儿子的选择贡献得到的。

但是我们题目求的不是可达性吗？想到可以建一个超级源点，点权为 $+\infty$，这样就把题意转化成：是否可以让获得的收益大于等于 $+\infty$。这时候我们只需要求最大的收益即可，考虑怎么求。

看到子结构的若干种可能情况的信息，我们不妨可以类似树形 DP 地去做。用 DFS 遍历，把儿子的集合合并到父亲的集合，想一下如何合并：

- 先把儿子的所有集合全部放进 $S_x$，用启发式合并可以做到 $O(\log^2 n)$，用可并堆可以做到 $O(\log n)$。
- 再把节点 $x$ 自身的贡献 $(0,w_x)$ 加入，表示第一次访问 $x$ 是无门槛进入的，收益为 $w_x$。
- 不断合并集合中的二元组。如果当前方案 $(a_1,b_1)$ 在获得收益后，足以满足另一个方案的门槛，也就是 $a_1+b_1\ge a_2$，那么这两个方案就**可以衔接起来**成一个更大的方案，门槛显然取 $a_1$，收益取 $b_1+b_2$，这样做的原因是，一方面，若可以衔接，则说明能用较低的门槛去获得更大的贡献，那么会有一个更好的方案，把它加入到集合里面，另一方面，如果你不合并，那么就可能会出现**先遍历儿子的儿子**的情况，会得到错误的答案，这就是根据上面的结论的得出来的。或者当我们初始时为负收益，那么就要被迫地扩大门槛用来获得正收益，因为调用这些连通块的前提是你能进入 $x$，但你 $w_x$ 是负值，所以一定要拖出来一段下面的方案让上面合法。所以合并的终止条件为：当前收益已经为正，并且剩下的门槛都高于当前获得的收益上限，无法进行衔接。

在代码上，显然可以使用堆来维护，这样正着扫一遍就可以完成后续操作。最后检查 $S_1$ 的最大收益即可。

时间复杂度根据合并的方式决定。给一个启发式合并的 $O(n\log^2 n)$ 的代码。

### Code
```cpp
#include<bits/stdc++.h>
#define il inline
#define ll long long
using namespace std;
#ifdef __unix__ 
	#define getcharf getchar_unlocked
#elif _WIN32 
	#define getcharf _getchar_nolock
#else 
	#define getcharf getchar
#endif
il int read(){
	int f=1,k=0; char c=getcharf();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getcharf();}
	while(c>='0'&&c<='9'){k=(k<<1)+(k<<3)+(c^48);c=getcharf();}return f*k;
}
#define rep(x,l,r) for(int x=l;x<=r;++x)
#define per(x,l,r) for(int x=l;x>=r;--x)
const int N=2e5+10;
int n,t;
ll a[N];
struct node{
	int nxt,v;
}E[N*2]; int head[N],tot;
il void add(int u,int v){
	E[++tot]={head[u],v};
	head[u]=tot;
}
priority_queue<pair<ll,ll>>q[N];
il void merge(int x,int y){
	if(q[x].size()<q[y].size()) swap(q[x],q[y]);
	while(!q[y].empty()){
		q[x].push(q[y].top());
		q[y].pop();
	}
}
il void dfs(int x,int fa){
	for(int i=head[x];i;i=E[i].nxt){
		int v=E[i].v;
		if(v==fa) continue;
		dfs(v,x);
		merge(x,v);
	}
	ll res1=0,res2=a[x];
	while(!q[x].empty()&&(res1+res2>=-q[x].top().first||res2<=0)){
		res1=max(res1,-q[x].top().first-res2);
		res2+=q[x].top().second;
		q[x].pop();
	}
	if(res2>=0) q[x].push({-res1,res2});
}
int main(){
	int T=read();
	while(T--){
		n=read(),t=read();
		rep(i,1,n) a[i]=read();
		rep(i,1,n-1){
			int u=read(),v=read();
			add(u,v);
			add(v,u);				
		}
		n++;
		a[n]=2e18;
		add(t,n);
		add(n,t);
		dfs(1,0);
		ll res1=0,res2=0;
		while(!q[1].empty()){
			ll s1=q[1].top().first;
			ll s2=q[1].top().second;
			q[1].pop();
			if(res2+s1<0) break;
			res1=max(res1,-s1-res2);
			res2+=s2;
		}
		if(res1) puts("trapped");
		else if(res2>=1e18) puts("escaped");
		else puts("trapped");
		tot=0;
		rep(i,1,n){
			while(!q[i].empty()) q[i].pop();
			head[i]=0;
		}
	}
	
	
	
		
	
	
	return 0;
}






```
