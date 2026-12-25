可以把每一个定式的所有字符串拼接到一起去，作为模式串。文本串是棋局中所有的字符串拼接到一起。容易发现由于题目给的合法字符串很有特点，所以不会出现在两个字符串之间跨串合法匹配的情况。

于是本质是一个多模匹配问题，即查找文本串中有哪些模式串出现过，直接跑 ACAM 即可。时间复杂度和空间复杂度均为 $O(n\varSigma)$，$\varSigma$ 为字符集大小，本题是 $8+8+6+1=23$。

::::info[假如你不会 ACAM]
摘自[学习笔记：KMP & ACAM](https://www.luogu.com.cn/article/2hghe6oc)。所以注意本文讨论的是统计有多少个字符串出现过，但是这两个问题可以通过很简单的方式转化。

ACAM（即 AC 自动机），用于解决字符串的多模匹配问题。即给定一个文本串（$t$）和多个模式串（$s_1, s_2, \ldots, s_n$），求出现过多少个模式串，或者每一个模式串出现过多少次。前者比较简单，后者则需要拓扑排序优化。在学习 ACAM 之前，请确保你会 Trie 和 KMP。

由于前者比较简单，所以在本部分将会讲解前者而不是后者。假设给出文本串 `aabcd`，我们需要判断 `aa`，`ab`，`bc` 是否出现过。暴力做法就是对于每一个串跑一遍 KMP，但是这显然太慢了，所以我们考虑将字符串打包成一个 Trie 批量处理。为什么要选择 Trie？我们回顾 KMP 的匹配思想，就是找到下一个合法的字符，也就是前缀相同。由于 Trie 就天生支持前缀匹配，所以必然是 ACAM 的基础。

把这些串扔上一个 Trie（没错，就是普通的 Trie）就长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/bf1wrrb3.png)

然后我们认真想想怎么匹配。到了一个节点，我们已经确保了前缀都是全部相同的，所以新的一个节点就直接在 Trie 上往下找就可以了。但是，假如不存在那个节点怎么办？比如我们匹配到 `aab` 的时候，此时我们在的节点不存在 `b` 这个孩子，该如何继续匹配？并且，假如我们匹配到了 `aa` 这个字符串，到底该如何处理贡献？

这个时候，我们就需要引入两个新的概念了：失配指针和虚儿子。这个失配指针，表示在某一个节点假如匹配成功，应该到哪里去贡献。（不是，所以为什么叫失配指针啊）该到哪里去呢？显然就是到满足是它的一个后缀，且深度最大的节点去。假如没有，那么就指向根。对于上图，可以构造出失配指针如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/6s5dzdan.png)

例如我们匹配了 `aa`，目前在 `aa` 这个节点。那么，就会对于 `aa`，`a` 这两个串有贡献（串肯定是在 AC 自动机中的），所以就直接寻找有哪些串是 `aa`，哪些串是 `a`，然后累加结果即可。为了优化复杂度，我们可以对于一个节点打一个访问标记，表示这一个节点到根的失配指针构成的链都已经贡献过了，这样每一个节点最多会被访问一次，就是 $O(\sum |s_i|)$ 的了。

至于虚儿子，则是匹配不了的时候该跳转到哪里。例如匹配到 `aab`，我们发现 `aa` 此时没有办法向下走了。

