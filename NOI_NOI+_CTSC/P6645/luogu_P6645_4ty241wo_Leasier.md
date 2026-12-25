Update on 2024.12.29：感谢 [ppip](https://www.luogu.com.cn/user/374433)。

---

首先考虑 $S$ 给定时如何求解答案。

若 $S$ 中所有区间交起来非空，设这个交为 $[l_0, r_0]$，则我们只需找出以 $l_0$ 为左端点的最小右端点和以 $r_0$ 为右端点的最小左端点。multiset 维护即可。

若 $S$ 中所有区间交起来为空，我们需要选择两个区间 $[l_1, r_1], [l_2, r_2]$，使得 $r_1 \leq l_2$ 且 $r_2 - l_1$ 尽量小。

~~然后我的脑子在这里短路了 30min。~~

考虑用线段树维护右端点在区间内的左端点最大值、左端点在区间内的右端点最小值和要求 $l_1, r_2$ 均在区间内时的答案，于是不难合并两个区间。

时间复杂度为 $O(w + q(\log q + \log w))$，其中 $w$ 为值域 $10^6$。

注意要在叶子处处理 $r_1 = l_2$ 的情况。

代码：
```cpp
#include <set>
#include <cstdio>

using namespace std;

typedef struct {
	int l;
	int r;
	int maxl;
	int minr;
	int diff;
} Node;

const int N = 4e6 + 7, M = 1e6;
Node tree[N];
multiset<int> s1, s2, s3[M + 7], s4[M + 7];

inline int read(){
	int ans = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9'){
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9'){
		ans = ans * 10 + (ch ^ 48);
		ch = getchar();
	}
	return ans;
}

inline void update(int x){
	int ls = x * 2, rs = x * 2 + 1;
	tree[x].maxl = max(tree[ls].maxl, tree[rs].maxl);
	tree[x].minr = min(tree[ls].minr, tree[rs].minr);
	tree[x].diff = min(tree[ls].diff, min(tree[rs].minr - tree[ls].maxl, tree[rs].diff));
}

void build(int x, int l, int r){
	tree[x].l = l;
	tree[x].r = r;
	if (l == r){
		tree[x].maxl = -1e9;
		tree[x].minr = 1e9;
		tree[x].diff = 2e9;
		return;
	}
	int mid = (l + r) >> 1;
	build(x * 2, l, mid);
	build(x * 2 + 1, mid + 1, r);
	update(x);
}

void modify(int x, int pos){
	if (tree[x].l == tree[x].r){
		if (s3[pos].empty()){
			tree[x].maxl = -1e9;
		} else {
			tree[x].maxl = *(--s3[pos].end());
		}
		if (s4[pos].empty()){
			tree[x].minr = 1e9;
		} else {
			tree[x].minr = *s4[pos].begin();
		}
		tree[x].diff = tree[x].minr - tree[x].maxl;
		return;
	}
	if (pos <= (tree[x].l + tree[x].r) >> 1){
		modify(x * 2, pos);
	} else {
		modify(x * 2 + 1, pos);
	}
	update(x);
}

int main(){
	int q = read();
	build(1, 1, M);
	for (register int i = 1; i <= q; i++){
		int l, r, l0, r0;
		char op;
		do {
			op = getchar();
		} while (op < 'A' || op > 'R');
		l = read();
		r = read();
		if (op == 'A'){
			s1.insert(l);
			s2.insert(r);
			s3[r].insert(l);
			s4[l].insert(r);
		} else {
			s1.erase(s1.find(l));
			s2.erase(s2.find(r));
			s3[r].erase(s3[r].find(l));
			s4[l].erase(s4[l].find(r));
		}
		modify(1, l);
		modify(1, r);
		l0 = *(--s1.end());
		r0 = *s2.begin();
		if (l0 < r0){
			printf("%d\n", *s4[l0].lower_bound(r0) - *(--s3[r0].upper_bound(l0)));
		} else {
			printf("%d\n", tree[1].diff);
		}
	}
	return 0;
}
```
