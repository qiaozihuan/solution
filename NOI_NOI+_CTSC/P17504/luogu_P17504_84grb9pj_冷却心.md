题意为给定若干长度不降的字符串，求出任意前后两个串拼接起来的 border 个数之和，拼接保证两个串编号小的拼在前面，即长串在后。

分讨 border 长度。记两个串分别为 $s_1,s_2$，有 $|s_1|\ge |s_2|$，拼接得 $t=s_1+s_2$，当前的 border 为 $b$。

若 $|b|\le |s_1|$，此 border 在串 $t$ 中作为前缀被 $s_1$ 包含，作为后缀被 $s_2$ 包含，所以直接对 $s_1$ 的所有前缀哈希，开个哈希表对 $s_2$ 的所有后缀查询即可。

若 $|s_1|< |b|\le |s_2| $，此 border 一定是一个 $s_1$ 拼上一个 $s_2$ 的前缀 $p$，然而他又是 $s_2$ 的后缀，所以 $p$ 也是 $s_2$ 的后缀，即 $p$ 是 $s_2$ 的 border。求出 $s_2$ 的所有 border 之后枚举 $p$，问题变成求出 $p$ 往前的前缀能匹配上多少个 $s_1$，直接 AC 自动机跑一下即可。这里看上去需要动态维护，因为需要保证两个串的编号前一个串更小，但是因为长度是不降的，所以一个串的子串一定不会统计到比他编号大的串，可以直接预处理。

若 $|s_2|<|b|\le |s_1|+|s_2|$，此时这个 border 是 $s_1$ 拼上 $s_2$ 的一个前缀 $p_2$，也是 $s_2$ 前面拼上 $s_1$ 的一个后缀 $p_1$，类似前一种情况，能发现 $p_1,p_2$ 分别都是 $s_1,s_2$ 的 border，并且把这个 border 去掉的部分一模一样，所以我们对 $s_1$ 枚举 border，剩下的部分求哈希值丢到哈希表里面，对 $s_2$ 再枚举 border 计算剩下部分的哈希值然后查询。

复杂度 $O(n\Sigma)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 1e6 + 10;
const ull P1 = 1e9 + 9;
const ull P2 = 1e9 + 7;
ull BASE, pw1[N], pw2[N]; int lim = 1e6;
int n; string S[N]; int pos[N];

// ACAM
int ptot, nxt[N][26], fail[N], cnt[N], depth[N], fa[N]; vector<int> tr[N];
int insert(string str) {
	int p = 0;
	for (char ch : str) {
		int u = ch - 'a';
		if (!nxt[p][u]) 
			depth[nxt[p][u] = ++ ptot] = depth[p] + 1, fa[ptot] = p; 
		p = nxt[p][u];
	}
	++ cnt[p]; return p;
}
void build() {
	queue<int> q;
	for (int i = 0; i < 26; i ++) if (nxt[0][i])
		q.push(nxt[0][i]);
	while (!q.empty()) {
		int u = q.front(); q.pop(); tr[fail[u]].push_back(u);
		for (int i = 0; i < 26; i ++) {
			if (!nxt[u][i]) nxt[u][i] = nxt[fail[u]][i];
			else fail[nxt[u][i]] = nxt[fail[u]][i], q.push(nxt[u][i]);
		}
	}
	return ;
}
void DFS(int u) { for (int v : tr[u]) cnt[v] += cnt[u], DFS(v); }
unordered_map<ull, int> prehsh, sufhsh;

ull pre[N], suf[N];

int border[N]; bool valid[N];
void KMP(string str) {
	border[1] = 0; int len = str.size();
	for (int i = 2; i <= len; i ++) {
		int p = border[i - 1];
		while (p && str[p] != str[i - 1]) p = border[p];
		if (str[p] == str[i - 1]) border[i] = p + 1;
		else border[i] = 0;
	}
}
int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	mt19937 Rand(time(0)); BASE = (Rand() % 100) * 2 + 67;
	pw1[0] = pw2[0] = 1;
	for (int i = 1; i <= lim; i ++) 
		pw1[i] = pw1[i - 1] * BASE % P1, pw2[i] = pw2[i - 1] * BASE % P2;

	cin >> n;
	for (int i = 1; i <= n; i ++)
		cin >> S[i], pos[i] = insert(S[i]);
	build(); DFS(0); 
	
	LL Ans = 0;

	for (int i = 1; i <= n; i ++) {
		ull suf1 = 0, suf2 = 0; int len = S[i].size();
		for (int j = len - 1; j >= 0; j --) {
			suf1 = (suf1 + pw1[len - j - 1] * (S[i][j] - 'a' + 1)) % P1;
			suf2 = (suf2 + pw2[len - j - 1] * (S[i][j] - 'a' + 1)) % P2;
			ull hsh = (suf1 << 32) | suf2; Ans += prehsh[hsh];
		}
		ull pre1 = 0, pre2 = 0;
		for (char ch : S[i]) {
			pre1 = (pre1 * BASE + ch - 'a' + 1) % P1;
			pre2 = (pre2 * BASE + ch - 'a' + 1) % P2;
			ull hsh = (pre1 << 32) | pre2; prehsh[hsh] ++;
		}
	}

	for (int i = 1; i <= n; i ++) {
		KMP(S[i]); int len = S[i].size();
		for (int j = 0; j <= len; j ++) valid[j] = false;
		for (int p = border[len]; p; p = border[p]) valid[len - p] = true;
		for (int j = len, p = pos[i]; j >= 1; j --, p = fa[p])
			if (valid[j]) Ans += cnt[p];
	}

	for (int i = 1; i <= n; i ++) {
		int len = S[i].size();
		ull suf1 = 0, suf2 = 0; suf[len + 1] = 0;
		for (int j = len - 1; j >= 0; j --) {
			suf1 = (suf1 + pw1[len - j - 1] * (S[i][j] - 'a' + 1)) % P1;
			suf2 = (suf2 + pw2[len - j - 1] * (S[i][j] - 'a' + 1)) % P2;
			suf[j + 1] = (suf1 << 32) | suf2; 
		}
		ull pre1 = 0, pre2 = 0; pre[0] = 0;
		for (int j = 0; j < len; j ++) {
			pre1 = (pre1 * BASE + S[i][j] - 'a' + 1) % P1;
			pre2 = (pre2 * BASE + S[i][j] - 'a' + 1) % P2;
			pre[j + 1] = (pre1 << 32) | pre2;
		}
		KMP(S[i]); 
		for (int p = len; p; p = border[p])
			Ans += sufhsh[pre[len - p]];
		for (int p = len; p; p = border[p])
			sufhsh[suf[p + 1]] ++;
	}

	cout << Ans << "\n";
	return 0;
}
```
