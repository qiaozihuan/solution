## solution

脑电波神题。

注意到 $A$ 和 $B$ 很大，直接模拟可能超过 `long long` 的存储范围，因为 $A$ 和 $B$ 等比缩小一样可以做，所以考虑尝试将其变小。

然后就是一些脑电波做法了，因为等比缩小答案不变的性质 `A += A ` 转化为 `B /= 2`，`B += B` 转化为 `A /= 2`，`A += B` 和 `B += A` 不做转化。

每次循环，先将 $A$ 和 $B$ 通过自增转化为减半，直至其中有奇数无法减半，用类似启发式合并的 trick 将小的加入大的中。

分析一下复杂度，一个数自己减半的次数是 $\log V$ 的，而启发式合并把小的加入大的中，小的这个数最多会被减半 $\log V$ 次，粗略计算总次数约为 $\log^2V=3600$ 次，取决于取整的操作可能会有小范围内的浮动，但是能过。

## code

```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
using namespace std;
const int maxn = 5005;
int A, B, op[maxn], tot;
string s[5] = {"", "B+=B\n", "A+=A\n", "A+=B\n", "B+=A\n"};
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> A >> B;
	while (A != B) {
		while (!(A & 1)) A >>= 1, op[++tot] = 1;
		while (!(B & 1)) B >>= 1, op[++tot] = 2;
		if (A > B) A += B, op[++tot] = 3;
		else if (A < B) B += A, op[++tot] = 4;
	}
	cout << tot << '\n'; 
	for (int i = 1; i <= tot; i++) cout << s[op[i]];
	return 0;
}
```
