# P3599
### [题目传送门](https://www.luogu.com.cn/problem/solution/P3599)
## Subtask1
首先，当 $n$ 为不等于一的奇数时，第 $n$ 位的前缀和是 $(n+1)\times n \div 2$，一定为 $n$ 的倍数，是无法构造一组符合题意的答案的。这里需要特判一下。

其次，容易发现，当 $n$ 不放在第一位时，其前一位的答案等于这一位的答案，因此 $n$ 一定放在第一位。

对于其余数字，考虑构造一组前缀和为 $n,n-1,n-2...1$ 的解。具体实现见代码。
## Subtask2
先考虑非质数的情况。对于大于 $4$ 的所有合数，一定存在 $n$ 的一组因数 $a, b$，使得 $a \times b$ 等于 $n$，直接输出 $0$ 即可。对于 $1$ 与 $4$，构造一组特解就行。

对于质数，与任务一类似，$n$ 必须放在最后一位。并构造 $1\times \frac{1}{2}\times \frac{2}{3}...\times n$ 的一组解，模下的除法可通过递推逆元实现。
## AC CODE
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 10;
int x, t, n, inv[N];

bool check(int x) {     //质数判断
    for(int i = 2;i * i <= x;i++) {
        if(x % i == 0) return 0;
    }
    return 1;
}

signed main() {
	cin >> x >> t;
	inv[1] = 1;
	while(t--) {
		cin >> n;
		if(x == 1) {
			if(n != 1 and n % 2 == 1) {
				cout << 0 << '\n';      //特判
			} else {
				cout << 2 << ' ' << n << ' ';
                for(int i = n - 1;i >= 1;i--) {
                    if(i % 2) cout << i << ' ';
                    else cout << n - i << ' ';
                }
                cout << '\n';
			}
		} else {
            if(n == 1) {
                cout << "2 1\n";
            }
			if(check(n)) {
                cout << "2 1 ";
                for(int i = 2;i <= n;i++) inv[i] = (n - n / i) * inv[n % i] % n;//递推逆元
                for(int i = 2;i < n;i++) {
                	cout << i * inv[i - 1] % n << ' ';
				}
				cout << n << '\n';
            } else if(n > 4){
                cout << 0 << '\n';
            } else if(n == 4){
                cout << "2 1 3 2 4\n"; 
            } 
		}
	}
	return 0;
}
```
