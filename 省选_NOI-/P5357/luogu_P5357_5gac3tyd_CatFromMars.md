这篇题解希望真正从零开始谈论 AC 自动机，而不是像很多题解一样起手式就是 $\operatorname{fail}$ 指针的求解，我觉得这样也太高妙了 QAQ。
# 概述
做一些约定：border 的定义是对于一个字符串 $S$，如果它的一个**与它不相等的**前缀 $T$ 同时也是它的一个后缀，则称 $T$ 是 $S$ 一个 border。特别的，在 AC 自动机里面，我们认为**模式串中别的串的前缀**如果等于 $S$ **的后缀**也可以作为 $S$ 的 border，不一定必须是 $S$ 自己的前缀。记号 $S[l, r]$ 代表字符串 $S$ 中区间为 $[l, r]$ 的子串。

AC 自动机能够完成这样一件事情：对于一个模式串集合 $T = \{T_1, T_2, T_3, \dots, T_m\}$，找到其中每个字符串在 $S$ 中出现的所有位置。

众所周知，子串可以看成前缀的一个后缀，于是我们考虑 $S[1,i]$ 这个前缀中哪些后缀在集合 $T$ 中。如果可以找到一个 $T_x$ 满足 $T_x$ **的前缀**和 $S[1, i]$ **的后缀匹配最长**，我们记录这样一个最长的 $T_x$ 前缀为 $P$，那么 $P$ 在 $T$ 中出现的所有 border 就是以 $i$ 为结尾出现的子串。这是显而易见的。为什么要求出这样一个 $T_x$ 呢？因为这样我们就把匹配问题变成了两部分，一部分是找到这个 $P$，这个问题和 $S,T$ 都有关；另一部分是找到 $P$ 中所有在 $T$ 出现过的 border，这个问题仅和 $T$ 有关，可以预处理。

首先考虑第一个问题。既然是和字符串的前缀匹配，自然的想到了对于集合 $T$ 内的串建立 Trie 树。对于 $S[1, i - 1]$ 的 $P$，往外拓展一个 $c = s_i$，记 Trie 上代表 $P$ 的节点为 $u$。如果在 $u$ 恰好有一个走 $c$ 边的儿子，那么直接扩展 $P$ 一定是最优的。否则我们将不断跳 $P$ 的最长 border，直到这个点拥有一个走 $c$ 边的儿子。这一部分可以结合 kmp 来理解。而对于第二部分本身就是不断跳 $u$ 的 border。

于是关键的问题在于，对于 Trie 树上每个点 $u$，我们希望找到它最长的 border 所在的点，记作 $\operatorname{fail}(u)$。

对于第一个问题，我们同时还要维护 $\operatorname{T}(u, c)$ 代表 Trie 树上 $u$ 节点下一个走 $c$ 边会走到的点。这二者是同时求解的。如果 $u$ 拥有 $c$ 边的儿子，那么显然 $\operatorname{T}(u, c)$ 就是这个儿子。否则的话我们就需要不断地走最长的 border，也就是 $\operatorname{fail}$ 指针来找到拥有 $c$ 边的位置，当然这就是 $\operatorname{T}(\operatorname{fail}(u), c)$。而对于 $\operatorname{fail}(u)$ 的求解也很简单，对于树边 $\operatorname{T}(u, c) = v$ 本质就是不断走 $u$ 的 border 找到拥有 $c$ 边的节点，和上面同理，即 $\operatorname{fail}(v) = \operatorname{T}(\operatorname{fail}(u), c)$。

简单而言，AC 自动机就是 $\operatorname{T}$ 这样一张转移图。

我们很容易写出一份构造的代码：

```cpp
void Insert(string str) {
	int n = str.size(), now = 0;
	for(int i = 0; i < n; i++) {
		int v = str[i] - 'a';
		if(!T[now][v]) T[now][v] = ++tot;
		now = T[now][v];
		if(i == n - 1) cnt[now]++;//记录子串结尾信息
	}
}
void build() {
	queue <int> que;
	for(int i = 0; i < 26; i++)
		if(T[0][i])
			que.push(T[0][i]);

	while(!que.empty()) {
		int u = que.front(); que.pop();
		for(int i = 0; i < 26; i++) {
			int v = T[u][i];
			if(!v) {//非树边
				T[u][i] = T[fail[u]][i];
				continue;
			}
			fail[v] = T[fail[u]][i];//树边
			que.push(v);
		}
	}
}
```

而暴力的不断找子串是这样的：

```cpp
int qry(string str) {
	int now = 0, rest = 0;
	for(int i = 0; i < str.size(); i++) {
		now = T[now][str[i] - 'a'];//不断找到最长可以匹配到的前缀
		for(int nn = now; nn; nn = fail[nn])
			//nn 代表子串在 Trie 树上的节点
	}
	return rest;
}
```
# 优化

因为这是暴力的找到所有子串所以最坏的时候仍然可能产生规模为 $O(|S||T|)$ 的枚举量。

但是如果我们将 $\operatorname{fail}(u)$ 看作 $u$ 节点的父亲连一条边，那么会建立一颗 fail 树。$u$ 节点代表的串所有的 border 都是这棵树中 $u$ 的祖先。我们可以利用 fail 树的结构来压缩寻找 $P$ 的所有 border 的过程。值得注意的是 $\operatorname{fail}(u)$ 不一定就是 $u$ 在 Trie 上的祖先。因为正如一开始所约定的，$S$ 的 border 不一定是 $S$ 自己的前缀。

以这道题为例，对于 $S$ 的每个前缀 $S[1, i]$ 找到 $P$ 后给 Trie 树上对应节点 $f_u\gets f_u + 1$。树上的一个前缀出现次数，就是 fail 树上的子树和。直接维护即可。可以实际建立出树的形态自顶而下递归求解，而其它题解中所谓的“拓扑排序优化”只不过是自下至顶求解，这本质没有什么不同。

代码：
```cpp
int cnt[N + 10], ans[N + 10];
void topo() {
	queue <int> que;
	for(int i = 1; i <= tot; i++)
		if(!deg[i])
			que.push(i);
	while(!que.empty()) {
		int u = que.front(); que.pop();
		int v = fail[u];
		for(int i = 0; i < vec[u].size(); i++)//vec[u] 里面是 u 节点代表的字符串的编号
			ans[vec[u][i]] = cnt[u];
		deg[v]--;
		cnt[v] += cnt[u];
		if(!deg[v]) que.push(v);
	}
}
void qry(string q) {
	int now = 0;
	for(int i = 0; i < q.size(); i++) {
		int c = q[i] - 'a';
		now = T[now][c];
		cnt[now]++;
	}
	topo();
}
```

说在最后的吐槽：我自己一开始学 AC 自动机的时候，一直没能完全理解这个过程。网络上大部分文章都是以 fail 指针作为起手式，或者说简单讲两句就开始 fail 指针，这也太神秘了，希望这篇文章能够帮助一些像我一样没办法一下子就理解的人 qwq。
