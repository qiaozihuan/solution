困难 greedy /ll

------------

一个简单的想法是逐位确定，则我们每次 check 只需要前后各拿一个栈扫一遍，时间复杂度为 $O(|S|^2)$。

~~硬优化到 $O(|S| \log |S|)$ 是没问题的，但写起来会很抽象，然后我模拟赛时就寄飞了 /ll~~

判全局是否有解还是可以考虑拿一个栈来维护，具体地：

- 初始栈为空。
- 每扫到一个字符，若栈顶的字符与当前字符相同则消掉，否则将当前字符入栈。
- 若最终栈非空则无解。

接下来我们尝试构造一组字典序最小的解。

贪心地，想到我们期待让每个位置的匹配对象**尽量靠后**，这样就可以让每个右括号的位置尽量靠后。例如：

- 对 `AABBAA` 而言，`((()))` 优于 `()()()`。

由此，我们有了一个新的想法：

- 首先确定 $S_1$ 的最前匹配位置 $S_i$，要求 $[1, i]$ 合法。
- 由于 $[1, n]$ 合法，$[i + 1, n]$ 也一定合法。
- 此时 $[2, i - 1], [i + 1, n]$ 成为了两个新的子问题。

于是我们可以考虑分治，每次扫一遍当前区间求出最前面匹配位置，然后递归下去处理即可。

直接暴力的时间复杂度为 $O(|S|^2)$，考虑优化。

- **若求前缀的时间复杂度可以接受但求区间的时间复杂度寄飞了，可以尝试“差分”。**

注意到 $[l, r]$ 合法的充要条件为 $[1, l - 1]$ 的栈和 $[1, r]$ 的栈形态相同（即 $[l, r]$ 中产生的项刚好被消完了），于是我们对栈哈希即可。

map 套 vector 即可。时间复杂度为 $O(|S| \log |S|)$。

~~不要取种子为 $998244353$ 且取模数为 $10^9 + 7$，会被卡。~~

代码：
```cpp
#include <iostream>
#include <algorithm>
#include <map>
#include <vector>
#include <cstring>

using namespace std;

typedef long long ll;

const int seed = 19260817, mod = 1e9 + 7;
int top = 0;
int stk[100007];
ll val[100007], hash_val[100007];
char s[100007], ans[100007];
map<ll, vector<int> > mp;

void solve(int l, int r){
	if (l > r) return;
	int mid;
	ll cur = (hash_val[l - 1] * seed % mod + s[l]) % mod;
	ans[l] = '(';
	mid = *(--upper_bound(mp[cur].begin(), mp[cur].end(), r));
	ans[mid] = ')';
	solve(l + 1, mid - 1);
	solve(mid + 1, r);
}

int main(){
	int n;
	cin >> &s[1];
	n = strlen(&s[1]);
	for (int i = 1; i <= n; i++){
		if (top > 0 && s[i] == s[stk[top]]){
			top--;
		} else {
			top++;
			stk[top] = i;
			val[top] = (val[top - 1] * seed % mod + s[i]) % mod;
		}
		hash_val[i] = val[top];
	}
	if (top != 0){
		cout << -1;
		return 0;
	}
	for (int i = 1; i <= n; i++){
		mp[(hash_val[i] * seed % mod + s[i]) % mod].push_back(i);
	}
	solve(1, n);
	cout << &ans[1];
	return 0;
}
```
