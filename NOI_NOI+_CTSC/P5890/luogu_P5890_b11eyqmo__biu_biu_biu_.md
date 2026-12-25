## 一、题意
> 给你 $n,k$，构造一个长度为 $n$ 的 $01$ 字符串使得本质不同的回文串个数恰好为 $k$ 个。

## 二、题解
### Subtask 1：我会暴力！
注意到 $n\le 15$，所以枚举所有长度为 $n$ 的 $01$ 字符串，然后判断回文串个数即可。时间复杂度 $O(2^nn^2)$。

### Subtask 2：我会输出！
由于 $n=k$，且题目求的是本质不同的回文串，考虑构造全一串。

### Subtask 3：我会发现！
我们仔细观察 Subtask 1 中所构造出来的串，发现有很多是以 $001011$ 开头的，我们来观察一下这个串的性质：发现 $001011$ 无限拼接时最多只有 $8$ 个本质不同的回文串！

所以对于 $n$ 远超 $k$ 的情况，我们可以通过构造 $001011$。

所以答案就很清晰了：通过在开头添加 $0$，然后就可以无线构造 $001011$ 了。

最终，是构造 $k-8$ 个 $0$，剩下的由 $001011$ 循环。

## 代码
:::info[点击展开代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
int main() {
	int t;
	cin >> t;
	while (t--) {
		int n, k;
		cin >> n >> k;
		if (n == k) {
			cout << "Yes\n";
			for(int i = 1; i <= n; i++) {
				cout << 0;
			}
			cout << '\n';
			continue ;
		}
		else if(n == 8 && k == 7){
			cout << "Yes\n00101100\n";
			continue ;
		}
		else if(k < 8) {
			cout << "No\n";
			continue ;
		}
		cout << "Yes\n";
		for(int i = 1; i <= k - 8; i++) {
			cout << 0;
		}
		for(int i = 0; i < n - k + 8; i++) {
			if(i % 6 <= 1 || i % 6 == 3) cout << "0";
			else cout << "1";
		}
		cout << '\n';
	}
}
```
:::
