首先发现题目求的是“最小的最大值”这一类问题，于是想到可以用二分答案来解决。

考虑二分答案，也就是距离消防站最远的点的距离，于是问题就变成了要使每个点都能被覆盖，能不能在不多于 $k$ 个消防站数得到。

首先容易想到一个错误的贪心，从根节点向下搜索，记录距离，如果超过了距离直接答案加一，不然就继续往下搜索。但是很显然这是一个错的思路，反例也很好构造。

我们可以使用类似树形 dp 的思路，使用数组记录：

- $need$：子树中没有被覆盖的节点到根节点的距离最大值，全覆盖记录为 $inf$。
- $near$：子树中已经放置的消防站到当前节点的最小距离，没有记录为 $inf$。

考虑转移，搜索时先遍历所有子节点，然后分情况讨论：

1. 如果子节点的子树中仍有未覆盖的点，且当前节点无法覆盖到，那么贪心的在子节点建立消防站，记录答案。
2. 如果子节点的子树中有未覆盖的点，但是当前节点能覆盖到，更新 $need_u$。
3. 接着更新 $near_u$。

结束时判断覆盖情况并向上转移。注意二分时不要忘记根节点的判断，容易漏。别的我觉得应该挺好懂的。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5,inf=1e18;
int n,m,ans,num,fa[N],rt,need[N],near[N];
//need:子树中没有被覆盖的节点到根节点的距离最大值，全覆盖inf
//near:子树中已经放置的消防站到当前节点的最小距离，没有inf
struct node{
	int v,w;
};
vector<node> g[N];
void dfs(int u,int fa,int x){
	need[u]=0;
	near[u]=inf;
	for(auto p:g[u]){
		int v=p.v,w=p.w;
		if(v==fa) continue;
		dfs(v,u,x);
		if(need[v]!=inf&&need[v]+w>x){
			num++;
			need[v]=inf;
			near[v]=0;
		}else if(need[v]!=inf) need[u]=max(need[u],need[v]+w);
		if(near[v]!=inf) near[u]=min(near[u],near[v]+w);
	}
	if(need[u]!=inf&&near[u]!=inf&&need[u]+near[u]<=x) need[u]=inf;
}
bool check(int x){
	num=0;
	dfs(rt,0,x);
	if(need[rt]!=inf) num++;
	return num<=m;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	int l=0,r=0;
	for(int i=2,v,w;i<n;i++){
		cin>>v>>w;
		fa[i]=v;
		g[i].push_back({v,w});
		g[v].push_back({i,w});
		r+=w;
	}
	for(int i=1;i<=n;i++){
		if(!fa[i]){
			rt=i;
			break;
		}
	}
	while(l<=r){
		int mid=l+r>>1;
		if(check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<ans;
	return 0;
}

```
