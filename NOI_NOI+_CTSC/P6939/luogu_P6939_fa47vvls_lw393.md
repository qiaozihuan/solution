对于随机串出现某个匹配串的概率，我们思考在某一个位置出现的概率，明显地，它是 $3^{-l}$。

但是我们需要比较的事至少出现一次的概率，此时我们想到一题：[COCI 2016/2017 #7] KLAVIR，它求的是第一次出现目标串的期望长度。我们从这题中发现一个规律，它一定是 border 越长越好，所以我们按照所有的 border 降序得到 $s$ 个序列，然后将它按照字典序排序即可。

但是它的长度是有限制的，所以对于 $2l-l'>n$ 的 border 长度 $l'$，这个 border 串完全用不上，于是直接去掉这种 border 串即可。

对于本题的完整证明，让 GPT 大哥帮我找到了本结论的[证明](https://per.austrin.se/icpc/tarotshamproof.pdf)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

void solve(int n, int m) {
	vector<pair<vector<int>, int> > p(m);
	vector<string> s(m + 1);
	for(int _ = 1; _ <= m; _++) {
		cin >> s[_];
		int l = s[_].length(); s[_] = ' ' + s[_];
		vector<int> nxt(l + 1);
		for(int i = 2, j = 0; i <= l; i++) {
			while(j && s[_][j + 1] != s[_][i]) j = nxt[j];
			if(s[_][j + 1] == s[_][i]) j++; nxt[i] = j;
		}
		vector<int> pre;
		int now = l;
		while(now) { 
			if(2 * l - now <= n) pre.push_back(now); 
			now = nxt[now]; 
		}
		p[_ - 1] = {pre, _};
	}
	sort(p.begin(), p.end());
	for(auto [vec, id] : p)
		cout << s[id].substr(1) << '\n';
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen("rps.in", "r", stdin);
	//   freopen("rps.out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	int n, m;
	while(cin >> n >> m) {
		solve(n, m);
	}
	return 0;
}
```
