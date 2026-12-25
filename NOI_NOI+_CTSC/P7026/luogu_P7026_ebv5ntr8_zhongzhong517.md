首先，如果这个森林只有一个连通分量，那就是一个树形 DP 板子。设 $dp_{i,0/1}$ 为以 $i$ 为根节点的子树匹配/不匹配的最大匹配，容易得到转移方程：

$$dp_{u,0}=\sum dp_{v,1}$$

$$dp_{u,1}=\max\{dp_{u,0}-dp_{v,1}+dp_{v,0}+1\}$$

然后经过找规律可以发现，要么 $dp_{u,1}=dp_{u,0}$，要么 $dp_{u,1}=dp_{u,0}+1$。

当 $dp_{u,1}=dp_{u,0}+1$ 的时候，随便挂在一个 $1$ 的子树就行了。但 $dp_{u,1}=dp_{u,0}$ 的时候，匹配一个还未被匹配的点答案能加 $1$，所以可以再开一个 DFS 记录未匹配点，如果有点，就挂在这个点上，没有就挂 $1$ 上。

然而，顺序会对答案有影响，所以按照未匹配点数从大到小排序，然后一个一个加进去，不难发现一定最优。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, ans, p[100005], sz[100005], lst[100005], dp[100005][2];
vector<int> rt, nmatch, a, b, g[100005];
void dfs1(int x){//dp[x][0]：x不匹配，dp[x][1]：x匹配 
	sz[x] = 1;
	for(auto i : g[x]){
		dfs1(i);
		sz[x] += sz[i];
		dp[x][0] += dp[i][1];
	}
	dp[x][1] = dp[x][0];
	for(auto i : g[x]){
		if(dp[x][0] - dp[i][1] + dp[i][0] + 1 > dp[x][1]) lst[x] = i;
		dp[x][1] = max(dp[x][1], dp[x][0] - dp[i][1] + dp[i][0] + 1);
	}
}
void dfs2(int x){//dp[x][0]=dp[x][1]：x不匹配，否则匹配 
	for(auto i : g[x]){
		dfs2(i);
		if((dp[x][0] == dp[x][1] || lst[x] != i) && dp[i][0] == dp[i][1]) nmatch.push_back(i);
	}
}
bool cmp(int a, int b){
	return sz[a] - 2 * dp[a][1] > sz[b] - 2 * dp[b][1];
}
int main(){
	cin >> n;
	for(int i = 2; i <= n; i++){
		cin >> p[i];
		if(p[i]) g[p[i]].push_back(i);
	}
	dfs1(1);
	if(dp[1][0] == dp[1][1]) nmatch.push_back(1);
	b.push_back(1);
	for(int i = 2; i <= n; i++){
		if(!p[i]){
			dfs1(i);
			if(dp[i][0] == dp[i][1]) a.push_back(i);//不匹配 
			else b.push_back(i);//匹配 
		}
	}
	for(auto i : b){
		dfs2(i);//记录未匹配点 
		if(!p[i]) p[i] = 1;
		ans += dp[i][1];
	}
	sort(a.begin(), a.end(), cmp);
	for(auto i : a){
		if(!nmatch.empty()){//能直接挂 
			int t = nmatch.back();
			nmatch.pop_back();
			p[i] = t;
			ans += dp[i][0] + 1;//子树贡献加和上边匹配贡献 
			dfs2(i);
		}
		else{//只能随便挂一个 
			p[i] = 1;
			ans += dp[i][0];
			dfs2(i);
			nmatch.push_back(i);//自己没有匹配 
		}
	} 
	cout << ans << "\n";
	for(int i = 2; i <= n; i++) cout << p[i] << " "; 
	return 0;
} 
```
