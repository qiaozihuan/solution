# P7011 [CERC2013] Escape 题解

## 题意

一颗根为 1 的树共有 $n$ 个节点，每个节点有权值 $a_i$，当第一次到达一个节点的时候，可以将初始为 0 的体力值加上 $a_i$。每个点可以经过多次，问存不存在一种走法能够在中途所有情况体力都不为负的情况下到达点 $t$。

## Solution

### 简单情况

一种很简单的情况就是菊花图，所有的点都与 1 直接相连，那么很容易想到我们把权值为正的点都收集起来，然后比较这个和与 $-a_t$ 哪个更大，更大就可以到达。

### 稍微复杂

如果菊花图的每一个与 1 相连的子树都是一条链，那么很容易想到每一条链都计算一下最大能够增加多少体力，然后去和 $-a_t$ 比较。但是如果我们在一开始在一条链上无法向下深入，但在攒够了一定体力之后又可以突破向下探索，得到更多的体力值，那么我们就会在树上反复横跳，直到探索所有未探索的点都不优时才停止。

### 引入思想

既然我们无法很好地判断是否继续向下，不妨就先搁置保存。我们设二元组 $(x,y)$ 表示在一个节点的贡献，表示能够在体力值至少为 $x$ 到达时能够产生 $y$ 的贡献。例如如果一个点的权值为 $-4$，那么它的二元组就是 $(4,-4)$，因为走到它至少需要 $4$ 的体力，并且它会给你减少 $4$ 个体力。显然 $y\le0$ 或 $x<0$ 的二元组是无意义的。

如果我们已经求出了所有点的二元组，那么怎么判断能不能够到达点 $t$ 呢？容易想到在点 $t$ 下面挂一个点 $n+1$，且 $a_{n+1}=\infty$，那么如果能够到达点 $t$，那么最终的贡献就一定会非常大，否则肯定达不到 $\infty$ 的量级。于是判断最终能够积攒多少体力值就能够判断出能否到达 $t$。

至于如何求体力的最大值，贪心的思想是从 $x$ 最小的开始，一路往上加体力，如果体力仍够下一个就继续加，不够就退出，最终就可以得到体力的最大值。

### 求解二元组

设 $u$ 是树上一点，$v_1,v_2,v_3$ 是 $u$ 的三个儿子，并且 $a_{v_1}=1,a_{v_2}=2,a_{v_3}=-1$。显然，三个儿子的二元组分别是 $(0,1),(0,2),(1,-1)$。考虑如何将这三个二元组合并到父亲上。

- $a_u>0$ 的情况（以 $a_u=3$ 举例）

> 相对于直接将多个二元组合并为一个二元组，似乎将多个二元组打包成一个集合更加容易一些。因此我们设一个集合 $U=\{(0,1),(0,2)\}$，其中 $(1,-1)$ 中 $y<0$，因此将它舍去。又因为父亲还可以产生 $3$ 的体力贡献，因此将它也加进去，得到 $U=\{(0,1),(0,2),(0,3)\}$。
>
> 总结一下，对于 $a_u>0$ 的情况，将儿子里面的二元组打包起来变成集合，再把自己加进去就行了。

- $a_u<0$ 的情况（以 $a_u=-2$ 举例）

> 首先，容易证明走进子树 $u$ 比不走优。
> 
> 我们仍然先将儿子打包成一个集合，即 $U=\{(0,1),(0,2)\}$。然后发现此时 $u$ 节点的二元组是 $(2,-2)$，那么现在就可以将 $U$ 中的二元组与 $(2,-2)$ 进行真正合并。
>
> 设现在体力值为 $cur$，初始值 $cur=0$，$qr$为进入 $u$ 需要的体力，且初始值为 $-a_u$，$prf$ 是 $u$ 的收益且初始值 $prf=a_u$，那么贪心遍历 $U$ 中的二元组，对于一个 $U$ 中的二元组 $(x,y)$，需要分类讨论：
>
> - 如果 $cur\ge x$，那么显然可以得到 $y$ 的体力，并且收益也需要加上 $y$，于是令 ```cur+=y, prf+=y```。
>
> - 否则，现在的体力不足以进入 $u$ 的一个子树来获得体力，那么就需要让进入 $u$ 的初始体力更高，而且加高初始体力之后 $cur$ 也会变成现在需要的体力，然后 $cur$ 就会满足要求来获取体力 $y$，即 ```qr+=x-cur, cur=x, cur+=y, prf+=y```。需要注意的是我们需要保证在贪心时的顺序，父亲需要在儿子之前被计算，因此就需要父亲的二元组中的 $x$ 要小于任何一个儿子的，在求值时应加上这个条件。

然后一直往上递归直到全部汇集在 1 号节点，贪心即可。

### 数据结构

因为时时需要队列基本有序，因此容易想到堆，直接放到 ```pair<int,int>``` 里面维护即可。

## CODE

```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;
const int M = 2e5 + 10;
#define int long long
#define endl '\n'
#define pb(x) push_back(x)
typedef pair<int,int> PII; 
const int INF = 1e18;

int T,n,t,a[N];
vector<int> v[N];
priority_queue<PII, vector<PII>, greater<PII> > q[N];

void Print(priority_queue<PII, vector<PII>, greater<PII> > q,int x){
	cout<<x<<" "<<"--------------------"<<endl;
	while(!q.empty())	cout<<q.top().first<<" "<<q.top().second<<endl, q.pop();
}

void dfs(int x,int fa){
	for(auto y:v[x]){
		if(y==fa)	continue;
		dfs(y,x);
		if(q[y].size()>q[x].size())	swap(q[x],q[y]);
		while(!q[y].empty())	q[x].push(q[y].top()), q[y].pop();
	}
	if(a[x]>0)	q[x].push(make_pair(0,a[x]));
	if(a[x]<0){
		int cur=0, qr=-a[x], prf=a[x];
		while(!q[x].empty()&&(qr>q[x].top().first||prf<0)){
			PII p=q[x].top(); q[x].pop();
			if(cur<p.first)	qr+=p.first-cur, cur=p.first;
			cur+=p.second, prf+=p.second;
		}
		if(prf>0)	q[x].push(make_pair(qr,prf));
	}
}

void mian(){
	cin>>n>>t;
	for(int i=1;i<=n+1;++i)	v[i].clear();
	for(int i=1;i<=n+1;++i)	while(!q[i].empty())	q[i].pop();
	for(int i=1;i<=n;++i)	cin>>a[i];
	for(int i=1,x,y;i<n;++i)	cin>>x>>y, v[x].pb(y), v[y].pb(x);
	++n;
	v[n].pb(t), v[t].pb(n); a[n]=INF;
	dfs(1,0);
	int cur=0;
	while(!q[1].empty()&&cur>=q[1].top().first)
		cur+=q[1].top().second, q[1].pop();
	if(cur*2>=INF)	cout<<"escaped"<<endl;
	else	cout<<"trapped"<<endl; 
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin>>T; while(T--)	mian();
	return 0;
}

```
