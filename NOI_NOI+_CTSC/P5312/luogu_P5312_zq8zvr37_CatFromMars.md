一点一点来，没有那么难。

没有 3 操作的情况。将序列划分成 $[1, p]$ 为有序的前缀，$[p+1, n]$ 为无序的后缀。求和的话就是 $[l, r]$ 根据 $p$ 划分成两部分计算，合并的话可以对两部分分别建立一颗权值线段树，合并起来就暴力加点进去。不过结合一下 3 操作，你发现这个东西换成 01trie 它也是完全可以的。从最高位到最低位插入，每一个子树可以计算和和排名，扫一下做完了。

没有 4 操作的情况，考虑暴力拆位成 $O(\log V)$ 位，按照位置维护。令全局最终结果都要异或 $t$。插入一个数，实际插入的 $x' = x \operatorname{xor} t$。维护前缀和直接维护每一位的前缀和即可，计算区间和就是用 $t$ 的每一位和前缀和信息算贡献。

---
缝合一下，现在这个做法应该很显然了。

将序列分成 $[1, p]$ 代表有序前缀，$[p+1, n]$ 代表无序后缀这两部分。

为了计算有序前缀维护一个 01trie 和两个标记 $t_1, t_2$。代表 01trie 中每个元素异或 $t_1$ 后有序，然后每个数再异或 $t_2$。这样的话才能维护 4 和 3 操作的复合。每一个节点维护 $c_i$ 代表子树中第 $i$ 位出现了多少个 $1$，$r$ 代表子树中有多少数。然后就很容易询问一个前缀和了。

为了计算无序的后缀，只需要暴力拆位维护前缀和和 $t$ 标记即可。

时间复杂度和空间复杂度都是 $O(n\log^2 V)$。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 2e5;
int n, pos, len;
bool qwq = 0;
namespace trie {
	struct node {
		int son[2];
		int cnt[30 + 3];
		int r;
		void reset() {
			son[0] = son[1] = 0;
			for(int i = 0; i <= 30; i++)
				cnt[i] = 0;
			r = 0;
		}
	} T[N * 33 + 10];
	int tag = 0, tag2 = 0, tot = 0;
	void org() {
		T[0].reset();
	} 
	void ins(int x) {
		x ^= tag;
		int now = 0;
		for(int i = 30; i >= 0; i--) {
			int w = ((x >> i) & 1);
			T[now].r++;
			for(int j = i; j >= 0; j--)
				if((x >> j) & 1)
					T[now].cnt[j]++;
			
			if(!T[now].son[w]) {
				T[now].son[w] = ++tot;
				T[tot].reset();
			}
			now = T[now].son[w];
		}
		T[now].r++;
	}
	ll qry(int rnk) {
		int now = 0;
		ll sum = 0;
		for(int i = 30; i >= 0; i--) {
			int w = ((tag >> i) & 1);
			if(T[T[now].son[1 - (w ^ 1)]].r >= rnk && T[now].son[1 - (w ^ 1)]) {
				now = T[now].son[1 - (w ^ 1)];
				if((tag2 >> i) & 1)
					sum += 1ll * rnk * (1 << i);
			}
			else {
				int rr = T[T[now].son[1 - (w ^ 1)]].r;
				if(!T[now].son[1 - (w ^ 1)]) rr = 0;
				if(T[now].son[1 - (w ^ 1)]) {
					if((tag2 >> i) & 1)
						sum += 1ll * rr * (1 << i);
					for(int j = 0; j < i; j++) {
						if(((tag ^ tag2) >> j) & 1) sum += 1ll * (rr - T[T[now].son[1 - (w ^ 1)]].cnt[j]) * (1 << j);
						else sum += 1ll * T[T[now].son[1 - (w ^ 1)]].cnt[j] * (1 << j);
					}
				}
				rnk -= rr;
				if(!((tag2 >> i) & 1)) sum += 1ll * rnk * (1 << i);
				
				now = T[now].son[w ^ 1];
			}
			if(!rnk) break;
		}
		return sum;
	}
}
namespace osum {
	vector <int> tmp;
	int tot = 0, cnt[N + 3][30 + 3];
	int tag = 0;
	void reset() {
		tag = 0, tot = 0;
		tmp.clear();
		for(int i = 1; i <= tot; i++)
			for(int j = 0; j <= 30; j++)
				cnt[i][j] = 0;
	}
	void ins(int x) {
		x ^= tag; ++tot; tmp.push_back(x);
		for(int i = 0; i <= 30; i++)
			cnt[tot][i] = (cnt[tot - 1][i] + ((x >> i) & 1));
	}
	ll qry(int x) {
		int w = x - pos;
		ll sum = 0;
		for(int j = 0; j <= 30; j++) {
			if((tag >> j) & 1)
				sum += 1ll * (w - cnt[w][j]) * (1 << j);
			else sum += 1ll * cnt[w][j] * (1 << j);
		}
		return sum;
	}
}
ll qry(int l, int r) {
	if(r <= pos) return trie::qry(r) - trie::qry(l - 1);
	else if(l > pos) return osum::qry(r) - osum::qry(l - 1);
	else return trie::qry(pos) - trie::qry(l - 1) + osum::qry(r);
}
void print() {
	for(int i = 1; i <= len; i++)
		cout << qry(i, i) << ' ';
	cout << endl;
}
vector <int> tmp;
int main() {
	// freopen("read.in", "r", stdin);
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	trie::org();
	cin >> n;
	
	for(int i = 1, x; i <= n; i++)
		cin >> x, len++, osum::ins(x);
	int q; cin >> q;
	while(q--) {
		int opt, x, l, r;
		cin >> opt;
		if(opt == 1) len++, cin >> x, osum::ins(x);
		else if(opt == 2) {
			cin >> l >> r;
			cout << qry(l, r) << '\n';
		}
		else if(opt == 3) {
			cin >> x;
			if(x == 6) qwq = 1;
			trie::tag2 ^= x;
			osum::tag ^= x;
		}
		else {
			trie::tag ^= trie::tag2, trie::tag2 = 0;
			for(int i = 0; i < osum::tmp.size(); i++)
				trie::ins(osum::tmp[i] ^ osum::tag);
			osum::reset();
			pos = len;
		}
	}
}
```
