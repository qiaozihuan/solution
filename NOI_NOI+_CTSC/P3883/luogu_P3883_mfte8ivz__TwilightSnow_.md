AC 自动机板子，~~可是我还是调了好久~~。

前置芝士：AC 自动机及其时间优化。

没学的可以先做 P5357。

看到题目，想到是多模式串匹配问题，我们把每一个定式的操作全部加起来，当做一整个模式串，再把整个棋局的操作加起来，当做文本串，由于每次操作开头都是大写字符，所以不可能出现匹配一半操作的情况，所以可以直接进行匹配，最后判断每一种定式是否出现过即可。

对于时间优化，我们可以建立一个失配树，每一个失配指针 $fail_i$ 指向 $i$，对于每一个节点 $u$，它出现的次数 $cnt_u$ 就是它的字树出现的次数之和。

但是，这样子直接用 vector 真的建出一个树是会 MLE 的（不知道用链式前向星可不可以，理论上应该是可行的），所以我们考虑记录出 BFS 遍历的顺序，这样就可以倒着更新 $cnt$ 数组了（因为更新的顺序是从后往前，所以每次用 $cnt_i$ 更新 $cnt_{fail_i}$ 时 $cnt_i$ 一定时更新完的）。

还有就是一定不要 `#define int long long`（不然空间会炸飞）。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
const int N = 8e5 + 2;
struct ACAM {
	const string key = "KQBNRPxabcdefgh12345678";
	int ch[N][24], fail[N], cnt[N], idx;
	vector<int> ed, ord;
	vector<string> name;
	int turn(char c) { return key.find(c); }
	void ins(string _name, string s) {
		int p = 0;
		for (int c : s) c = turn(c), p = ch[p][c] ? ch[p][c] : (ch[p][c] = ++idx);
		ed.push_back(p), name.push_back(_name);
	}
	void build() {
		queue<int> q;
		rep(i, 0, 23) if (ch[0][i]) q.push(ch[0][i]);
		while (q.size()) {
			int u = q.front(); q.pop();
			ord.push_back(u);
			rep(i, 0, 23)
				if (ch[u][i]) fail[ch[u][i]] = ch[fail[u]][i], q.push(ch[u][i]);
				else ch[u][i] = ch[fail[u]][i];
		}
	}
	void qry(string s) {
		int p = 0;
		for (char c : s) cnt[p = ch[p][turn(c)]]++;
		reverse(begin(ord), end(ord));
		for (int x : ord) cnt[fail[x]] += cnt[x];
		rep(i, 0, (int)ed.size() - 1) if (cnt[ed[i]]) cout << name[i] << '\n';
	}
} AC;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int n, m; cin >> n >> m; string s, t = "", str;
	rep(i, 1, n) {
		int k; cin >> k, getline(cin, str), getline(cin, str);
		while (k-- && cin >> s) t += s;
		AC.ins(str, t), t = "";
	}
	rep(i, 1, m) cin >> s, t += s;
	return AC.build(), AC.qry(t), 0;
}
```
:::

~~第一次遇到这么水的紫啊！~~
