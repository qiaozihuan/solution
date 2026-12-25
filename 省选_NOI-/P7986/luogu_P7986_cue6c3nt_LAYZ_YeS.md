# P7986题解

## 闲话
学校网好差，卡了半天才交上去。

## Solution

题解区有基于 DP 的 $ O(n^2) $ 做法，但是这个做法较为复杂 ~我太弱了看不懂~ ，实际上从拆贡献推式子的角度出发，做法不仅更简洁而且还可以优化到 $ O(n) $。

## Step1

我们分析操作序列的本质，可以观察到这种操作非常类似于二分，不难发现多次查询相当于把答案的范围确定在区间 $ [l, r] $。则一次查询可以被形式化的描述为：

设询问 $ p_i $ 前已经确定目标 $ x + 0.5 \in [l, r] $。

1. $ p_i \notin [l, r] $：这次操作无效。
2. 若 $ p_i \leq x $,则 $ l \gets p_i $（对应字符串 LO），否则 $ r \gets p_i $（对应字符串 HE）。

会出现字符串 HELO 当前仅当连续的两个有效询问第一次使得 $ [l, r] \gets [l, r_1] $，下一次操作使得 $ [l, r_1] \gets [l_1, r_1] $。

## Step2

分析完后，我们考虑拆贡献：计算有多少个排列中存在这样的一种 HELO 串满足 HE 对应的是 $ r $，且询问过后区间变为 $ [l, r] $，LO 对应的是 $ l_0 $。

这样的一个序列应该满足以下条件：

1. $ r $ 要在 $ l $ 之后出现。
2. 不应存在 $ x \in [l, r] $ 在 $ l, r, l_0 $ 之前出现。（解释：如果出现，它们会使的 $ l, r, l_0 $ 的查询无效。）
3. $ l \leq l_0 \leq x $ 。（有伏笔。）

有了以上条件我们就可以开始计数了，因为对 $ x \notin [l, r] $ 没有限制，所以我们先把它们抛到一边去，先对 $ [l, r] $ 里面的数排序，然后再拿组合数给他们插进去。

则 $ x \in [l, r] $ 的方案数为：$ (r - l + 1 - 3)! = (r - l - 2)! $。（解释：$ l, r, l_0 $ 的位置已经确定，其他数也一定在它们后面，所以唯一没有确定的就是其他数之间的顺序，这是没有限制的，用全排列公式就行了。）

再把剩下的数插入进去 $ \dbinom{r - l + 1}{n} (n - r + l - 1)! $。（解释：相当于先把 $ r - l + 1 $ 个在区间内的数先填入排列，剩下的没有限制的再用全排列公式定序。）

所以公式为：

$$
\dbinom{n}{r - l + 1} (r - l - 2)! (n - r + l - 1)!
$$ 

答案为：

$$
\sum_{l = 1}^{x}\sum_{r = x + 1}^n\sum_{l_0 = l + 1}^{x} \dbinom{n}{r - l + 1} (r - l - 2)! (n - r + l - 1)!
$$

这是 $ O(n^3) $ 的但是稍加观察就可以知道最后的那个求和符完全没有用处直接去掉得到：

$$
\sum_{l = 1}^{x}\sum_{r = x + 1}^n (x - l) \dbinom{n}{r - l + 1} (r - l - 2)! (n - r + l - 1)!
$$

到这里我们就已经实现了 $ O(n^2) $ 的做法了，足以通过本题。

唯一的细节就是算排列中第一个 HEOL 的贡献时，要分开处理，但这个是简单的，读者自证不难 ~我懒得写了~ 。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 5005;
const int Mod = 1000000007;

struct Int {
	int x;
	
	Int(int _x) : x(_x % Mod) {};
	Int() : x(0) {};
	
	Int operator+ (int t) { return Int(x + t); }
	Int operator- (int t) { return Int(x - t); }
	Int operator* (int t) { return Int(1ll * x * t % Mod); }
	
	Int operator+ (Int t) { return Int(x + t.x); }
	Int operator- (Int t) { return Int(x - t.x); }
	Int operator* (Int t) { return Int(1ll * x * t.x % Mod); }
	
	void operator= (int t) { x = t; }
	void operator+= (Int t) { x = (x + t.x) % Mod; }
};
Int FastPow(Int x, int b) {
	int res = 1;
	for (int t = x.x; b; b >>= 1, t = 1ll * t * t % Mod)
		if (b & 1) res = 1ll * res * t % Mod;
	return res;
}

int n, x;

Int frac[MAXN];
Int inv[MAXN];

void Init() {
	frac[0] = 1;
	for (int i = 1; i <= n; ++i) frac[i] = frac[i - 1] * i;
	inv[n] = FastPow(frac[n], Mod - 2);
	for (int i = n - 1; i >= 0; --i) inv[i] = inv[i + 1] * (i + 1);
}

Int C(int x, int y) { return frac[x] * inv[y] * inv[x - y]; }

int main() {
	cin >> n >> x;
	Init();
	
	Int ans = 0; //和上面的说法有一点区别，可以先看step3再来看代码。
	for (int len = 3; len <= n; ++len) {
		Int sum = 0;
		for (int l = 1; l < x; ++l) {
			if (l + len - 1 > n || l + len - 1 <= x) continue;
			sum += (x - l);
		}
		ans += frac[len - 3] * C(n, len) * frac[n - len] * sum;
	}
	
	for (int r = x + 1; r <= n; ++r) {
		ans += frac[r - 2] * C(n, r) * frac[n - r] * x;
	}
	
	cout << (ans.x + Mod) % Mod << endl;
}
```

### Step3

发现式子里 $ r - l + 1 $ 的出现频率特别高，不妨考虑枚举区间长度：

$$
  \sum_{len = 3}^{n} \dbinom{n}{len} (len - 3) !\sum_{l = \max(1, x - len + 1)}^{ \min(n - len + 1, x)} (x - l) 
$$

右边是一个可以 $ O(1) $ 算的东西然后我们就可以轻松做到 $ O(n) $。

~聪明的你，答应我，代码你可以自己实现，因为我没写。~

## 后记

### 小疑问

这个题的形式十分简洁，是否可以通过生成函数等工具做到 $ O( \log n ) $ 呢？

### 总结

笔者在做这个题的时候并没有一下想到这么简洁的式子，而是从复杂的 $ O(n^4) $ 一点点的通过组合意义优化而来（做出了 sale 的感觉）。非常惊喜的是自己的 $ O(n^2) $ 做法竟然比原先的 $ O(n^4) $ 更加简洁好写，也比题解区的 DP 做法更简单（出题人是被 DP 蒙蔽了双眼吗？）。这也是第一次写题解，庆幸自己的计数功底终于不为 $ 0 $ 了。
