我们注意到需要区间翻转，那大概率只能使用平衡树树了，这里我使用无旋 Treap。

这道题有一个棘手操作是查询区间出现的字母种类数，考虑到最多只有 $26$ 种字母，我们可以把出现过的字母状压到一起。

还有一个小问题就是如何求得原字母现在的排名。注意到，可以用平衡树的初始节点 $i\in[1,n]$ 来代表原字符串 $S$ 的 $S_i$。这样我们只需要求节点 $i$ 的排名即可；若节点 $i$ 被删除，则打个标记即可。

求排名时只需要从节点 $i$ 往上跳，如果是右儿子就把根和左子树一贡献。注意到，由于需要下传翻转区间的标记，所以在求排名时需要先跑到根节点下传一下标记。

那么，接下来，至于要按排名分类和正常合并即可。其它添加删除都是平衡树的常规操作。

具体细节见代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2e5+10; // 空间是 2e5
int siz[N], rnd[N];
int ls[N], rs[N], fa[N];
int tag[N], val[N], u[N];
int n, m;
int tot, root;

int newnode(int v) {
	++tot;
	siz[tot]=1; rnd[tot]=rand(); 
	val[tot]=(1<<v); u[tot]=(1<<v);
	return tot;
}

void dosth(int p, int z) { // 翻转 
	tag[p] ^= z; 
	if (z) swap(ls[p], rs[p]);
}

void down(int p) {
	if (tag[p]) {
		if (ls[p]) dosth(ls[p], tag[p]);
		if (rs[p]) dosth(rs[p], tag[p]);
		tag[p] = 0; 
	}
}

int push(int p) {
	fa[ls[p]] = p; fa[rs[p]] = p;
	siz[p] = siz[ls[p]]+siz[rs[p]]+1;
	val[p] = u[p]|val[ls[p]]|val[rs[p]];
	return p;
}

void spsiz(int p, int s, int &L, int &R) {
	if (!p) return L=R=0, void();
	down(p);
	if (siz[ls[p]] >= s) R=p, spsiz(ls[p], s, L, ls[p]); 
	else L=p, spsiz(rs[p], s-siz[ls[p]]-1, rs[p], R);
	push(p);
}

int merge(int L, int R) {
	if (!L||!R) return L|R;
	down(L); down(R);
	if (rnd[L]>rnd[R]) return rs[L]=merge(rs[L], R), push(L);
	else return ls[R]=merge(L, ls[R]), push(R);
}

void clear(int p) {
	if (p != root) clear(fa[p]);
	down(p); 
}

int ask(int p) {
	clear(p);
	int ret = siz[p]-siz[rs[p]];
	while (p != root) {
		if (rs[fa[p]] == p)
			ret += siz[fa[p]]-siz[p];
		p = fa[p]; 
	}
	return ret;
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	srand(time(0));
	string s; cin >> n >> m >> s;
	s = " " + s;
	for (int i=1; i<=n; ++i) {
		int x = newnode(s[i]-'a');
		root = merge(root, x);
	} 
	while (m--) {
		string op, ch; int x, y, a, b, c; 
		cin >> op >> x;
		switch (op[0]) {
		case 'I': 
			cin >> ch; 
			spsiz(root, x, a, b);
			root = merge(merge(a, newnode(ch[0]-'a')), b);
			break;
		case 'D':
			spsiz(root, x-1, a, b); 
			spsiz(b, 1, b, c);
			u[b] = 0;
			root = merge(a, c);
			break;
		case 'R':
			cin >> y;
			spsiz(root, y, b, c);
			spsiz(b, x-1, a, b);
			dosth(b, 1);
			root = merge(merge(a, b), c);
			break;
		case 'P':
			if (u[x] == 0) cout << "0\n";
			else cout << ask(x) << '\n';
			break;
		case 'T':
			spsiz(root, x-1, a, b);
			spsiz(b, 1, b, c);
			for (int i=0; i<26; ++i) {
				if ((val[b]>>i)&1) {
					cout << char('a'+i) << '\n';
					break;
				}
			}
			root = merge(merge(a, b), c);
			break;
		case 'Q':
			cin >> y;
			int cnt = 0;
			spsiz(root, y, b, c);
			spsiz(b, x-1, a, b);
			for (int i=0; i<26; ++i) {
				if ((val[b]>>i)&1) {
					++cnt;
				}
			}
			cout << cnt << '\n';
			root = merge(merge(a, b), c);
		}
	}
	return 0;
}
```
