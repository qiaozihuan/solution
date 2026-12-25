这道题直接做也行。

## 牛顿恒等式

首先假设有 $n$ 个数 $x_1,x_2\sim x_n$。

基本对称多项式，通常用 $e_k$ 表示：
*   $e_1 = x_1 + x_2 + \dots + x_n$
*   $e_2 = \sum_{1 \le i < j \le n} x_i x_j$
*   $e_3 = \sum_{1 \le i < j < k \le n} x_i x_j x_k$
*   以此类推，$e_n = x_1 x_2 \dots x_n$。

而这些数的 $m$ 次方和，通常用 $p_m$ 表示：
*   $p_m = x_1^m + x_2^m + \dots + x_n^m$

---

牛顿恒等式给出了 $e_k$ 和 $p_k$ 之间的递推关系。

对于所有的 $k \ge 1$：

1.  **当 $1 \le k \le n$ 时：**
    $$p_k = e_1 p_{k-1} - e_2 p_{k-2} + e_3 p_{k-3} - \dots + (-1)^{k-2} e_{k-1} p_1 + (-1)^{k-1} k e_k$$
    *注意：最后一项是 $k$ 乘以 $e_k$。*

2.  **当 $k > n$ 时：**
    $$p_k = e_1 p_{k-1} - e_2 p_{k-2} + e_3 p_{k-3} - \dots + (-1)^{n-1} e_n p_{k-n}$$
    *注意：此时项数固定为 $n$ 项，不再有 $k e_k$ 这一项。*

---

我们可以通过构造**特征多项式**来理解。

定义一个以 $x_1, \dots, x_n$ 为根的多项式 $f(x)$：
$$f(x) = (x - x_1)(x - x_2)\dots(x - x_n)$$

根据韦达定理，展开这个多项式：
$$f(x) = x^n - e_1 x^{n-1} + e_2 x^{n-2} - \dots + (-1)^n e_n$$

由于 $x_i$ 是 $f(x)$ 的根，所以对于每一个 $i$，都有：
$$x_i^n - e_1 x_i^{n-1} + e_2 x_i^{n-2} - \dots + (-1)^n e_n = 0$$

我们将这个等式乘以 $x_i^{k-n}$：
$$x_i^k - e_1 x_i^{k-1} + e_2 x_i^{k-2} - \dots + (-1)^n e_n x_i^{k-n} = 0$$

现在，对所有的 $i$（从 $1$ 到 $n$）求和：
$$\sum_{i=1}^n x_i^k - e_1 \sum_{i=1}^n x_i^{k-1} + e_2 \sum_{i=1}^n x_i^{k-2} - \dots = 0$$

代入 $p_k$ 的定义：
$$p_k - e_1 p_{k-1} + e_2 p_{k-2} - \dots + (-1)^n e_n p_{k-n} = 0$$

整理一下，就把 $p_k$ 移到了左边，其他的移到了右边。

这就是当 $k > n$ 时的递推式。对于 $k \le n$ 的情况，推导过程类似但涉及更复杂的导数关系，结论中会出现 $k e_k$。~~因为笔者不会~~这里按下不表。

## 题目
那么它跟这道题有啥关系吗？

题目给定了 $n$ 和 $e_1,e_2\sim e_n$，让你求 $p_m$。

一模一样呀！

代入 $k=m$ 即可。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define lowbit(x) ((x) & -(x))
#define PII pair < int , int >
#define x first
#define y second
using namespace std ; 
const int mod = 1e7 + 29 ; 
int n , m , e[5] , p[100005] ; 
signed main(){
//	freopen(".in" , "r" , stdin) ; 
//	freopen(".out" , "w" , stdout) ; 
	ios::sync_with_stdio(0) ; 
	cin.tie(0) ; cout.tie(0) ; 
	cin >> n >> m ; 
	for(int i = 1 ; i <= n ; i++) cin >> e[i] ; 
	p[0] = n ; 
	for(int k = 1 ; k <= m ; k++){
		int res = 0 ; 
		for(int i = 1 ; i <= min(k - 1 , n) ; i++){
			int sum = e[i] * p[k - i] % mod ; 
			if(i & 1) res = (res + sum) % mod ; 
			else res = (res - sum + mod) % mod ; 
		}
		if(k <= n){
			int sum = k * e[k] % mod ; 
			if(k & 1) res = (res + sum) % mod ; 
			else res = (res - sum + mod) % mod ; 
		}
		p[k] = res;
	}
	cout << p[m] ; 
	return 0 ; 
}
/*

*/
```

时间复杂度 $O(nm)$。
