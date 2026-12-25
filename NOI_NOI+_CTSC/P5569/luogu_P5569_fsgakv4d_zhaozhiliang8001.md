# 思路
本题使用 GarsiaWachs 算法，算法过程如下（$a_i$ 代表第 $i$ **堆**石子）
### 算法过程
1. 我们首先从左到右找到第一个 $a_i \le a_{i+2}$，把 $i$ 合并到 $i+1$ 上面
2. 不断地把 $i$ 向前移动（将 $i$ 和 $i-1$ 换位置）直到 $a_j \ge a_i+a_{i+1}$，就把新合并的 $i+1$ 放在 $j$ 后面（若一直没有 $j$ 让她停下，就把她放在最前面）
3. 如果没有找到这样的 $i$ 就合并 $a_n$ 和 $a_{n-1}$
4. 继续第一步，直到石子堆数为 2 堆，就可以直接合并了

### 算法实现
我们用一个变量 $left$ 表示目前第一堆，用 $right$ 表示最后一堆，显然初始 $left=1,right=n$ 所以一直模拟算法操作，直到堆的数量在两堆及以内，就可以直接合并了，模拟不难写，用一个数组就可以，~~大佬们都在用 vector 可是蒟蒻不会~~，要记得每次合并都记上代价，具体的操作细节看代码注释即可。
# 代码
```cpp
#include <bits/stdc++.h>
#define int long long
#define AC return 0 
using namespace std;
const int N = 4e4 + 10;
int n, a[N], ans; // a[i]为第i堆石子数量，ans答案 
signed main() {
	cin >> n;
	for (int i = 1; i <= n; i++) scanf("%lld", &a[i]);
	int left = 1, right = n; // 如上面所说，初始状态 
	while (right - left + 1 >= 3) { // 堆数比3多 
		int k;
		for (k = left; k + 2 <= right; k++) { // 找那个数 
			if (a[k] <= a[k + 2]) { // 找到了 
				a[k + 1] += a[k]; // 合并 
				ans += a[k + 1];  // 把合并所需要的代价记上 
				for (int i = k; i > left; i--) 
					a[i] = a[i - 1]; // 把石子合并后左边的往右错一位，填补空位 
				left++;
				int j = k; // 算法过程第二步 
				while (j >= left && a[j + 1] > a[j]) {
					swap(a[j], a[j + 1]); j--; // 向前移动 
				}
				break;
			}
		}
		if (k + 2 == right + 1) { // 如果没有找到，即操作3 
			a[right - 1] += a[right]; // 合并最后的两个石子堆 
			right--;
			ans += a[right]; // 代价也要记 
		}
	}
	ans += a[left] + a[right]; // 一定别忘了记上最后一次合并两堆的代价 
	cout << ans << endl;
	AC;
}
```
