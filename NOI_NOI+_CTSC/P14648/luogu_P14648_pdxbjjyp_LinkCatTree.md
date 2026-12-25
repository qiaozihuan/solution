模拟赛做到了。

如果不仔细想的话会觉得和某道典题很像（忘记是哪题了），大致也是增删字符、打印，不过打印操作对应到本题中变成了 $\texttt{ENTER}$ 和 $\texttt{TAB}$ 两个操作的组合。于是我们考虑类似的用 Trie 树随便做一下……不过这当然是错的。

:::info[一个很简单的反例]

```
3
ab
a
bcdef
```

显然 $\texttt{ab} \rightarrow \texttt{a}$ 时，如果类似上面的需要三次操作 $\texttt{ETB}$，实际上由于 $\texttt{Enter}$ 操作已经清空了文本框，更优的方案是 $\texttt{Ea}$。

:::

显然 Trie 树上的每个点都必须向其所有子树遍历一次（以提供所有前缀），而反例的发生是因为：某一个节点在结束了一颗子树的打印后，由于最后一个打印操作清空了文本框，**直接通过追加字符**回到该节点所需代价比**使用 $\texttt{TAB}$ 操作后再删字符**回退至该节点**更优**。

这样子看起来不太好贪心，我们考虑**动态规划**：令 $f_{p,0/1}$ 表示**当前**在 Trie 上的节点 $p$，打印完子树中的所有串，**否是**回到 $p$ 节点的最小代价。我们分别考虑 $f_{p,0/1}$ 的转移（规定 $dep_p$ 表示字典树上 $p$ 与根的距离，$tag_p$ 表示字典树上当前点对应原串数量）。

1. $f_{p,1}$：必须回到当前节点。考虑遍历其儿子 $q$，首先必须 $1$ 的代价在 $p$ 对应字符串后面追加一个字符前往 $q$ 所在子树，在退回点 $p$ 时存在两种方案：从 $q$ 点删除一个字符；或者不管 $q$ 子树最后打印了啥，直接从根重新返回 $p$ 节点。也即（注意打印当前点上的串）：

$$f_{p,1} = tag_p \times 2 + \sum_{q \in son_p} (1 + \min \{f_{q,1} + 1, f_{q,0} + dep_p\})$$

2. $f_{p,0}$：无需返回根节点。考虑对于叶子节点，也就是 $\texttt{ETETE...E}$，而对于非叶子节点，我们必须从儿子子树中或自己对应的串之中挑出**恰好一个**直接流放，发现只需要在 $f_{p,1}$ 上修改很少的部分。考虑再额外记录一个最小的 $f_{p,0}-f_{p,1}$ 值 $mn$，对于本身就有需要打印的串的点有 $mn \leftarrow -1$，对于每个儿子 $q$ 有：

$$mn \leftarrow \min \{mn, 1 + f_{q,0} - (1 + \min \{f_{q,1} + 1, f_{q,0} + dep_p\})\}$$

通过以上 dp 过程我们已经能够求出**所需最小操作步数**，方案只需要再遍历一遍、通过 dp 转移构造即可，时空复杂度均为 $\mathcal{O}(S)$。

```cpp
%:include <bits/stdc++.h>
using namespace std;

# define il inline
const int N = 1e6 + 5;
int n, cur [N], len [N], id, ansl;
char str [N], ans [N << 2];
namespace Trie {
	int ch [N][26], tag [N], sz = 1;
	int dep [N], f [N][2], dir [N];
	il void insert (const char* str, int len) {
		int now = 1;
		for (int i = 1; i <= len; i++) {
			int dir = str [i] - 'a';
			if (!ch [now][dir]) {
				ch [now][dir] = ++sz;
				dep [sz] = i;
			}
			now = ch [now][dir];
		}
		++tag [now];
	}
	il void solve (int p) {
		int mn = 1e9;
		if (tag [p]) {
			mn = dir [p] = -1;
			f [p][1] = 2 * tag [p];
		}
		for (int i = 0, q; i < 26; i++) {
			if (!(q = ch [p][i])) continue ;
			solve (q);
			int val = 1 + min (f [q][1] + 1, f [q][0] + dep [p]);
			int w = (1 + f [q][0]) - val;
			if (w < mn) mn = w, dir [p] = i; f [p][1] += val;
		}
		f [p][0] = f [p][1] + mn;
	}

	char stk [N]; int tp;
	il void print_ans (int p, int d) {
		for (int i = 0, q; i < 26; i++) {
			if (!(q = ch [p][i])) continue ;
			if (!d && i == dir [p]) continue ;
			ans [++ansl] = i + 'a';
			if (f [q][1] + 1 <= f [q][0] + dep [p]) {
				stk [++tp] = i + 'a', print_ans (q, 1), --tp;
				ans [++ansl] = 'B';
			}
			else {
				stk [++tp] = i + 'a', print_ans (q, 0), --tp;
				for (int j = 1; j <= tp; j++) ans [++ansl] = stk [j];
			}
		}
		if (d || dir [p] >=0) {
			for (int i = 1; i <= tag [p]; i++) {
				ans [++ansl] = 'E', ans [++ansl] = 'T';
			}
		}
		if (d) return ;
		if (dir [p] < 0) {
			for (int i = 1; i < tag [p]; i++) {
				ans [++ansl] = 'E', ans [++ansl] = 'T';
			}
			ans [++ansl] = 'E';
			return ;
		}
		ans [++ansl] = dir [p] + 'a';
		stk [++tp] = dir [p] + 'a';
		print_ans (ch [p][dir [p]], 0), --tp;
	}
}
# define tat Trie

int main ( /* QAQ */ ) {
	freopen ("tmp.in", "r", stdin);
	scanf ("%d", &n);
	for (int i = 1; i <= n; i++) {
		scanf ("%s", str + cur [i] + 1);
		len [i] = strlen (str + cur [i] + 1), (len [i] > len [id]) && (id = i);
		cur [i + 1] = cur [i] + len [i], tat :: insert (str + cur [i], len [i]);
	}
	tat :: solve (1);
	printf ("%d\n", tat :: f [1][0]);
	tat :: print_ans (1, 0);
	printf ("%s\n", ans + 1);
	return 0;
}
```

花絮：赛时手欠把 `mn = 1e9` 写成了 `mn = 0` 并成功通过下发的所有大样例，怒挂 80 分。
