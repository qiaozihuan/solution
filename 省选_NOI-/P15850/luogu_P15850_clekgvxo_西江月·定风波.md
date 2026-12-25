无法想到这个题。

我们先来想弱化版：对小写字母的字符串进行消消乐，然后多次区间查询。

稍微想一想就会发现常规方法没法做。

+ 考虑合并区间，然而你发现区间端点处可以消掉，无法在合理的复杂度下维护。

+ 考虑作差来算一段区间，你发现这个东西不能直接减，比如 `bba` 消完剩 $1$，`b` 消完也剩 $1$，然而 `ba` 消完剩 $2$，所以肯定不能这样。

那现在要关心的是，取 $[l,r]$ 这一段区间消完之后到底会剩多少个。

加一个字符其实有两种可能：

+ 往栈顶加入一个字符。
+ 删掉栈顶字符。

然后你发现，你可以依据这个栈 $O(1)$ 建出一个 Trie，存储对于每一个前缀，栈中自底向上的字符串。那么加字符就是往子节点走，删字符就是往父节点走。

那这样如何解决上面 `bba` 的问题呢？我们可以发现，这第二个 `b` 会往父节点走，所以我们不能单纯用祖先关系刻画，而是考虑用距离刻画。因为往父节点走和子节点走距离都 $+1$。

那这个 `b` 距离 $+1$ 的贡献什么时候会被消掉呢？显然得在加完这个 `b` 的同一节点再加个 `b`，可以发现，这样就回到了最初加 `b` 前的位置。那么中间就要走完回到原点。假设中间至多由 $k$ 个走完回到原点的区间构成，这些区间不相交、完整覆盖了中间部分，我们可以直接研究其中的一个。不难发现它的一个字符应该和最后一个字符匹配，不然与至多 $k$ 个矛盾。因此归纳下去即可得出结论：任意一段走回原点的路径对应的一段字符必定消空。

那么这个 `b` 有可能会和配不掉的 `b` 配掉吗？根据前面的结论，如果两个 `b` 配不掉，加入后一个 `b` 的时候肯定不在原来的点，那么距离依旧 $+1$。不会配掉。

因此我们记录长度为 $i$ 的前缀在 Trie 上的位置 $p_i$。查询区间 $[l,r]$ 的答案就是 $p_{l-1}$ 和 $p_r$ 的距离。

现在的问题是，值域 $10^9$，我们要怎么做呢？

可以发现其实这棵 Trie 上要存的指向子节点的指针很少，只有 $O(n)$ 个。因此可以拿 `unordered_map` 维护 Trie。

如果在机房，千万不要脑抽写成这样，不然你发现的时候憋笑会很痛苦：

```cpp
return dep[u] + dep[v] - dep[2 * lca(u, v)];
```

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, q, c[1000005], dep[1000005], f[1000005][22], pos[1000005], u, cnt;
unordered_map<int, int> tr[1000005];
stack<int> S;
void dfs(int u, int fa){
	dep[u] = dep[fa] + 1;
	for (auto tmp : tr[u]){
		int v = tmp.second;
		if (v == fa)
			continue;
		dfs(v, u);
	}
}
void ini(){
	for (int j = 1; j <= 19; j++)
		for (int i = 1; i <= n; i++)
			f[i][j] = f[f[i][j - 1]][j - 1];
}
int lca(int u, int v){
	if (dep[u] < dep[v])
		swap(u, v);
	for (int i = 19; ~i; i--)
		if (dep[f[u][i]] >= dep[v])
			u = f[u][i];
	if (u == v)
		return u;
	for (int i = 19; ~i; i--)
		if (f[u][i] != f[v][i])
			u = f[u][i], v = f[v][i];
	return f[u][0];
}
int dis(int u, int v){
	return dep[u] + dep[v] - 2 * dep[lca(u, v)];
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
		cin >> c[i];
	for (int i = 1; i <= n; i++){
		if (S.empty() || S.top() != c[i]){
			S.push(c[i]);
			if (!tr[u][c[i]]){
				tr[u][c[i]] = ++cnt;
				f[cnt][0] = u;	
			}
			u = tr[u][c[i]];
		}else{
			S.pop();
			u = f[u][0];
		}
		pos[i] = u;
	}
	dfs(0, 0);
	ini();
	while (q--){
		int l, r;
		cin >> l >> r;
		cout << dis(pos[l - 1], pos[r]) << "\n";
	}
	return 0;
}
```
