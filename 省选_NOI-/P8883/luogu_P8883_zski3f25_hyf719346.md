## 题目大意：
[传送门](https://www.luogu.com.cn/problem/P8883)

给出 $n$ 个正整数 $x_i$，求出 $1$ ~ $x_i$ 的大于 $1$ 的完全平方数的个数。  

## 思路展开
首先，看到这道题允许有误差，我们很容易想到这道题用概率去解决。即 $x_i$ 乘上一个非精确的数。

其次，令正整数 $p>1$，每 $p^2$ 个连续的正整数，必有 $1$ 个数为 $p^2$ 的倍数。所以一个数为 $p^2$ 的倍数概率为 $\frac{1}{p^2}$，不为 $p^2$ 的倍数概率为 $1-\frac{1}{p^2}$。

接着，答案就是 
$$\prod_{p}^{}1-\frac{1}{p^2}$$  

根据欧拉乘积式，

$$\sum_{n} n^{-s}=\prod_{p}\left(1-p^{-s}\right)^{-1}$$

当 $s=2$，有

$$\sum_{n} n^{-2}=\prod_{p}\left(1-p^{-2}\right)^{-1}$$

$$\frac{1}{\sum_{n} n^{-2}}=\prod_{p}\left(1-p^{-2}\right)$$

而自然数的平方倒数和为 $\frac{\pi^2}{6}$，

$$\prod_{p}^{}1-\frac{1}{p^2}=\frac{6}{\pi^2}$$

这是不为 $p^2$ 的倍数概率，为 $p^2$ 的倍数概率即为 $1-\frac{6}{\pi^2}$。

这里给出两个欧拉公式证明链接。

[欧拉乘积式](https://blog.csdn.net/fztsilly/article/details/106525876)

[自然数倒数求和](https://www.bilibili.com/video/BV1n14y1r77N/?spm_id_from=333.788.recommend_more_video.-1&vd_source=67d146d2b8f5294cc19fd0d542539ad7)

## CODE 
代码十分简短
```cpp
#include <iostream>
#include <cmath>
using namespace std;
int main() {
	int n; cin >> n;
	while(n --) {
		long long x; cin >> x;
		cout << (long long)(x * ( 1 - 6 / acos(-1) / acos(-1))) << "\n";
      //acos(-1)可以计算π的值
	}
    return 0;
} 
```
