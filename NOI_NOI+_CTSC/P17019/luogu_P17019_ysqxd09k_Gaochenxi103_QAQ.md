人类智慧贪心做法还是太强了。本人太弱，这篇是 DP 做法。
## 做法
在不考虑瞬移的情况下就是在树上跑一遍 dfs 最优，考虑瞬移只可能是瞬移到父亲链上。因为瞬移到之前已经到过的子树内回退到瞬移前父亲链上的过程显然不优。所以相当于是选择 $k$ 条瞬移路线，这 $k$ 条路线 $(x,y)$ 都满足 $x$ 是 $y$ 父链上的点。并且这 $k$ 条路径没有交点。

考虑最大化路径选择。首先上来就有一个 $O(nk)$ 的树上背包。定义 $f_{u,i}$ 表示子树内有 $i$ 条不交路径的最大路径长度和。容易发现最优情况下点 $u$ 一定是被选择了的，后续也默认 $f_{u,i}$ 钦定 $u$ 被选。

转移时候分两种，当前 $u,v$ 是否在一个选择路径里面。

- $u$ 和 $v$ 不在一条选择路径里面，$dp_u=dp_u\otimes dp_v$。就是在做 $(\max,+)$ 卷积，即 $dp_u(i)=\max_{x+y=i}(dp_{u}(x)+dp_v(y))$。
- $u$ 和 $v$ 在一条选择路径里面，即 $dp_v(i)+w$ 和之前其它选择取较大值。$dp_u(i)=\max(dp_u(i),dp_{v}(i)+w)$。

考虑将两个转移归一。首先显然在任意时刻有 $dp_x(0)=0$。第二种转移本质上可以认为是钦定 $x=0$ 时的 $(\max,+)$ 卷积。只不过此时有一个额外的价值 $w$。对于和之前的 $dp_u(i)$ 取较大值，卷积中在 $y=0$ 的时候体现。

那么如何在卷积中处理这个额外的价值 $w$。卷积前令 $dp_u(0)=w$，在卷完后再设回 $0$。

---

目前只是从卷积的角度刻画了背包的过程。复杂度上没有实质的优化。但注意到 $dp_u(i)$ 是上凸的，即边际收益递减。换句话说就是，令 $d_i=dp_u(i+1)-dp_u(i)$。那么 $d_i$ 是单调不上升的，即 $d_i\ge d_{i+1}$。

即，在先不考虑 $dp_{u}(0)$ 在卷积前被我们设为 $w$ 的情况下。$dp_u(i)$ 和 $dp_v(i)$ 都是上凸的。这里感性理解一下，因为当前选择路径不直接限制选择情况，所以每次都是最大化选择。之后选择带来的收益一定不会比先前选择带来的收益大。

如果我们令 $v$ 的合并顺序是按照 $w$ 从大到小的。那么 $dp_u(0)$ 在赋值为 $w$ 后依旧是上凸的。

::::info[证明]
要证 $dp_u(0)$ 从 $0\to w$ 后 $dp_u(i)$ 依旧上凸。即证 $d_0-w\ge d_1$，$d_0-d_1\ge w$。

考虑使用数学归纳法。

考虑在合并第一个 $v$ 的时候。$dp_u(1)$ 只可能等于 $dp_v(1)+w$，同理 $dp_u(2)=dp_v(2)+w$，以此类推。此时 $d_i=dp_v(i+1)-dp_v(i)$，$u$ 的 $d_i$ 此时与 $v$ 的 $d_i$ 完全相同。

然后因为是 $u$ 考虑的第一个儿子，所以没有之前的状态。所有非 $0$ 状态要加上价值 $w$，$dp_u(i)=dp_v(i)+w,i> 0$。差分数组中等价于只有 $d_0\gets d_0-w$。此前 $d_i$ 完全等于 $v$ 的 $d_i$，满足 $d_i\ge d_{i+1}$。所以第一次操作后 $d_0-d_1\ge w$，之后的操作都满足 $w$ 不大于第一次操作的。临时 $d_0-w$ 不会让 $d_0<d_1$，单调性仍存在。

证明毕。
::::

于是 $dp_u(0)=w$ 让 $d_0-w$ 不会使 $d_0$ 不再单调。因此 $dp_u(i)$ 依旧上凸。所以我们做 $(\max,+)$ 卷积的 $dp_u(i)$ 和 $dp_v(i)$ 都是上凸的。这里利用闵可夫斯基和，可以将 $O(n)$ 枚举卷积复杂度优化到 $O(\log n)$。

闵可夫斯基和在本题中表示。
>由于 $dp_u,dp_v$ 是上凸的，且做的是 $(\max,+)$ 卷积。
>
>那么新的 $dp_u$ 的差分数组 $d_i$ 等于先前 $dp_u$ 和 $dp_v$ 的差分数组合并之后降序排序。

于是不维护 $dp_u(i)$，而是用可并堆维护每个 $dp_u(i)$ 的 $d_i$。转移的时候先让 $u$ 的堆顶 $-w$，然后 $O(\log n)$ 合并两个堆。再让新的堆顶 $+w$ 即可。

由于可并堆可以做到 $O(\log n)$ 合并两个堆，于是时间复杂度为 $O(n\log n)$。

## 代码
::::success[Accepted code【带注释】]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());//随机堆
const int N=1e6+10;
struct node{
	int ls,rs,fa;
	int val,bel;
}f[N];
int n,k; 
vector<pair<int,int>>G[N]; 
inline int merge(int x,int y)
{
	if(x==0)return y;
	if(y==0)return x;
	if(f[x].val<f[y].val)swap(x,y);
	if(rnd()%2)swap(f[x].ls,f[x].rs);
	f[x].rs=merge(f[x].rs,y);
	f[f[x].rs].fa=x;
	return x;
}

int rt[N],tot;
bool cmp(pair<int,int> x,pair<int,int> y){ return x.second>y.second; } 
void dfs(int u,int fa)
{
	sort(G[u].begin(),G[u].end(),cmp);//按 w 降序排序
	for(auto t:G[u])
	{
		int v=t.first;
		int w=t.second;
		if(v==fa) continue;
		dfs(v,u);
		if(rt[u]) f[rt[u]].val-=w;//堆顶 -w
		rt[u]=merge(rt[u],rt[v]);//合并
		if(rt[u]) f[rt[u]].val+=w;//堆顶 +w
	}
	if(!rt[u]) rt[u]=++tot;
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>k;
    int sum=0;
    for(int i=1;i<n;i++)
    {
    	int u,v,w;cin>>u>>v>>w;
    	sum+=w;
    	G[u].push_back({v,w});
    	G[v].push_back({u,w});
	}
	sum*=2;
	dfs(1,0);
	int u=rt[1];
	for(int i=1;i<=k;i++)
	{
		sum-=f[u].val;//目前已经累计减去 i 个值（差分值），相当于减去了 dp_1(i)
		cout<<sum<<"\n";
		u=merge(f[u].ls,f[u].rs);//删除堆顶
	}
    return 0;
}
```
::::
