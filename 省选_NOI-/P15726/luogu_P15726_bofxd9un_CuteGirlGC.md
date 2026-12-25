## Solution

首先，考虑从左往右枚举。

每次碰到左括号的时候就将其加入大根堆中。

碰到了右括号之后，假设这个右括号的价值为 $a$，如果大根堆的堆顶 $w$ 有 $w > -a$ 时，配对能够造成收益，此时配对，收益为 $a + w$。

但是我们可能会配错对，怎么办？

考虑反悔。每次反悔，可以从之前配对的括号中的左括号给自己配对（有牛啊啊啊啊啊啊啊）。

假设之前的收益为 $a+b$，其中 $a$ 为原先的左括号，$b$ 为原先的右括号，$c$ 为现在的右括号。那么当 $c > b$ 时可以返回，造成的新收益为 $c - b$。

我们发现，反悔的时候，可以把反悔的右括号看成一个价值为负的左括号。使用上面的例子，可以把反悔一个 $b$ 视作配对一个 $-b$，收益还是 $c - b$。

所以我们将配对或者反悔后的右括号的价值取负，然后当作左括号加入大根堆中，就可以把所有的反悔视作配对，代码更加简洁。

时间复杂度：$O(n\log_2 n)$。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;

const LL kMaxN = 1e6 + 5;

string s;
LL n, r, a[kMaxN];
priority_queue<LL> q;

int main() {
	cin.tie(0)->sync_with_stdio(0);
	cin >> n >> s, s = ' ' + s;
	for (LL i = 1; i <= n; i++) {
		cin >> a[i];
		if (s[i] == '(') {
			q.push(a[i]);
		} else {
            if (q.size() && q.top() > -a[i]) {
                r += a[i] + q.top();
                q.pop();
                q.push(-a[i]);
            }
		}
	}
	cout << r << '\n';
	return 0;
}
`
