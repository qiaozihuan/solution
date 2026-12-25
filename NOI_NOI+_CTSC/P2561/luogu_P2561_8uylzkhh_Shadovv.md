这题吧，基本上就是个裸的 Polya 定理，直接把置换群构造出来就好了。

首先一个恒等置换，再加上旋转的两种（$120^\circ$ 和 $240^\circ$，一次旋转除了中心可能有一个中心点不动，剩下的点都是三个一组循环的。），翻转的话就把前面的情况复制一遍再翻转就好了，总共就有 $6$ 种，所以 $|G| = 6$。

（我刚开始一直在想先翻转后旋转和先旋转后翻转不应该是不同的吗，为什么可以直接把翻转放到后面来算。还纠结了半天，事实证明不如自己拿个纸板子转两下就知道了😂，先翻后转和先转后翻没啥区别。）

接下来是 $c(g)$ 的问题，令 $sum = \dfrac{n(n + 1)}{2}$，那么恒等置换显然有 $sum$ 个循环置换。

旋转的情况的话因为是三个一组的，并且可能有一个中心点不动会提供一个大小为 $1$ 的循环置换，所以这时 $c(g) = \left\lceil\dfrac{sum}{3}\right\rceil$。

翻转（加上翻转后旋转的）本质上是将其按照三条对称轴进行翻转，每一行的元素两两一组翻转，注意每隔一行就会有一个中心点不会翻转，此时 $c(g) = \dfrac{sum - \left\lceil\dfrac{n}{2}\right\rceil}{2} + \left\lceil\dfrac{n}{2}\right\rceil$。

代入一下 Polya 定理公式：

$$
|X / G| = \dfrac{1}{|G|}\sum\limits_{g \in G}|
B|^{c(g)}
$$

答案即为：

$$
\dfrac{2^{sum} + 2 \times 2^{\left\lceil\frac{sum}{3}\right\rceil} + 3 \times 2^{\frac{sum - \left\lceil\frac{n}{2}\right\rceil}{2} + \left\lceil\frac{n}{2}\right\rceil}}{6}
$$

最后再高精度计算一下就好啦。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int n, sum;
struct meow {
	basic_string<int> s;
	meow(int x = 0): s({x}) {
		while(s.back() > 9) s.push_back(s.back() / 10), *(----s.end()) %= 10;
	}
	void operator += (const meow& x) {
		auto it = x.s.begin();
		int r = 0;
		for(auto& i : s) {
			i += r;
			if(it != x.s.end()) i += *(it++);
			r = i / 10;
			i %= 10;
		}
		while(r || it != x.s.end()) {
			s.push_back(r);
			if(it != x.s.end()) s.back() += *(it++);
			r = s.back() / 10;
			s.back() %= 10;
		}
	}
	void operator *= (const int& x) {
		int r = 0;
		for(auto& i : s) {
			i = i * x + r;
			r = i / 10;
			i %= 10;
		}
		while(r) s.push_back(r % 10), r /= 10;
	}
	void operator /= (const int& x) {
		reverse(s.begin(), s.end());
		int r = 0;
		for(auto& i : s) {
			i += r * 10;
			r = i % x;
			i /= x;
		}
		reverse(s.begin(), s.end());
		while(!s.back()) s.pop_back();
	}
	friend ostream& operator << (ostream& out, const meow& x) {
		for(auto it = x.s.rbegin(); it != x.s.rend(); ++it) out << *it;
		return out;
	}
} a, ans;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	sum = n * (n + 1) / 2;
	a = 1;
	for(int i = 1; i <= sum; ++i) a *= 2;
	ans += a;
	a = 1;
	for(int i = 1; i <= (sum + 2) / 3; ++i) a *= 2;
	a *= 2;
	ans += a;
	a = 1;
	for(int i = 1; i <= (sum - (n + 1) / 2) / 2 + (n + 1) / 2; ++i) a *= 2;
	a *= 3;
	ans += a;
	ans /= 6;
	cout << ans;
	return 0;
}
```
