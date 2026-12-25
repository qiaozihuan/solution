给定 $A, B\le 10^{18}$，每次可以任意操作 `A += A` 或 `A += B` 或 `B += A` 或 `B += B`，将两个数变为相同，不能操作超过 $5\times 10^3$ 次。

想到如果 $\gcd(A, B) = g$，那么把 $A, B$ 看成 $\frac{A}{g}, \frac{B}{g}$ 一定等价，也就是我们可以不断除他们的 $\gcd$。

如果 $A < B$ 都为奇数，则 `B += A, A += A`，然后都可 $\div 2$，$B$ 会变为 $\frac{A + B}{2}$ 变小了而 $A$ 不变。

如果 $A < B$ 且 $A$ 为偶数，$B$ 为奇数，则 `B += B` 然后都可 $\div 2$，所以 $A$ 变小而 $B$ 不变。

如果 $A < B$ 且 $A$ 为奇数，$B$ 为偶数，则 `A += A` 然后都可 $\div 2$，所以 $B$ 变小而 $A$ 不变。

如果 $A < B$ 都为偶数，则啥都不用干都可 $\div 2$。

:::success[展示[代码](https://www.luogu.com.cn/record/311018528)]
```cpp
#include<bits/stdc++.h>
using namespace std;
int A, B, d;
int main() {
	cin >> A >> B, d = __gcd(A, B), A /= d, B /= d;
	while (A != B)
		if (!(A & 1) and !(B & 1)) A /= 2, B /= 2;
		else if (!(A & 1) and B & 1) cout << "B += B\n", A /= 2;
		else if (A & 1 and !(B & 1)) cout << "A += A\n", B /= 2;
		else if (A < B) cout << "B += A\n", cout << "A += A\n", B = (A + B) / 2;
		else cout << "A += B\n", cout << "B += B\n", A = (A + B) / 2; 
	return 0;
}
```

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int A, B, d;
vector<int> v;
#define pb push_back
string s[] = {"A+=A", "B+=B", "A+=B", "B+=A"};
signed main() {
	cin >> A >> B, d = __gcd(A, B), A /= d, B /= d;
	while (A != B)
		if (!(A & 1) and !(B & 1)) A /= 2, B /= 2;
		else if (!(A & 1) and B & 1) v.pb(1), A /= 2;
		else if (A & 1 and !(B & 1)) v.pb(0), B /= 2;
		else if (A < B) v.pb(3), v.pb(0), B = (A + B) / 2;
		else v.pb(2), v.pb(1), A = (A + B) / 2; 
    cout << v.size() << '\n';
    for (int i : v) cout << s[i] << '\n';
	return 0;
}
```
:::
