### 题意

有一些事件，直接回忆需要 $t_v$ 的时间，由一个已回忆的事件回忆需要 $r_v$ 的时间。大脑记忆的容量（同一时刻存在的时间数）为 $k$，遗忘一个事件不需要时间，已经遗忘的事件不能再回忆。求出回忆出所有给定的事件所需最小时间。

### 思路

显然给定了一棵树，考虑做树上 DP。

先考虑最优策略。在 $u$ 的子树中，若还有需要回忆的事件，则向下递归进行回忆；否则回溯，同时删除自己。需要注意的是，如果子树中只有一个事件需要回忆，可以先从 $u$ 回忆出儿子，然后删除 $u$ 给后面腾出位置。

状态设计有一点聪明，$F_{i, j}$ 表示在 $i$ 的子树中，以 $i$ 开始的链长度至多为 $k$，花费时间的最小值。当 $j = 0$ 时，认为 $i$ 没有被回忆。转移是好想的：

- 儿子加入链，不删除父亲：$F_{u, i} \gets F_{u, i} + F_{v, i - 1} + t_v$

- 儿子新开一条链：$F_{u, i} \gets F_{u, i} + F_{v, k} + r_v$

- 儿子加入链，但是删除父亲：$F_{u, i} \gets F_{u, i} + F_{v, i} + t_v$。需要注意这个转移对于一个 $u$ 只能做一次。

在树上 DP 即可，时间复杂度 $O(nk)$。

### 代码

第三类转移为保证只转移一次，不妨先都按照第一类转移，同时统计把哪一个换成第三类最划算。最后再加上这个差值。

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <utility>
using namespace std;

typedef long long ll;
typedef pair<int, int> PII;

const int N = 100005, K = 11;
const ll Inf = 1e18;
ll F[N][K], Min[N][K];
int P[N], R[N], T[N], X[N], Sz[N], k;
vector<PII> G[N];

void Dfs(int u) {
	for(int i=0;i<=k;i++)	F[u][i]=Min[u][i]=0;
	
	for(PII E: G[u]) {
		int v=E.first, w=E.second;	Dfs(v);
		F[u][0]+=min(F[v][0], F[v][k]+R[v]);
		
		for(int i=1;i<=k;i++) {
			ll Res=min({F[v][0], F[v][i-1]+w, F[v][k]+R[v]});
			F[u][i]+=Res;
			Min[u][i]=min(Min[u][i], F[v][i]+w-Res);
		}
	}
	
	if(Sz[u])	F[u][0]=Inf;
	for(int i=2;i<=k;i++)	F[u][i]+=Min[u][i];
}

ll Solve() {
	int n, m;	cin>>n>>m>>k;
	for(int i=0;i<=n;i++)	G[i].clear(), Sz[i]=0;
	for(int i=1;i<=n;i++)	cin>>P[i];
	for(int i=1;i<=n;i++)	cin>>R[i];
	for(int i=1;i<=n;i++)	cin>>T[i];
	for(int i=1;i<=n;i++)	G[P[i]].push_back({i, T[i]});
	for(int i=1;i<=m;i++)	cin>>X[i], Sz[X[i]]=1;
	
	Dfs(0);
	return F[0][0];
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	int Test;	cin>>Test;
	while(Test--)	cout<<Solve()<<'\n';
	return 0;
}
```
