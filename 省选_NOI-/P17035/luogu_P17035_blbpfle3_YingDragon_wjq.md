这道题要求我们找一条简单路径，删去路径上的所有点后，剩余点可以等分成两个集合，且这两个集合之间没有边。我们设这两个集合为 $A$ 和 $B$，路径为 $P$。

先说构造方法：我们任选一个点作为根，进行 DFS。初始时把所有点放入 $A$，$B$ 为空，$P$ 为空。每进入一个点 $u$，就把 $u$ 从 $A$ 中删除并压入 $P$；每从 $u$ 回溯，就把 $u$ 从 $P$ 中弹出并插入 $B$。当 $|A|=|B|$ 时，$P$ 就是路径，$A$ 和 $B$ 就是被均分出来的点集。

（后面的证明啥的其实都挺显然的，全是废话，可以跳过）为什么这样得到的 $A$ 和 $B$ 之间一定没有边？设 $u\in B$，$v\in A$，然后假设存在一条边 $(u,v)$。在访问 $u$ 的时候，$v$ 还没有被访问过，因为如果 $v$ 已经被访问，它要么在 $P$ 中，要么在 $B$ 中，不可能还在 $A$ 中。既然 $v$ 未访问，DFS 一定会沿着边 $(u,v)$ 进入 $v$，从而把 $v$ 从 $A$ 中移走。这就矛盾了。所以已经进入 $B$ 的点与还留在 $A$ 的点之间不可能有边。

$P$ 始终是 DFS 过程中从根到当前点的节点序列，它是一条简单路径，不会重复经过同一个点，并且至少包含根这一个点，并且题目保证至少存在一个合法解，所以搜索过程中一定会遇到 $|A|=|B|$ 的时刻。所以它是合法的。

代码也是非常好写。

```cpp
#include<bits/stdc++.h>
#define N 200005
//#define int long long
#define endl '\n'
using namespace std;

int n,m;
bool vis[N];
vector<int> e[N];
stack<int> stk;
set<int> a,b;

void dfs(int u){
	vis[u]=1;
	stk.push(u);
	a.erase(u);
	if(a.size()==b.size()){
		printf("%d %d\n",stk.size(),a.size());
		while(stk.size()){
			printf("%d ",stk.top());
			stk.pop();
		}
		puts("");
		for(auto tmp:a){
			printf("%d ",tmp);
		}
		puts("");
		for(auto tmp:b){
			printf("%d ",tmp);
		}
		exit(0);
	}
	for(int v:e[u]){
		if(vis[v]) continue;
		dfs(v);
	}
	stk.pop();
	b.insert(u);
	if(a.size()==b.size()){
		printf("%d %d\n",stk.size(),a.size());
		while(stk.size()){
			printf("%d ",stk.top());
			stk.pop();
		}
		puts("");
		for(int tmp:a){
			printf("%d ",tmp);
		}
		puts("");
		for(int tmp:b){
			printf("%d ",tmp);
		}
		exit(0);
	}
}

signed main()
{
//	freopen("find.in","r",stdin);
//	freopen("find.out","w",stdout);
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		int u,v;
		scanf("%d%d",&u,&v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for(int i=1;i<=n;i++){
		a.insert(i);
	}
	dfs(1);
	return 0;
}
```
