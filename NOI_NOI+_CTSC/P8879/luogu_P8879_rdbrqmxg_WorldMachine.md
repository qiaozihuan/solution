豹须回归！

由于 $b_i(b_i-a_i)=\left(b_i-\dfrac{a_i}2\right)^2-\dfrac{a_i^2}4$，要最小化的就是 $\displaystyle\sum_{i=1}^n\left(b_i-\dfrac{a_i}2\right)^2$，这是经典的 1D $L_2$ 保序回归问题，可以用 PAVA（Pool Adjacent Violators Algorithm）做到 $\mathcal O(n)$。

下面把 $a_i$ 都除以 $2$。如果 $a$ 本身都是不降的，取 $b_i=a_i$ 肯定最优；否则考虑 $a_i>a_{i+1}$，不考虑 $<i$ 的限制的话，一定是 $b_i=b_{i+1}=\dfrac{a_i+a_{i+1}}2$ 时最优。类似地，对于一整段连续的冲突区间 $[l,r]$，取算术平均数 $b_l=\cdots=b_r=\dfrac{\sum_{i=l}^ra_i}{r-l+1}$ 最优。

容易使用单调栈维护每个块合并的过程，记录当前每个块的长度和总和，判断当前栈顶的平均数是否比上一个的小，如果是就合并之，并继续判断下一个。

不难推出一个块的贡献就是 $-\dfrac{\operatorname{sum}^2}{4\operatorname{len}}$。代码灰常好写。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
int n; vector<pair<int, int> > v;
int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n, v.reserve(n);
	for (int i = 1; i <= n; i++) {
		int a; cin >> a; pair<int, int> p = {a, 1};
		while (v.size() && (ll)v.back().first * p.second > (ll)p.first * v.back().second)
			p.first += v.back().first, p.second += v.back().second, v.pop_back();
		v.push_back(p);
	}
	double ans = 0;
	for (auto [s, c] : v) ans -= (ll)s * s / (4.0 * c);
	cout << fixed << setprecision(7) << ans;
}
```
