我们发现答案即为某种混合进制下表示的 $A,B,C$ 各位之和。

考虑我们已经设计了 $i$ 张纸币，此时我们已经可以确定了 $X_1 \cdots X_{ i - 1 }$ 所使用的张数，我们不妨令 $A \leftarrow \lfloor \frac { A } { X_i }\rfloor$（$B,C$ 同理），相当于将 $X_i$ 的位权**缩放**为 $1$。

令 $f (A', B', C')$ 表示**缩放后**需要考虑的三个价格为 $A', B', C'$，其不便度的最小值，这时候我们有两种选择：

1. 不继续设计纸币，直接用当前位权表示，代价为 $A' + B' + C'$。

2. 设计一种新的纸币 $X_{ i + 1 }$，**相对当前位权**面值为 $k$（即，$k \times X_i$），此时能够确定 $X_i$ 所需要的张数：$A' \bmod k + B' \bmod k + C' \bmod k$，递归处理后面的代价：$f (\lfloor \frac {A'} {k} \rfloor, \lfloor \frac {B'} {k} \rfloor, \lfloor \frac {C'} {k} \rfloor)$。

只需要求 $f (A, B, C)$。我们发现会用到的状态一定是某个 $f (\lfloor \frac {A} {k} \rfloor, \lfloor \frac {B} {k} \rfloor, \lfloor \frac {C} {k} \rfloor)$ 的形式，整除分块可知这样不同的三元组个数为 $\mathcal {O} (\sqrt A)$ 个（这里认为 $A, B, C$ 同阶），记忆化搜索即可。

```cpp
%:include <bits/stdc++.h>
using namespace std;

using I = tuple <int, int, int>;
constexpr int D = 6e4 + 5;
constexpr int V = 1e8 + 5;
constexpr int Inf = 1e9;
int a, b, c; map <I, int> mp;

int solve (int a, int b, int c) {
	auto p = I { a, b, c };
	if (mp [p]) return mp [p];
	int res = a + b + c, lim = max ({ a, b, c });
	for (int i = 2, j; i <= lim; i = j + 1) {
		j = Inf;
		if (int tmp = a / i) j = min (j, a / tmp);
		if (int tmp = b / i) j = min (j, b / tmp);
		if (int tmp = c / i) j = min (j, c / tmp);
		int tmp = a % j + b % j + c % j;
		if (tmp < res) res = min (res, tmp + solve (a / i, b / i, c / i));
	}
	return mp [p] = res;
}

int main ( /* QAQ */ ) {
	cin >> a >> b >> c;
	cout << solve (a, b, c) << '\n';
	return 0;
}
```
