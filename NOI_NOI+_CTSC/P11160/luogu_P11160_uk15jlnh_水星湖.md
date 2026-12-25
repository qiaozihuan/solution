01trie 子树加 $k$。

依旧是从低位到高位建 trie 树。考虑全局加 $k$ 怎么做。容易想到打 tag。给每个节点维护一个 $tag_i$，表示以 $i$ 为根的 trie 树要加 $tag_i$。

考虑下传 tag，如果当前子树要加 $k$，且 $k$ 是偶数，那么就是两个子树都要加 $\frac{k}{2}$。否则先对这个子树做一遍全局加，然后两个子树的 tag 加上 $\frac{k-1}{2}$ 即可。这样复杂度是 $\log^2 V$ 的。注意到全局加不需要做完，先交换左右子树，然后给两个子树 tag 加上之后，给要递归进行全局加的子树 tag 再加 $1$ 即可。这样全局加 $k$ 可以做到 $O(\log V)$。

再考虑子树加 $k$ 怎么做。这个子树的根到 trie 树的根的所有点构成的二进制数是所有要修改的数的低若干位。

子树加 $k$ 会改变这些数子树外的位的值，导致会把整个子树合并到另一个子树上。先对这些位与 $k$ 的低位相加得到另一棵子树。然后对当前进行子树加操作的子树的 tag 加上原有的低位与 $k$ 相加得到的数的高位构成的二进制数。并把这个子树与另一个子树做 trie 树合并。复杂度均摊是 $O(n\log V)$ 的。


```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 5e5 + 5;
int ch[N * 35 * 2][2], sz[N * 35 * 2], t[N * 35 * 2], tot = 1;
void apply(int &p, int v) {
	if(!p) return;
	t[p] += v;
}
void pushdown(int p) {
	apply(ch[p][0], t[p] / 2);
	apply(ch[p][1], t[p] / 2);
	if(t[p] & 1) {
		swap(ch[p][0], ch[p][1]);
		apply(ch[p][0], 1);
	}
	t[p] = 0;
}
void ins(int s) {
	int p = 1;
	for(int i = 0; i < 32; i++) {
		sz[p]++;
		pushdown(p);
		int c = s >> i & 1;
		if(!ch[p][c]) ch[p][c] = ++tot;
		p = ch[p][c];
	}
	sz[p]++;
}
void ers(int s) {
	int p = 1;
	for(int i = 0; i < 32; i++) {
		sz[p]--;
		pushdown(p);
		int c = s >> i & 1;
		p = ch[p][c];
	}
	sz[p]--;
}
int merge(int x, int y) {
	if(!x || !y) return x | y;
	sz[x] += sz[y];
	pushdown(x);
	pushdown(y); 
	ch[x][0] = merge(ch[x][0], ch[y][0]);
	ch[x][1] = merge(ch[x][1], ch[y][1]);
	return x;
}
void upd(int &p, int &q, int x, int k, int v, int d) {
	if(!p) return;
	if(!q) q = ++tot;
	if(d == k) {
		int tmp = p; p = 0;
		t[tmp] += (x + v) >> k;
		q = merge(q, tmp);
		return;
	}
	pushdown(p); pushdown(q);
	int c1 = x >> d & 1, c2 = (x + v) >> d & 1;
	upd(ch[p][c1], ch[q][c2], x, k, v, d + 1);
	sz[p] = sz[ch[p][0]] + sz[ch[p][1]];
	sz[q] = sz[ch[q][0]] + sz[ch[q][1]];
}
int qry(int s) {
	int p = 1;
	for(int i = 0; i < 32; i++) {
		int c = s >> i & 1;
		pushdown(p);
		if(!sz[ch[p][c]]) return i;
		p = ch[p][c];
	}
	return 32;
}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int q; cin >> q;
	int rt = 1;
	while(q--) {
		int op, x; cin >> op >> x;
		if(op == 1) {
			ins(x);
		} 
		if(op == 2) {
			ers(x);
		}
		if(op == 3) {
			int k, v; cin >> k >> v;
			upd(rt, rt, x & ((1ll << k) - 1), k, v, 0);
		}
		if(op == 4) {
			cout << (1ll << qry(x)) << '\n';
		}
	}

}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```
