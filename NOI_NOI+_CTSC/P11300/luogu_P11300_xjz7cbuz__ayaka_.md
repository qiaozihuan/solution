### 思路

下文将每个点的亮度称为 $a_i$。

首先我们的 $K$ 个考古学家每个都需要刚好走到一个没被访问过的叶节点，因此我们设每个点子树内还没被访问过的叶节点数量为 $p_i$。

那我们只要对于每个点使其亮度 $a_i=L-p_i$，每次下传的时候维护一下，注意一下没访问过的点就做完了。

欸，做完了吗？不对啊！我们的最大亮度 $L$ 是可以远小于 $K$ 的，那我们的 $a_i$ 可能是负数啊！

所以正解就是改为 $a_i=\max(L-p_i,0)$ 就可以了。接下来是证明。



首先我们无法只用亮度 $0$ 与 $1$ 表示叶节点没跑完与跑完来完成这个程序的原因是，我们不能走回头路，每个点只能看到自己的儿子，因此在亮度上传到上方的点前，可能下面的点就已经被访问完了，亮度没有同步。此时就可能出现重复访问的问题。

接下来，回到我们上方的定义。对于 $a_i$ 始终非负的子树就不过多赘述了。我们考虑 $a_i$ 初始为负数的情况。

我们假设一个图，点 $0,1,2,\dots,L$ 依次连成一条链，最后的第 $L$ 个点还有 $K$ 个儿子，在 $L$ 点构成一个菊花图。$K>L$。我们每次至多让标记上传一层，因此，我们的亮度 $a_i$ 在每次访问一个叶节点后也就会这样变化：

$$ 0,0,0,\dots,0,0,1 \\
   0,0,0,\dots,0,2,2 \\
   0,0,0,\dots,3,3,3 \\
   \cdots \\
   0,L-1,L-1,\dots,L-1,L-1,L-1 \\
   L,L,L,\dots,L,L,L
$$

可以发现我们链尾的亮度至多在 $L$ 轮后就可以让最上面的链头与自身亮度同步，而我们从 $0$ 到 $L$ 的亮度变化又正好 $L$ 次，因此可以证明我们并不会出现亮度不同步而导致重复访问的问题。

因此，我们可以证明我们做法的正确性。这样我们就做完了。具体的实现请看代码。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int leaf[5005];
vector<int> e[5005], p;
pair<int, vector<int>> t;
void dfs(int u) {
	int bj = 0;
	leaf[u] = 0;
	for (int v : e[u]) {
		dfs(v);
		bj++;
		leaf[u] += leaf[v];
	}
	if (!bj) leaf[u] = 1;
	return ;
}
void set_light(int level);
pair<int, vector<int>> take_path(int corridor);
void archaeologist(int N, int K, int L, vector<int> map, int lightlevel, vector<int> paths) {
	for (int i = 0; i < N; i++) e[i].clear(), leaf[i] = 0;
	for (int i = 1; i < N; i++) e[map[i]].emplace_back(i);
	dfs(0);
	int u = 0;
	p = paths;
	while (1) {
		if (!p.size()) {
			set_light(L);
			break;
		}
		int son = -1, num = 0, sum = 0, v = -1;
		for (int i = 0; i < (int)p.size(); i++) {
			sum += L - p[i];
			if (p[i]) num++;
			else son = i;
			if (p[i] != L) v = i;
		}
		if (son != -1) {
			set_light(max(0, L - leaf[u] + num + 1));
			t = take_path(son);
		} else {
			set_light(max(0, L - sum + 1));
			t = take_path(v);
		}
		u = t.first;
		p = t.second;
	}
	return ;
}
```
