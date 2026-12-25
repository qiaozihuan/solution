先考虑没有 `?`，那么 $s$ 就固定了（$a$ 的第一列）。考虑点 $i$ 的出边。任取一个 $j$ 满足 $a_i[2\dots n+1] = a_j[1\dots n]$ 即可。用 map 存储字符哈希值即可。由于题目保证有解所以这样的 $j$ 一定能找到。

考虑有 `?`。此时可能找不到满足条件的 $j$，所以我们要取一个 `?` 人为构造出来。具体的，找任意一个 `?`，设它在第 $j$ 行，我们直接令 $a_j$ 为将 $a_i$ 去掉开头后的状态。这里其实不需要再在 $a_j$ 最后添加一个字符，因为我们只用到了 $[1,n+1]$ 的值，而原串长度为 $3n$，肯定是够用的。然后继续更新 $j$ 的出边，用一个队列维护即可。最后如果还有 `?` 就连自环。

代码也是非常好写。

:::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef unsigned long long ull;
const int N = 2e3 + 10;
const ull c = 13331;

int n;
string s[N];
map<ull, int> mp;
char ans[N];
int res[N];

signed main() {
	cin >> n;
	for (int i = 1; i <= n; ++ i ) {
		cin >> s[i];
		if (s[i][0] != '?') {
			ans[i] = s[i][0];
			ull hs = 0;
			for (int j = 0; j < n; ++ j ) hs = hs * c + s[i][j];
			mp[hs] = i;
		}
	}
	
	queue<int> q;
	for (int i = 1; i <= n; ++ i )
		if (s[i][0] != '?') q.push(i);
	while (q.size()) {
		int i = q.front();
		q.pop();
		ull hs = 0;
		for (int j = 1; j <= n; ++ j ) hs = hs * c + s[i][j];
		if (mp.count(hs)) res[i] = mp[hs];
		else {
			int j = -1;
			for (j = 1; j <= n; ++ j ) if (s[j][0] == '?') break;
			mp[hs] = j, res[i] = j;
			s[j].clear();
			for (int k = 1; k < s[i].size(); ++ k ) s[j] += s[i][k];
			ans[j] = s[j][0];
			q.push(j);
		}
	}
	
	for (int i = 1; i <= n; ++ i )
		if (s[i][0] == '?') ans[i] = 'a', res[i] = i;
	
	for (int i = 1; i <= n; ++ i ) cout << ans[i];
	cout << '\n';
	for (int i = 1; i <= n; ++ i ) cout << res[i] << ' ';
	
	return 0;
}
```
