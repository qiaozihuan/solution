## 分析

题目是说，要实现两个函数。第一个函数会被调用不超过 $9$ 次，每次会给一棵树，需要给这棵树重标号且编号互不相同、最大值不超过 $1000$。第二个函数会被调用若干次，每次会给定某棵之前树上两个点 $s,t$ 和 $s$ 的相邻点编号，要求如果要从 $s$ 到 $t$ 走简单路径，下一步应该走哪个点。这里编号都是第一个函数重标号后的值。

也就是说，我需要通过给树重新编号的方式快速判断这棵树长啥样。

直观感受是想构造一个类似于 DFS 序的东西，因为 DFS 序上通过相邻两个儿子 $u,v$ 就可以知道 $u$ 子树内点的 DFS 序编号在 $[dfn_u,dfn_v)$。但是不难发现最后一个儿子子树编号区间是无法表示的，因为我并不知道这个点的 $siz$。

想到定义另一种 DFS 序，这种 DFS 序先对子树标号，再给当前子树的根标号。可以叫逆 DFS 序（？）发现这么干的缺点在于我们不知道第一个儿子子树编号区间。

不难想到把这俩拼起来。具体地，我们对树按照深度黑白染色。对于黑点，先给它自己编号再给子树编号；对于白点，先给子树编号再给它自己编号。

那么对于一个查询 $(s,t,c)$。首先可以通过 $c$ 中编号最大值和 $s$ 的大小关系得知 $s$ 是黑点还是白点。

1. $s$ 是黑点。$s$ 父亲的编号应该是 $c$ 中编号最大值。$s$ 第一个儿子子树范围应该是 $(s,c_0]$。因为 $s$ 的儿子是白点（编号在子树内是最大的）。同理 $s$ 第二个儿子范围是 $(c_0,c_1]$。$s$ 最后一个儿子范围是 $(c_{k-1},c_k]$，其中 $c_k$ 是 $c$ 中次大值。那么剩下的点都应该在子树外了。举个例子，如果 $s=5,c = \{9,10,11\}$。那么 $s$ 的各个儿子子树编号范围应该是：$(5,9],(9,10]$。
2. $s$ 是白点。$s$ 父亲的编号应该是 $c$ 中编号最小值。$s$ 第 $i$ 个儿子范围是 $[c_{i},c_{i+1})$。最后一个儿子的范围是 $[c_{k},s)$。剩下的都在子树外。举个例子，如果 $s = 11,c =\{1,2,5\}$。那么 $s$ 的各个儿子子树编号范围应该是：$[2,5),[5,11)$。

时间复杂度 $O(\sum n)$。

## 代码

```cpp
const int N = 1e6 + 10;
vector<int> e[N];
int id[N], cnt;

void dfs(int u, int fa, int col){
	if(col == 0) id[u] = ++cnt;
	for(auto v: e[u]) if(v != fa) dfs(v, u, (col ^ 1));
	if(col == 1) id[u] = ++cnt;
	return ;
}
vector<int> label(int n, int k, vector<int> u, vector<int> v){
	cnt = 0;
	for(int i = 1; i <= n; ++i) e[i].clear();
	for(int i = 0; i <= n - 2; ++i){
		e[u[i] + 1].push_back(v[i] + 1);
		e[v[i] + 1].push_back(u[i] + 1);
	}
	dfs(1, 0, 0);
	vector<int> fac(n);
	for(int i = 0; i <= n - 1; ++i) fac[i] = (id[i + 1] - 1);
	return fac;
}
int find_next_station(int s, int t, vector<int> c){
	if(s == 0){
		int lst = 1;
		for(int i = 0; i < (int)(c.size()); ++i){
			if(lst <= t && t <= c[i]) return c[i];
			lst = c[i] + 1;
		}
		return -1;
	}
	else{
		int Max = c[(int)(c.size()) - 1];
		if(Max > s){ //black
			int lst = s + 1;
			for(int i = 0; i + 1 < (int)(c.size()); ++i){
				if(lst <= t && t <= c[i]) return c[i];
				lst = c[i] + 1;
			}
			return Max;
		}
		else{ //white
			int lst = c[1];
			c.push_back(s);
			for(int i = 1; i + 1 < (int)(c.size()); ++i){
				if(lst <= t && t < c[i + 1]) return c[i];
				lst = c[i + 1];
			}
			return c[0];
		}
	}
	return -1;
}
```
