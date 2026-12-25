首先发现题目求的是“最小的最大值”这一类问题，于是想到可以用二分答案来解决。

考虑二分答案，也就是距离公园最远的点的距离，于是问题就变成了要使每个点都能被覆盖，能不能在不多于 $k$ 个公园数得到。

首先容易想到一个错误的贪心，从根节点向下搜索，记录距离，如果超过了距离直接答案加一，不然就继续往下搜索。但是很显然这是一个错的思路，反例也很好构造。

我们可以使用类似树形dp的思路，使用数组记录：

- $need$：子树中没有被覆盖的节点到根节点的距离最大值，全覆盖记录为 $inf$。
- $near$：子树中已经放置的公园到当前节点的最小距离，没有记录为 $inf$。

考虑转移，搜索时先遍历所有子节点，然后分情况讨论：

1. 如果子节点的子树中仍有未覆盖的点，且当前节点无法覆盖到，那么贪心的在子节点建立公园，记录答案。
2. 如果子节点的子树中有未覆盖的点，但是当前节点能覆盖到，更新 $need_u$。
3. 接着更新 $near_u$。

结束时判断覆盖情况并向上转移。注意二分时不要忘记根节点的判断，容易漏。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5,inf=9e18;
int n,m,ans,num,need[N],near[N];
bool vis[N];
vector<int> tmp,res;
//need:子树中没有被覆盖的节点到根节点的距离最大值，全覆盖inf
//near:子树中已经放置的到当前节点的最小距离，没有inf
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
			tmp.push_back(v);
		}else if(need[v]!=inf) need[u]=max(need[u],need[v]+w);
		if(near[v]!=inf) near[u]=min(near[u],near[v]+w);
	}
	if(need[u]!=inf&&near[u]!=inf&&need[u]+near[u]<=x) need[u]=inf;
}
bool check(int x){
	num=0;
	tmp.clear();
	dfs(1,0,x);
	if(need[1]!=inf) num++,tmp.push_back(1);
	return num<=m;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	int l=0,r=0;
	for(int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		g[u].push_back({v,w});
		g[v].push_back({u,w});
		r+=w;
	}
	while(l<=r){
		int mid=l+r>>1;
		if(check(mid)) ans=mid,r=mid-1,res=tmp;
		else l=mid+1;
	}
	cout<<ans<<'\n';
    if(res.size()<m){
        for(int i:res) vis[i]=1;
        for(int i=1;i<=n;i++){
            if(!vis[i]){
                res.push_back(i);
                if(res.size()==m) break;
            }
        }
    }
    for(int i:res) cout<<i<<' ';
	return 0;
}

```
