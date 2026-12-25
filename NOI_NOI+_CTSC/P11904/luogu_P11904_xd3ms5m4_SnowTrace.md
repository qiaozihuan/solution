深刻。

设 $f_i$ 表示从 $i$ 出发到达 $s$，需要的最少的提示次数。

我们发现这个问题的形式有点复杂，类似于，假设有一个环，我们可以在环上一直绕圈，如果环上所有点都不会走到无法到达 $t$ 的分支，我们就可以令整个环上的 $f$ 都相等。

所以正常的（类似最短路）增广不太可行，因为我们可能需要考虑图上所有的强连通分量（不一定极大），这显然不可行。

本质上，我们需要给在环上绕圈一个描述，可以这样描述：我随便选定一个集合 $S$，称 $S$ 集合里面的点都是合法的，假定存在一个点 $x$，从它出发能到达的每一个点都存在一条路径能到达一个合法的点，然后我们就可以令 $f_x = \max_{i\in S}f_i$。

这个东西的来源是，我们考察什么样的一个点 $f_x = 0$，容易发现，$f_x = 0$ 的要求是从 $x$ 出发的能到达的点都能继续走到达 $t$，然后把这个形式推广，得到了上面那个转移。

还有一种平凡操作，钦定一条边，也就是 $x\to y,f_x = f_y+1$。

容易发现假设 $S$ 中 $f$ 最大值是 $v$，我们一定会让 $S$ 中包含满足 $f_i<=v$ 的所有 $i$，因为让 $S$ 集合在最大值不变的情况下扩大是很优的。

所以我们可以考虑从小到大枚举一个值 $v$，然后通过所有 $f_i = v$ 的点转移到 $f_i = v+1$ 的点，然后再跑上面的那个判定，时间复杂度 $O(nm)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
vector<int>p[300005],ip[300005];
int f[300005];
bool ok[300005],vis[300005],can[300005];
int s,t;
int tot = 0;
void dfs0(int now){
	can[now] = 1;
	for(auto x:ip[now])if(!can[x])dfs0(x);
}
void dfs1(int now){
	vis[now] = 1;
	for(auto x:ip[now])if(!vis[x] and !ok[x])dfs1(x);
}
signed main(){
	cin >> n >> m;
	for(int i = 1;i<=m;i++){
		int x,y;cin >> x >> y;
		p[x].push_back(y);
		ip[y].push_back(x);
	}
	cin >> s >> t;
	dfs0(t);
	if(can[s]==0){cout << -1 << endl;return 0;}
	for(int i = 0;i<=n;i++){
		if(i == 0)f[t] = 0,ok[t] = 1;
		else{
			for(int j = 1;j<=n;j++)if(!ok[j]){
				for(auto x:p[j]){
					if(ok[x] and f[x]!=i){//注意不要循环贡献
						assert(f[x]==i-1);
						f[j] = i;ok[j] = 1;
					}
				}
			}
		}
		for(int j = 1;j<=n;j++)vis[j] = 0;
		for(int j = 1;j<=n;j++)if(!can[j])dfs1(j);
		for(int j = 1;j<=n;j++)if(!vis[j] and !ok[j])f[j] = i,ok[j] = 1;
	}
	cout << f[s] << endl;
}
```
