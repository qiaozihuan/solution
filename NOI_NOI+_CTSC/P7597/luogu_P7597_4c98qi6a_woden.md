::::warning[注意]{open}
本文中如 $O(n^2)$ 等记号均描述的是交互库输出数个数的级别，**不是时间复杂度**。
::::
## thoughts
首先发现我们可以通过 $n-1$ 次询问 $1$ 得到树中每个点的深度，对每个点进行一次询问 $2$ 就可以得到这个点的所有儿子。
## Q & A
::::info[Q1&A1]
Q：这样询问次数正确吗？  
A：这样会输出 $2n-2+\sum_{u\neq 1} siz_u$ 个数，在树是一条链的时候是 $O(n^2)$ 级别的，显然不能通过本题。
::::
::::info[Q2&A2]
Q：如何优化？  
A：设树的儿子数为 $k$，我们已经求出了前 $k-1$ 棵子树，那么最后一棵子树可以直接用这棵树减去前 $k-1$ 棵子树求出。  
考虑用所有的轻儿子求出重儿子，发现这样是正确的。
:::success[比较感性的证明]
我们可以少输出 $\sum siz_{hson_u}$ 个数，在树是一条链的时候优化显著，减少了 $O(n^2)$ 级别；在树是菊花时几乎没有优化，但菊花不优化时就能过；如果树形如一条长为 $\sqrt{n}$ 的链，且链上每个点都挂了 $\sqrt{n}$ 个点，那么不优化时大概就是 $O(n)$ 级别的，可以通过；如果树形如一个点挂了 $\sqrt{n}$ 条长为 $\sqrt{n}$ 的链，那么不优化大概就是 $O(n)$ 级别的，可以通过。
:::
::::
::::info[Q3&A3]
Q：怎么找重儿子？  
A：考虑随机几个点，确定它们在哪个儿子的子树中，重儿子大概率就是子树中随机到的点最多的那个；即使不是，子树大小大概率也和重儿子差不多。  
::::
::::info[Q4&A4]
Q：怎么确定一个点在哪棵子树里？  
A：设这个点为 $tmp$，我们对每个儿子 $v$ 询问 $tmp$ 和 $v$ 的距离 $dis$，若 $dis=dep_{tmp}-dep_v$，则 $tmp$ 在 $v$ 的子树中。
::::
::::info[Q5&A5]
Q：应该随机多少次？  
A：只随机一个点即可。
:::success[依旧感性的证明]
在树近似一条链的时候，很大概率会随机到重儿子；其他情况前文已证明不优化是正确的，优化肯定不劣。
:::
::::
## process
首先求出每个点的深度，接下来 dfs，对每个点找出重儿子，找出轻儿子的子树，利用轻儿子的子树求出重儿子的子树。
## code
::::success[code]
```cpp line-numbers
#include <algorithm>
#include <iostream>
#include <vector>
#include <random>
#include <bitset>
#include <ctime>

using namespace std;

const int N = 5099;

int n;
int fa[N], dep[N], hson[N];
vector<int> e[N];
mt19937 rnd(time(0));
bitset<N> vis;

// --------dfs 求 2-n 答案---------
void dfs(int u) {
	if (e[u].empty()) {
		return;
	}
	
	// 1.找到儿子的父亲
	for (auto v : e[u]) {
		if (dep[v] == dep[u] + 1) {
			fa[v] = u;
		}
	}
	
	// 2.找重儿子 
	int tmp = e[u][rnd() % e[u].size()];
	for (auto v : e[u]) {
		if (dep[v] != dep[u] + 1) {
			continue;
		}
		cout << "? 1 " << v << " " << tmp << endl;
		int dis;
		cin >> dis;
		if (dis == dep[tmp] - dep[v]) {		// 若 tmp 在 v 的子树中，则 v 为重儿子 
			hson[u] = v;
		}
	}
	
	// 3.找出轻儿子的子树 
	vis.reset();
	for (auto v : e[u]) {
		if (dep[v] != dep[u] + 1 || v == hson[u]) {
			continue;
		}
		cout << "? 2 " << v << endl;
		int num;
		cin >> num;
		while (num--) {
			int x;
			cin >> x;
			vis[x] = true;
			if (x == v) {
				continue;
			}
			e[v].push_back(x);
		}
	}
	
	// 4.找出重儿子的子树 
	for (auto v : e[u]) {
		if (vis[v] == false && v != hson[u]) {
			e[hson[u]].push_back(v);
		}
	}
	
	// 递归求解 
	for (auto v : e[u]) {
		if(dep[v] != dep[u] + 1) {
			continue;
		}
		dfs(v);
	}
}

signed main() {
	cin >> n;
	dep[1] = 1;
	for (int i = 2; i <= n; ++i) {
		cout << "? 1 " << 1 << " " << i << endl;
		int x;
		cin >> x;
		dep[i] = x + 1;
	}
	for (int i = 2; i <= n; ++i) {
		e[1].push_back(i);
	}
	
	dfs(1);
	
	cout << "! ";
	for (int i = 2; i <= n; ++i) {
		cout << fa[i] << " ";
	}
	cout << endl;
	return 0;
}
```
::::
