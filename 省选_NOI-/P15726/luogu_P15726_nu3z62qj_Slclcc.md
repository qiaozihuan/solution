## Solution

### 普通贪心
用堆存左括号，遇到右括号若配对后 $c_i$ 的和为正就配对。

#### 反例：
当括号序列为 `( ) )`，$c$ 数组 为 `-10,50,100` 时，会直接配对前面两个，答案为 $40$，但最优的显然是头和尾配对，答案应为 $90$，发现缺陷即是会提前匹配非最优的情况且无法反悔，于是考虑反悔贪心。

***

### 反悔贪心
配对一组括号后，就往堆存入 $-c_i$。

#### 原理
设左括号的 $c_i$ 为 $L$，旧的右括号为 $R_1$，新的更优的右括号为 $R_2$。

则总收益为 $L + R_1 -R_1+R_2 = (L + R_1) + (- R_1 + R_2) = L+R_2$。

等效于撤销旧的配对，可以让左括号匹配更优的右括号。

#### 配对条件
$cur + c_i > 0 \iff cur > -c_i$。

（$cur$ 表示堆顶的 $c$ 值，$c_i$ 表示当前右括号的 $c$ 值。

***

## Code
```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 3e5 + 5;

int n, c[N];
char s[N];

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++)
		cin >> s[i];
	for (int i = 1; i <= n; i++)
		cin >> c[i];
	int sum = 0;
	priority_queue<int> q;
	for (int i = 1; i <= n; i++) {
		if (s[i] == '(') {
			q.push(c[i]);
		} else if (!q.empty() && q.top() > -c[i]) {
			sum += q.top() + c[i];
			q.pop();
			q.push(-c[i]);
		}
	}
	cout << sum;
	return 0;
}
```
