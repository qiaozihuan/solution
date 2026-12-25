## 题意
每次可以移动到距离 $\le k$ 的点，问最少要踩到几个黑点，对于每一个点分别求出答案。
## 思路
贪心，先将题目转化为一步一步走，每相邻 $k$ 步至少落地一次，最小化落地到黑点的数量（终点必须落地）。

对于一条链，直接搜索即可。

如果不是链，可能会出现这样的情况。
![](https://cdn.luogu.com.cn/upload/image_hosting/4zlj02hj.png)
注意到，上面的拐点必定是白点，不然走直线更优。所以对于每个点，求出它与最近白点的距离，记为 $dis_i$。

如果我们走到了结点 $u$，还可以在不落地的情况下走 $sh$ 步，$sh$ 为 $0$ 时必须落地，若 $dis_u \le dis_u$，则将 $sh = \max(sh,k-dis_u)$。dfs 求解即可。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
ll t,n,k;
const ll N = 5e5 + 5;
char s[N + 5];
ll dis[N + 5],res[N + 5];
vector <ll>e[N + 5];
void dfs(ll u,ll ff,ll w,ll sh){//当前结点 父节点 目前答案 还能走sh步 
	res[u] = w + (s[u] == '0');
	if(dis[u] <= sh){
		sh = max(sh,k-dis[u]); 
	}
	if(sh == 0){//必须落地 
		w += (s[u] == '0');
		sh = k;
	}
	for(ll i : e[u]){
		if(i != ff) dfs(i,u,w,sh-1);
	}
}
int main(){
//	freopen("jump.in","r",stdin);
//	freopen("jump.out","w",stdout);
	scanf("%lld",&t);
	while(t--){
		scanf("%lld%lld",&n,&k);
		scanf("%s",s+1);
		for(ll i = 1;i <= n;++i) vector <ll>().swap(e[i]);
		for(ll i = 1;i < n;++i){
			ll x,y;
			scanf("%lld%lld",&x,&y);
			e[x].push_back(y);
			e[y].push_back(x);
		}
		//bfs求最小白点距离 
		queue <ll> q;
		memset(dis,1,sizeof(dis));
		for(ll i = 1;i <= n;++i){
			if(s[i] == '1'){
				dis[i] = 0;
				q.push(i);
			}
		}
		while(!q.empty()){
			ll u = q.front();
			q.pop();
			for(ll i : e[u]){
				if(dis[i] > dis[u] + 1){
					dis[i] = dis[u] + 1;
					q.push(i);
				}
			}
		}
		dfs(1,0,0,k);
		for(ll i = 2;i <= n;++i){
			printf("%lld ",res[i]);
		}
		printf("\n");
	}
	return 0;
}
```
