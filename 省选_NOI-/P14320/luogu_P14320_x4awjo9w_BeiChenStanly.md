# 分析
从简单版来到困难版，思路上没有什么变化，都是先反转 $[1,n]$ 区间，然后根据 $[1,n]$ 询问的结果分情况讨论。
1. 如果结果是 $n-2$，此时两个坏掉的灯都显露出来，可以直接二分，次数不超过 $2+2\log_2n=20$；
2. 如果结果是 $n$，说明两个坏掉的灯都没有取反，又因为题目说坏灯不会连续两次取反，所以再取反一次就可以二分，次数比第一种情况多了一个取反，不超过 $21$；
3. 如果结果是 $n-1$，说明一个坏掉的灯显露出来了，一个没有显露出来，这种情况可以先二分找到显露出来的坏灯，然后反转使另一个显露出来，最后二分找到另一个坏灯。但是这里有个问题，就是我们不知道第一个灯在取反之后的亮灭情况，还要再查询一次，此时需要查询 $2+\log_2n+1+1+\log_2n=22$ 次，超出了限制，只能拿到 $95$ 分。
# 优化
问题主要是出在第三种情况，我们需要多查询一次第一个灯的亮灭才能二分。但是其实可以排除它的干扰，具体地说，我们可以在二分第二个灯时选择不包含第一个坏灯的区间进行查询，这样就不会受到第一个坏灯的影响，从而不需要额外的查询。
# 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
int ask(int op, int a, int b) {
	cout << op << ' ' << a << ' ' << b << endl;
	if (op == 2) {
		int ret;
		cin >> ret;
		return ret;
	}
	return -1;
}
int main() {
	int T;
	cin >> T;
	while (T--) {
		int n;
		cin >> n;
		if (n == 2) {
			ask(3, 1, 2);
			continue;
		}
		ask(1, 1, n);
		int start = ask(2, 1, n);
		if (start == n - 2) {
			int L = 1, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (ask(2, 1, mid) == mid)
					L = mid + 1;
				else
					R = mid;
			}
			int ans1 = L;
			++L, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (ask(2, ans1 + 1, mid) == mid - ans1)
					L = mid + 1;
				else
					R = mid;
			}
			ask(3, ans1, L);
		} else if (start == n) {
			ask(1, 1, n);
			int L = 1, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (ask(2, 1, mid) == 0)
					L = mid + 1;
				else
					R = mid;
			}
			int ans1 = L;
			++L, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (ask(2, ans1 + 1, mid) == 0)
					L = mid + 1;
				else
					R = mid;
			}
			ask(3, ans1, L);
		} else {
			int L = 1, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (ask(2, 1, mid) == mid)
					L = mid + 1;
				else
					R = mid;
			}
			int ans1 = L;
			ask(1, 1, n);
			// 95分做法
			// int now = ask(2,ans1,ans1);// 这1步就是22步比21多的那1步
			// L = 1,R = n;
			// while(L<R){
			//     int mid = (L+R)/2;
			//     int res = ask(2,1,mid);
			//     if(1 <= ans1 && ans1 <= mid) res -= now;
			//     if(res == 0) L = mid+1;
			//     else R = mid;
			// }
			L = 1, R = n;
			while (L < R) {
				int mid = (L + R) / 2;
				if (mid < ans1) {
					if (ask(2, L, mid)) {
						R = mid;
						while (L < R) {
							int mid2 = (L + R) / 2;
							if (ask(2, L, mid2))
								R = mid2;
							else
								L = mid2 + 1;
						}
						break;
					} else {
						L = mid + 1;
					}
				} else {
					if (ask(2, mid + (mid == ans1), R)) {
						L = mid + (mid == ans1);
						while (L < R) {
							int mid2 = (L + R) / 2;
							if (ask(2, L, mid2))
								R = mid2;
							else
								L = mid2 + 1;
						}
						break;
					} else {
						R = mid + (mid == ans1) - 1;
					}
				}
			}
			ask(3, ans1, L);
		}
	}
}
```
