考虑一次询问怎么做。

这是一个经典问题，设 $f_i$ 表示 $1 - i$ 的本质不同子序列个数，我们有 $f_i = 2 \times f_{i - 1} - f_{lst_{a_i} - 1}$，其中 $lst_{a_i}$ 指 $a_i$ 上一次出现的位置。本题中 $lst_i = i - m$。

一次询问的话直接做即可。

发现 $f_i = 2 \times f_{i - 1} - f_{i - m - 1}$ 这式子并不好直接优化。

考虑组合意义，从 0 开始走，初始权值是 1，如果从 $i$ 走到 $i + 1$，那么权值翻倍，否则权值取负。发现最终权值只和中间取了多少次负有关，并不关心什么时候取负。所以枚举走了多少次 $i$ 到 $i + m + 1$ 这样的操作。

假设对某个 $m$，取了 $i$ 次负，对答案的贡献是 $(-1) ^ i \times 2 ^ {n - (m + 1) \times i} \times \binom {i + n - (m + 1) \times i}{i} $。

对于单个 $m$，复杂度是 $O(\frac {n}{m})$ 的，对所有的 $m$ 算出来就是 $O(n \ln n)$ 的。

代码删去了 modint。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
const int P = 1e9 + 7;
using Z = MInt<P>; 

Z fac[N], infac[N], pw[N];
void init(int n) {
	fac[0] = infac[0] = pw[0] = 1;
	for (int i = 1; i <= n; i ++) {
		fac[i] = fac[i - 1] * i;
		pw[i] = pw[i - 1] * 2;
	}
	infac[n] = (Z)1 / fac[n];
	for (int i = n - 1; i >= 1; i --) {
		infac[i] = infac[i + 1] * (i + 1);
	}
}

Z comb(int a, int b) {
	if (a < 0 || b < 0 || a < b) return 0;
	return fac[a] * infac[a - b] * infac[b];
} 

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);

    int n, q;
    cin >> n >> q;
    init(n + 1);
    vector<Z> ans(n + 1, 0);
    for (int m = 1; m <= n; m ++) {
    	Z sig = 1;
    	for (int i = 0; i <= n / (m + 1); i ++) {
    		ans[m] += sig * pw[n - (m + 1) * i] * comb(n - (m + 1) * i + i, i);
    		sig *= -1;
    	}
    } 
    while (q --) {
    	int m;
    	cin >> m;
    	cout << ans[m] << "\n";
    }

    return 0;
}
```
