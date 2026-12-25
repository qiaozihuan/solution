因为 $n$ 极小（$\le 20$），所以其实不需要 `EXCRT`。

假设当前圈内剩下 $m$ 人，本轮报数起始索引为 $x$（从 `0` 开始）。若报数到 $k$ 出圈，出圈人索引为 $y$，则：
$$(x + k - 1) \bmod m = y \implies k - 1 \equiv y - x \pmod m$$
由于每轮出圈后，下一轮起始位置 $x_{next}$ 恰好等于本轮出圈索引 $y$。我们可以通过模拟预处理出每一轮的出圈索引 $y_i$，从而得到方程组：
$$
\begin{cases}
k-1 \equiv y_1 - 0 \pmod n \\
k-1 \equiv y_2 - y_1 \pmod {n-1} \\
\vdots
\end{cases}
$$

由于 $n \le 20$，方程组解的最小正整数周期为 $L = \text{lcm}(1, 2, \dots, 20) \approx 2.32 \times 10^8$。如果在此范围内找不到 $k$，则输出 `NIE`。

根据第一个方程 $k-1 \equiv y_1 \pmod n$，得到 $k = n \cdot p + (y_1 + 1)$。

这意味着 $k$ 只能在 $\{y_1+1, \ y_1+1+n, \ y_1+1+2n, \dots \}$ 中产生。这样枚举次数直接除以了 $n$，跑得贼快，时间复杂度 $O(L)$。

代码：

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define lowbit(x) ((x) & -(x))
#define PII pair < int , int >
#define x first
#define y second
using namespace std ; 
const int N = 25 ; 
int n , a[N] , p[N] , t[N] ; 
signed main(){
//	freopen(".in" , "r" , stdin) ; 
//	freopen(".out" , "w" , stdout) ; 
	ios::sync_with_stdio(0) ; 
	cin.tie(0) ; cout.tie(0) ; 
	cin >> n ; 
	vector < int > v ; 
	for(int i = 1 ; i <= n ; i++) cin >> a[i] , p[a[i]] = i , v.push_back(i) ; 
	for(int i = 1 ; i <= n ; i++) for(int j = 0 ; j < v.size() ; j++) if(v[j] == p[i]){
		t[i - 1] = j , v.erase(v.begin() + j) ; 
		break ; 
	}
	int lim = 1 ; 
	for(int i = 2 ; i <= n ; i++) lim = (lim / gcd(lim , i)) * i ; 
	for(int k = t[0] + 1 ; k <= lim ; k += n){
		int flag = 1 , s = t[0] ; 
		for(int i = 1 ; i < n ; i++){
			int m = n - i , sum = (s + k - 1) % m ; 
			if(sum != t[i]){ flag = 0 ; break ; }
			s = sum ; 
		}
		if(flag) return cout << k , 0 ; 
	}
	cout << "NIE" ; 
	return 0 ; 
}
/*

*/
```
