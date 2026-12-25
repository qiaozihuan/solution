题意：初始时连通块为点 $1$，每次在边处扩展连通块。定义连通块权值为包含点权之和。询问是否存在包含点 $t$ 的连通块且历史连通块权值最小值 $\ge 0$。

当然可以直接看原题面。

---

模拟赛 T4。

考虑一个以点 $x$ 为根的树，是整棵树的子树。

![9406edec5666ac7f57380aae3dc100c9.png](https://cdn.luogu.com.cn/upload/image_hosting/e97ol5bh.webp)

::::success[如何使每一步走完的权值和都 $\ge 0$]

:::info[如何维护小连通块]

首先，走一个小连通块会使权值和忽上忽下，假设刚进入时权值和为 $0$。考虑记录最小的权值和 $mv$ 和最大权值和与最小权值和的差值 $\Delta v$。实际意义分别是代价和**拿完代价后的**收益。当然你可以直接记录净收益。


:::

:::info[扩展策略。]
一个子树内可以由多个连通块构成，考虑维护这些连通块 $(mv,\Delta v)$。

注意到扩展过程是多子树交替的，而且优先走正收益且代价较小的。这种策略能让权值尽可能增。

所以每个连通块序列的顺序满足：

- 正收益，即 $\Delta v>mv$。
- 代价升序排序。
- 小连通块能按顺序访问，即不出现访问时与原连通块不连通的情况。


:::

::::

考虑以 $x$ 为根的连通块序列，则第一个连通块一定包含 $x$。

在与 $x$ 的子树合并时，根据点权 $a_x$ 是否大于 $0$，先将 $(0,a_x)$ 或 $(-a_x,0)$ 置于序列开头，然后放入子树的连通块。

::::error[顺序打乱了。]

首先考虑子树怎么放。

由于子树内连通块序列已经有序，所以按顺序拼起来是合法的。将序列们归到一个连通块序列中并排序即可。

接下来考虑点 $x$ 与该连通块序列如何合并。

有 $2$ 种问题：

- 点权 $a_x<0$，则点 $x$ 是负收益。
- 点 $x$ 的代价大于序列中的某一个连通块的代价，不符合策略要求。

肯定不能**交换**点 $x$ 和连通块，否则连通块不一定能按顺序访问。

考虑通过不断合并 $x$ 与**下一个**连通块来尽可能使有序。这里下一个是有序序列中最靠前的连通块。关于如何合并看下一个折叠框。

若序列连通块合并完了，但仍是负收益，那么这个子树不存在一种正收益的扩展方式。

否则，一定会在某一个时刻（也可以是合并完了后）出现正收益，且代价升序排序，问题同时解决。


::::

::::info[如何有序合并 $2$ 个 $(mv,\Delta v)$？]

设前者为 $(mv_1,\Delta v_1)$，后者为 $(mv_2,\Delta v_2)$。

考虑走的过程中的权值和最小值和最大最小的差值即可。

- 若 $\Delta v_1 > mv_2$，则最小值出现在走 $1$ 的过程中，返回 $(mv_1,\Delta v_1-mv_2+\Delta v_2)$。
- 否则最小值出现在走 $2$ 的过程中，返回 $(mv_1-\Delta v_1+mv_2,\Delta v_2)$。
::::


最后，通过以 $1$ 为起点 `dfs`，能求出整棵树的连通块序列，并且有序。

按序列顺序扩展即可。如果当前权值和小于下一个连通块的代价，则停止，**但不一定无解**。

这里有一个判断是否能走到 $t$ 的方法：在 `dfs` 前建一个源点，点权为 $+\infty$，让源点与 $t$ 连双向边，则如果能走到 $t$，当前权值和会非常大。

发现这个连通块序列用优先队列启发式合并就能维护，时间复杂度 $O(n\log^2 n)$。

```cpp
int n,t,a[N],f[N];
vector<int> g[N];
struct node{
	int mv,dv;
	il bool operator<(cst node _)cst{
		return mv>_.mv;
	}
};
il node merge(cst node &e1,cst node &e2){
	csti mv1=e1.mv,dv1=e1.dv,mv2=e2.mv,dv2=e2.dv;
	if(dv1>mv2){
		return node{mv1,dv1-mv2+dv2};
	}else{
		return node{mv1-dv1+mv2,dv2};
	}
}
priority_queue<node> q[N];
il void merge(csti x,csti y){
	csti fx=f[x],fy=f[y];
	if(fx!=fy){
		if(q[fx].size()<q[fy].size()){
			swap(q[fx],q[fy]);
		}
		while(!q[fy].empty()){
			q[fx].emplace(q[fy].top());q[fy].pop();
		}
		f[fy]=fx;
	}
}

il void dfs(csti x,csti fa){
	node now={0,0};
	for(csti y:g[x]){
		if(y!=fa){
			dfs(y,x);
			merge(x,y);
		}
	}
	if(a[x]>0){
		now={0,a[x]};
	}else{
		now={-a[x],0};
	}
	csti fx=f[x];
	while(!q[fx].empty()&&(now.mv>now.dv||now.mv>q[fx].top().mv)){
		cst node P=q[fx].top();q[fx].pop();
		now=merge(now,P);
	}
	if(now.mv<now.dv){
		q[fx].emplace(now);
	}
}

csti L=inf/2;
void solve(){
	cin>>n>>t;
	rep(i,0,n){
		g[i].clear();
		while(!q[i].empty()){
			q[i].pop();
		}
		f[i]=i;
	}
	rep(i,1,n){
		cin>>a[i];
	}
	a[0]=inf;
	rep(i,2,n){
		int u,v;cin>>u>>v;
		g[u].eb(v);g[v].eb(u);
	}
	if(a[1]<0){
		cout<<"trapped\n";
		return;
	}
	if(t==1){
		cout<<"escaped\n";
		return;
	}
	g[t].eb(0),g[0].eb(t);
	dfs(1,-1);
	int now=0;
	while(!q[f[1]].empty()){
		cst node P=q[f[1]].top();q[f[1]].pop();
	//	cout<<P.mv<<" "<<P.dv<<" chs\n";
		if(now<P.mv){
			if(now>=L){
				cout<<"escaped\n";
			}else{
				cout<<"trapped\n";
			}return;
		}
		now+=P.dv-P.mv;
	}
	if(now>=L){
		cout<<"escaped\n";
	}else{
		cout<<"trapped\n";
	}
}
```