![](https://cdn.luogu.com.cn/upload/image_hosting/0c4b0cbo.png)

那么我们可以让 `aa` 这个字符串的 `b` 儿子直接对应到 `aab` 的最长在 ACAM 上的后缀，在本例里是 `ab`。那么，这样遇到不能匹配的情况的时候，还是可以直接通过跳转儿子来得到应该到的位置。虽然有人说这也算失配指针，但是我认为这个和失配指针有本质区别。

但是，这两个东西怎么求啊？其实很简单，可以使用 bfs 配合递推思想。首先，根由于没有后缀了，所以失配指针肯定指向自己，所有的虚儿子也指向自己。由于全局数组初始化为 $0$，所以我们令根为 $0$ 会方便很多。然后呢，根的所有儿子的失配指针和虚儿子都指向根，这一点也很显然。

然后，我们考虑如何从一个节点的父亲递推到这一个节点。注意，由于父亲的所有信息都要被求出，并且其失配指针也要被求出，所以深度小于这个节点的所有节点都应该处理完毕，也就是 bfs 的顺序。首先，这一个节点的失配指针应该指向哪里？首先，它父亲的失配指针已经被求出，所以它父亲的失配指针就是父亲对应的最长后缀。它的失配指针应该指向哪里呢？就是它父亲失配指针的这个儿子。容易发现不管这个儿子是不是虚儿子这样指都是最优的。

虚儿子又应该指向哪里呢？某个字符串的失配指针已经求出来了的话，那么它的虚儿子也应该是失配指针的那个儿子，因为虚儿子是最长后缀，这与失配指针定义恰好相同。所以说，虚儿子和实儿子的失配指针指向的其实是同一个东西……

具体代码实现的时候可以在处理这个节点的时候计算它的虚儿子和实儿子的失配指针，这样会好写一点。看代码吧：

```cpp line-numbers
queue<int> q;
void get_fail() {
	t[0].fail = 0; //根节点失配指针指向自己，可以不写
	for(int i = 0; i < 26; i ++ ) {
		if(t[0].ch[i]) {
			t[t[0].ch[i]].fail = 0; //第一层失配指针指向根节点，可以不写
			q.push(t[0].ch[i]); //节点入队
		}
	}
	while(!q.empty()) { //bfs
		int u = q.front(); q.pop();
		for(int i = 0; i < 26; i ++ ) { //检查所有儿子
			int v = t[u].ch[i];
			if(v) { //如果是实儿子
				t[v].fail = t[t[u].fail].ch[i]; //计算失配指针
				q.push(v); //入队
			}
			else t[u].ch[i] = t[t[u].fail].ch[i]; //虚儿子
		}
	}
}
```

查询是容易的，之前已经讲过了。直接放代码：

```cpp line-numbers
void AutoAC() {
	int u = 0; //从根开始
	for(int i = 0; i < T.size(); i ++ ) {
		int v = t[u].ch[T[i] - 'a'];
		while(v && t[v].cnt != -1) { //对于失配指针链上的节点贡献
			ans += t[v].cnt; //累加贡献
			t[v].cnt = -1; //打标记
			v = t[v].fail; //跳转指针
		}
		u = t[u].ch[T[i] - 'a']; //往儿子走
	}
}
```
::::

::::success[code]
```cpp
#include <bits/stdc++.h>
#define endl '\n'
using namespace std;

const int N = 2000 + 5;
const int M = 800000 + 5;
int n, m, pos[130], cnt = 0, ans = 0;
bool hs[N];
struct Node { int ch[26], fail; bool vis; vector<int> cnt; } t[M];
string s, T, name[N];
string dz = "KQBNRPabcdefghx12345678";
queue<int> q;

void insert(int num, string s) {
	int u = 0;
	for(int i = 0; i < s.size(); i ++ ) {
		int k = pos[s[i]];
		if(!t[u].ch[k]) t[u].ch[k] = ++ cnt;
		u = t[u].ch[k];
	}
	t[u].cnt.push_back(num);
}

void get_fail() {
	for(int i = 0; i < dz.size(); i ++ ) if(t[0].ch[i]) q.push(t[0].ch[i]);
	while(!q.empty()) {
		int u = q.front(); q.pop();
		for(int i = 0; i < dz.size(); i ++ ) {
			int v = t[u].ch[i];
			if(v) {
				t[v].fail = t[t[u].fail].ch[i];
				q.push(v);
			}
			else t[u].ch[i] = t[t[u].fail].ch[i];
		}
	}
}

void AutoAC() {
	int u = 0;
	for(int i = 0; i < T.size(); i ++ ) {
		int v = t[u].ch[pos[T[i]]];
		while(v && !t[v].vis) {
			for(auto x : t[v].cnt) hs[x] = true; 
			t[v].vis = true;
			v = t[v].fail;
		}
		u = t[u].ch[pos[T[i]]];
	}
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	for(int i = 0; i < dz.size(); i ++ ) pos[dz[i]] = i;
	cin >> n >> m;
	for(int i = 1; i <= n; i ++ ) {
		int k; cin >> k;
		getline(cin, name[i]);
		getline(cin, name[i]);
		s.clear();
		for(int i = 1; i <= k; i ++ ) {
			string nw; cin >> nw;
			s += nw;
		}
		insert(i, s);
	}
	get_fail();
	for(int i = 1; i <= m; i ++ ) {
		string nw; cin >> nw;
		T += nw;
	}
	AutoAC();
	for(int i = 1; i <= n; i ++ ) if(hs[i]) cout << name[i] << endl;
	return 0;
} 
```
::::
