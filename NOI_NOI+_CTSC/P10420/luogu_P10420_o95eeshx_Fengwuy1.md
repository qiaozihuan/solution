前置知识：SAM。

如果不知道可以直接[传送](https://oi-wiki.org/string/sam/)。

阅读题目，看到子串，我们会想到 SAM。我们可以发现 $endpos$ 的大小就是该字符串出现的次数。所以题目就是在问我们 $endpos=i(1\le i\le |S|)$ 的子串有多少个。

拿样例为例：

它所构建的 SAM 如下：
![](https://cdn.luogu.com.cn/upload/image_hosting/ihcf4leq.png)
我们不妨将其蓝色边抽出来，变成一棵树，我们把这颗树叫 **parent 树**。我们设节点 $i$ 的 $endpos$ 等价类的大小为 $sz_i$。我们会发现 $sz_i$ 可以在树上求出。对于 $sz_u$ 来讲它的求法如下：
$$
  sz_u=sz_u+\sum_{v \in u} sz_v
$$
初始时，虚拟节点的 $sz_i=0$，非虚拟节点的 $sz_i=1$。

然后我们需要求出每个节点的子串有多少个。由 $endpos$ 的性质得到就是 $len_i - len_{link_i}$。

最后答案累加一下就行了。

::::success[AC code：]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6+5;
char s[N];
long long ans[N];
int tot, last;
struct node {
	int link;
	int len;
	int ch[26];
	int sz;
} sam[N << 1];
void init() {
	tot = 1, last = 1;
	sam[1].link = -1;
	sam[1].sz = 1;
	sam[1].len = 0;
	memset(sam[1].ch, -1, sizeof sam[1].ch);
}
vector<int> parent[N << 1];
void insert_SAM(int c) {
	int p = last;
	int nw = ++tot;
	sam[nw].len = sam[p].len + 1;
	sam[nw].sz = 1;
	memset(sam[nw].ch, -1, sizeof sam[nw].ch);
	while (p != -1 && sam[p].ch[c] == -1) {
		sam[p].ch[c] = nw;
		p = sam[p].link;
	}
	if (p == -1) {
		sam[nw].link = 1;
	}
	else {
		int q = sam[p].ch[c];
		if (sam[p].len + 1 == sam[q].len) {
			sam[nw].link = q;
		}
		else {
			int clone = ++tot;
			sam[clone].len = sam[p].len + 1;
			memcpy(sam[clone].ch, sam[q].ch, sizeof sam[q].ch);
			sam[clone].link = sam[q].link;
			while (p != -1 && sam[p].ch[c] == q) {
				sam[p].ch[c] = clone;
				p = sam[p].link;
			}
			sam[q].link = sam[nw].link = clone;
		}
	}
	last = nw;
}
void build_parent() {
	for (int i = 2; i <= tot; i++) {
		parent[i].push_back(sam[i].link);
		parent[sam[i].link].push_back(i);
	}
}
void get_sz(int u, int fa) {
	for (int v : parent[u]) {
		if (v == fa)
			continue;
		get_sz(v, u);
		sam[u].sz += sam[v].sz;
	}
}
void get_ans() {
	for (int i = 2; i <= tot; i++) {
		ans[sam[i].sz] += sam[i].len - sam[sam[i].link].len;
	}
}
signed main() {
	scanf("%s", s + 1);
	int l = strlen(s + 1);
	init();
	for (int i = 1; i <= l; i++)
		insert_SAM(s[i] - 'a');

	build_parent();
	get_sz(1, 0);
	get_ans();
	for (int i = 1; i <= l; i++) {
		printf("%lld\n", ans[i]);
	}
	return 0;
}
```
::::
