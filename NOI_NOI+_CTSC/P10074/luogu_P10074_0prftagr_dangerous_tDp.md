蒟蒻没 [\_\_xxy\_free\_ioi\_\_](https://www.luogu.com.cn/user/846041) 那么强，所以追随着巨佬来写题解了（实则对巨佬题解进行细节讲解）。。。

这个排列 $p$ 看起来很玄学的样子，而且求的还是最多攻击次数，所以我们直接把每次行动都放到最劣情况下即可（也就是每次都打到血最厚的怪身上）。

为了使总攻击次数尽量小，我们就要使得被打到却没死的怪尽可能地小（废话）。

所以先对 $a$ 数组排序，那么想要把怪 $i$ 打死最劣情况下就要打 $a_i \times (n - i + 1)$ 次，也即前面的 $n - i$ 只怪都打到血更厚的怪身上了。

于是我们定义一个很神的状态：令 $f_{i, j}$ 表示前 $i$ 只怪打死 $j$ 只在最劣情况下的最小攻击次数。

显然有

$$f_{i, j} = \min \limits _ {k = 1} ^ {i - 1} f_{k, j - 1} + (a_i - a_k) \times (n - i + 1)$$

也就是前面刚把第 $k$ 只怪打死了，所以第 $k$ 只到第 $n$ 只怪都掉了 $a_k$ 的血，所以 $a_i$ 要减掉，最终的答案就是 $\min \limits _ {i = m} ^ n f_{i, m}$。

有人说这个 $k$ 的范围太不精确了，$k < j - 1$ 怎么办？但是没关系呀，先前只要不拘小节地把 $f$ 数组初始化为极大值就行了呗。。。

不过这样做的时间复杂度 $O(n ^ 2 m)$，极大概率会睡着，所以考虑优化。

这题评紫的资本是啥？就是[斜优](https://www.luogu.com.cn/article/8v0t07uz)啊！那直接上嘛！

假设当前有 $k_1$ 和 $k_2$ 两个决策点（$1 \le k_1 < k_2 < i$）且 $k_1$ 更优，则有

$$f_{k_1, j - 1} + (a_i - a_{k_1}) \times (n - i + 1) < f_{k_2, j - 1} + (a_i - a_{k - 1}) \times (n - i + 1)$$

移项得

$$f_{k_1, j - 1} - f_{k_2, j - 1} < (a_{k_1} - a_{k_2}) \times (n - i + 1)$$

即

$$\frac{f_{k_1, j - 1} - f_{k_2, j - 1}}{a_{k_1} - a_{k_2}} < n - i + 1$$

那么，我们只需要把 $1$ 至 $i - 1$ 的 $i - 1$ 个点 $(a_i, f_{i, j - 1})$ 拍到坐标系上，单调栈维护一个上凸包然后用顶点转移即可做到 $O(n m)$。

so the code：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, m, a[2010], f[2010][2010], top, s[2010], ans = 0x3f3f3f3f3f;
double slope(int x, int y, int j){//斜率
	return (f[x][j] - f[y][j]) * 1.0 / (a[x] - a[y]);
}
signed main(){
	cin >> n >> m;
	for (int i = 1; i <= n; i ++)cin >> a[i];
	sort(a + 1, a + n + 1);
	memset(f, 0x3f3f3f3f, sizeof(f));
	f[0][0] = 0;
	for (int j = 1; j <= m; top = 0, j ++)
		for (int i = 1; i <= n; i ++){
			while (top > 1 && slope(s[top], s[top - 1], j - 1) >= slope(i - 1, s[top], j - 1))top --;//维护斜率递减
			s[++ top] = i - 1;
			while (top > 1 && slope(s[top], s[top - 1], j - 1) >= n - i + 1)top --;//丢掉不符合条件的
			f[i][j] = f[s[top]][j - 1] + (a[i] - a[s[top]]) * (n - i + 1);
		}
	for (int i = m; i <= n; i ++)ans = min(ans, f[i][m]);
	return cout << ans, 0;
}
```
