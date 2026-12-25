## 题目大意
给定一颗有 $n$ 个节点的树，你要将树上 $k$ 个点染色。你需要找到一种染色方案，使得所有节点到它最近的染色节点的距离的最大值最小。
## 思路
既然是最小的最大值，不难想到二分答案。我们设答案为 $ans$。问题就转换为判断 $ans$ 是否可行。

如果当前 $ans$ 合法，那么当前方案染色的节点数必须不超过 $k$ 个。

考虑贪心的去染色。我们考虑一个叶子节点 $leaf$，距离它最近的染色节点为 $node$，令 $dist_{i,j}$ 表示 $i$ 到 $j$ 的距离。我们在 $dist_{leaf,node} \leq ans$ 的前提下尽可能的让 $node$ 更浅，这样 $node$ 就能覆盖更多的节点。
## 实现
令 $near_u$ 表示在 $u$ 的子树中，距离 $u$ 最近的染色节点，$far_u$ 表示距离 $u$ 最远的未被覆盖的染色节点。

去遍历这颗树来维护，令 $u$ 为当前节点，$v$ 为 $u$ 的一个已经维护完的子树的根节点。

$$
near_u = \min \{near_v+dist_{u,v}\}
$$
$$
far_u = \max \{far_v+dist_{u,v}\}
$$

接下来考虑 $u$ 是否需要染色，由贪心策略可知，如果 $far_u+near_u \leq ans$，即 $u$ 不染色，它子树中距离它最远的未被覆盖节点也能被某个已染色的点覆盖，所以 $u$ 不需要染色。并且它子树中的节点全都能被覆盖。

如果不是，我们考虑能不能让 $u$ 的父节点染色来覆盖。如果可以，那么根据贪心策略 $u$ 不染色。否则 $u$ 就必须染色。

最后统计一下一共有多少个节点被染色了，如果不超过 $k$ 个，那么当前 $ans$ 合法。
## 代码
::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e5+5;
int n,k;
struct node{
	int v,w;
};
vector<node> tr[maxn];
int near[maxn],far[maxn],fa[maxn],cnt;
void dfs(int ans,int u,int lst,int fa_to_u){
	fa[u]=lst;
	near[u]=1e18;
	far[u]=0;
	for(node next:tr[u]){
		if(next.v==fa[u]) continue;
		dfs(ans,next.v,u,next.w);
		near[u]=min(near[u],near[next.v]+next.w);
		far[u]=max(far[u],far[next.v]+next.w);
	}
	if(far[u]+near[u]<=ans){
		far[u]=-1e18;
	}
	if(far[u]!=-1e18){
		if(fa[u]==0||far[u]+fa_to_u>ans){
			far[u]=-1e18;
			near[u]=0;
			cnt++;
		}
	}
}
bool check(int ans){
	cnt=0;
	dfs(ans,1,0,0);
	if(cnt>k) return 0;
	return 1;
}
int MAX,vis[maxn],sum;
signed main(){
	cin>>n>>k;
	for(int i=1;i<n;i++){
		int a,b,c;
		cin>>a>>b>>c;
		tr[a].push_back({b,c});
		tr[b].push_back({a,c});
		MAX+=c;
	}
	int l=0,r=MAX+1;
	while(l<r){
		int mid=l+r>>1;
		if(check(mid)) r=mid;
		else l=mid+1;
	}
	cout<<l<<"\n";
	dfs(l,1,0,0);
	for(int i=1;i<=n;i++){
		if(near[i]==0){
			cout<<i<<" ";
			vis[i]=1;
			sum++;
		}
	}
	if(sum<k){
		int i=1;
		while(sum<k&&i<=n){
			if(!vis[i]){
				cout<<i<<" ";
				sum++;
			}
			i++;
		}
	}
	return 0;
}
```
::::
## 一些废话
对于第二行输出，只需要再遍历一遍树，然后输出 $near_u=0$ 的 $u$ 即可。但是染色的点可能不足 $k$ 个，需要自己补齐。

~~祝大家复赛取得一个好成绩~~。
