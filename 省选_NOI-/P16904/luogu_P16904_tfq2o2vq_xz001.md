考虑如果 Alice 选择了一个位置修改，那么 Bob 就应该在其对面的相应位置修改，否则 Alice 可以通过修改对面的相应位置来做到这一对的大小自己决定，这对于 Bob 来说肯定不优，所以问题就变成了每一对的答案之和。

考虑计算其中一对列，我们假设 Alice 取左边的一列，考虑 Bob 怎么取。

假如左边一列修改好了，那么对于这一对列答案就是 $\sum_{i=1}^n|a_{i,j}-a_{i,m-j+1}|+\max_{i=1}^n\max(a_{i,j},k-a_{i,j})$

所以我们可以枚举 Alice 取哪个，那么设除了这一对的答案前半部分为 $sum$，后半部分为 $mx$，那么设修改为 $x$，那么答案就是 $|a_{i,m-j+1}-x|+sum+\max(mx,\max(x,k-x)-|a_{i,m-j+1}-x|)$，基于 $a_{i,m-j+1}$ 和 $\frac{k}{2}$ 把值域分成三段计算即可。

可以做到 $O(n^2)$，但我偷懒用了可删堆所以 $O(n^2\log n)$。

```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

const int N = 1e6 + 5;

int n, m, k, a[2005][2005], res;

struct tree {
	priority_queue <int> q, s;
	
	void push (int x) {
		q.push(x);
		return;
	}
	
	void erase (int x) {
		s.push(x);
		return;
	}
	
	int top() {
	    while (q.size() && s.size() && q.top() == s.top()) q.pop(), s.pop();
	    return q.top();
	}
	
	void pop() {
		while (q.size() && s.size() && q.top() == s.top()) q.pop(), s.pop();
		q.pop();
		return;
	}
};

int Get (int j) {
	tree q;
	int sum = 0;
	for (int i = 1; i <= n; ++ i ) q.push(max(a[i][j], k - a[i][j]) - abs(a[i][j] - a[i][m - j + 1])), sum += abs(a[i][j] - a[i][m - j + 1]);
	q.push(0);
	int res = 1e18;
	for (int i = 1; i <= n; ++ i ) {
		sum -= abs(a[i][j] - a[i][m - j + 1]);
		q.erase(max(a[i][j], k - a[i][j]) - abs(a[i][j] - a[i][m - j + 1]));
		int mx = q.top();
		int b = a[i][m - j + 1];
		int L = (k + 1) / 2, R = b;
		int mi = 1e18;
	    if (L <= R) {
	        mi = min(mi, abs(b - L) + sum + max(mx, max(L, k - L) - abs(b - L)));
	        mi = min(mi, abs(b - R) + sum + max(mx, max(R, k - R) - abs(b - R)));
	        int now = max(L, k - L) - abs(b - L);
	        if (now < mx) {
	        	int x = min(R, L + (mx - now) / 2);
	        	mi = min(mi, abs(b - x) + sum + max(mx, max(x, k - x) - abs(b - x)));
			}
		} 
		L = b, R = k / 2;
		if (L <= R) {
			mi = min(mi, abs(b - L) + sum + max(mx, max(L, k - L) - abs(b - L)));
			mi = min(mi, abs(b - R) + sum + max(mx, max(R, k - R) - abs(b - R)));
			int now = max(R, k - R) - abs(b - R);
			if (now < mx) {
				int x = max(L, R - (mx - now) / 2);
				mi = min(mi, abs(b - x) + sum + max(mx, max(x, k - x) - abs(b - x)));
			} 
		}
		L = 0, R = min(k / 2, b);
		if (L <= R) {
			mi = min(mi, abs(b - L) + sum + max(mx, max(L, k - L) - abs(b - L)));
			mi = min(mi, abs(b - R) + sum + max(mx, max(R, k - R) - abs(b - R)));
		}
		L = max((k + 1) / 2, b), R = k;
		if (L <= R) {
			mi = min(mi, abs(b - L) + sum + max(mx, max(L, k - L) - abs(b - L)));
			mi = min(mi, abs(b - R) + sum + max(mx, max(R, k - R) - abs(b - R)));
		}
		int x = k / 2;
		mi = min(mi, abs(b - x) + sum + max(mx, max(x, k - x) - abs(b - x)));
		x = k / 2 + 1;
		mi = min(mi, abs(b - x) + sum + max(mx, max(x, k - x) - abs(b - x)));
		res = min(res, mi);
		q.push(max(a[i][j], k - a[i][j]) - abs(a[i][j] - a[i][m - j + 1]));
		sum += abs(a[i][j] - a[i][m - j + 1]);
	}
	return res;
}

signed main() {
	ios :: sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	cin >> n >> m >> k;
	for (int i = 1; i <= n; ++ i )
	    for (int j = 1; j <= m; ++ j )
	        cin >> a[i][j];
	    
    for (int j = 1; j <= m / 2; ++ j ) {
    	int m1 = Get(j);
    	for (int i = 1; i <= n; ++ i ) swap(a[i][j], a[i][m - j + 1]);
    	int m2 = Get(j);
    	res += min(m1, m2);
	}
	cout << res << '\n';
			
	return 0;
} 
```
