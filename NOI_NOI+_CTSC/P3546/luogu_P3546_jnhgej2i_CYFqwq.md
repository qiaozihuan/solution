### 前言

如果你不会除了哈希以外的任何字符串算法，并且你还有一点数学功底，那这个做法就非常适合你！

### 题解

我们考虑如何实现一个哈希函数 $g$，满足 $g(s)=g(t)$ 当且仅当 $s$ 和 $t$ 循环相同。

> 当然，哈希算法是有一定概率产生错误结果的（也就是“当且仅当”不一定是成立的），不过概率很小，我们一般不管他（除非出题人丧心病狂卡哈希）。

考虑构造 $26$ 个数 $x_0,x_1,x_2,\cdots,x_{25}$，我们令 $s=s_1s_2\cdots s_n$，$f(s)=(x_{s_1}\cdot x_{s_2}\cdots x_{s_n})\mod (10^9+7)$，这里我们假设字符集是 $\{0,1,2,\cdots,25\}$。

这样一来有个缺点，那就是乘法是有交换律的，也就是说如果 $s$ 能重排成 $t$，$f(s)=f(t)$，这完全违背了我们的要求！

那有没有什么东西一般不满足交换律呢？那当然是矩阵！我们考虑随机的生成 $26$ 个矩阵 $m_0,m_1,m_2,\cdots,m_{25}$，然后让 $f(s)=m_{s_1}\cdot m_{s_2}\cdots m_{s_n}$（此处的矩阵乘法是在模 $10^9+7$ 意义下的），这样一来如果 $s$ 和 $t$ 只是单纯的满足 $s$ 能重排成 $t$，且 $s\not=t$，那 $f(s)$ 和 $f(t)$ 有极大概率是不相等的（概率是多少我也不会算 qwq）。

我们记 $g(s)$ 表示 $(\mathrm{tr}(f(s)),\mathrm{tr}(f(s)^2))$，也就是说 $g$ 返回的是一个二元组。其中 $\mathrm{tr}$ 表示一个矩阵的迹，也就是主对角线所有数的和。

那如何快速判断两个字符串 $s$ 和 $t$ 是循环相同的。若 $s,t$ 是循环相同的，令 $s=x+y,t=y+x$，则：

$$
g(s)=\left(\mathrm{tr}\left(f(x)f(y)\right),\mathrm{tr}\left((f(x)f(y))^2\right)\right)
\\
g(t)=\left(\mathrm{tr}\left(f(y)f(x)\right),\mathrm{tr}\left((f(y)f(x))^2\right)\right)
$$

我们知道迹有一个良好的性质，那就是 $\mathrm{tr}(ab)=\mathrm{tr}(ba)$，而且 $\mathrm{tr}\left((ab)^2\right)=\mathrm{tr}\left((ba)^2\right)$ 也就是说 $g(s)=g(t)$ 是 $s$ 和 $t$ 循环相同的一个必要不充分条件。然而在 $g(s)=g(t)$ 时 $s$ 和 $t$ 大概率是循环相同的，因此我们可以直接用这个条件判断。

因此，我们只需要维护前缀 $f$ 和后缀 $f$，然后用上面的方式判断一个前缀的 $g$ 和一个后缀的 $g$ 是否循环相同即可，复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef pair<int, int> pii;
mt19937 rnd(random_device{}());
const int N = 1e6 + 10;
const unsigned mod = 1e9 + 7;

struct mat {
	ll a[3][3];
	mat() { memset(a, 0, sizeof(a)); }
	mat operator * (const mat &x) const { // 矩阵乘法
		mat res;
		for (int i = 0; i < 3; i++) {
			for (int k = 0; k < 3; k++) {
				res.a[i][0] = (res.a[i][0]+a[i][k]*x.a[k][0]%mod) % mod;
				res.a[i][1] = (res.a[i][1]+a[i][k]*x.a[k][1]%mod) % mod;
				res.a[i][2] = (res.a[i][2]+a[i][k]*x.a[k][2]%mod) % mod;
			}
		}
		return res;
	} 
} m[30];

inline int R() {
	return rnd()%mod;
}

pii get(const mat &x) {
	return {(x.a[0][0]+x.a[1][1]+x.a[2][2])%mod, (x.a[0][0]*x.a[0][0]+x.a[1][1]*x.a[1][1]+x.a[2][2]*x.a[2][2]+2*(x.a[0][1]*x.a[1][0]+x.a[0][2]*x.a[2][0]+x.a[1][2]*x.a[2][1])%mod)%mod}; // 第一项是 tr(x)，第二项是 tr(x^2)
}

int main() {
	int n;
	string s;
	cin >> n >> s;
	s = " " + s;
	int ans = 0;
	for (int c = 0; c < 26; c++) for (int i = 0; i < 3; i++) for (int j = 0; j < 3; j++) m[c].a[i][j] = R(); // 随机生成矩阵
	mat s1, s2;
	s1.a[0][0] = s2.a[0][0] = s1.a[1][1] = s2.a[1][1] = s1.a[2][2] = s2.a[2][2] = 1;
	for (int i = 1; i*2 <= n; i++) {
		s1 = s1 * m[s[i]-'a'];
		s2 = m[s[n-i+1]-'a'] * s2; // 注意顺序
		if (get(s1) == get(s2)) {
			ans = i;
		}
	}
	cout << ans;
	return 0;
}
```

本文中有很多没有证明的定理（~~以及很多没有被计算的概率~~），如果读者感兴趣，可以尝试寻找证明或尝试自己证明。

---

看到这里，求求你点个赞吧！
