紫在哪。

反悔贪心。

1. 注意到匹配时选择尽量大的左括号，使用大根堆存储左括号序列。

2. 每进入一个右括号，考虑与最大的左括号进行匹配。

但是并不一定每一次选择的右括号都是最优的，因此后面的右括号出现时有可能需要令其反悔。

3. 所以一个很巧妙的办法是，在每一次右括号配对后加入一个虚拟的左括号，其价值为负的这个右括号的值，那么后面的右括号需要反悔时，选择这个左括号相当于抵消了这个需要反悔的右括号。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e6 + 5;
int n, m, a[N], l[N], r[N];
bool flag[N];
string s;
// struct node {
// 	int first, second;
// 	bool operator < (const node A) const {
// 		return A.first > first;
// 	}	
// };
priority_queue<int> pq;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> s;
	s = " " + s;
	int ans = 0;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		if (s[i] == '(') {
			pq.push(a[i]);
		} else {
			if (!pq.empty()) {
				if (pq.top() + a[i] < 0) continue;
				ans += pq.top() + a[i];
				pq.pop();
				pq.push(-a[i]);
			}
		}
	}
	cout << ans << "\n";
	return 0;
}
```
