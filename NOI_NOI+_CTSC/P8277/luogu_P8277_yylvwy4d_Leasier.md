首先有一个简单的暴力：

- 设 $dp_{i, j}$ 表示考虑到 $i$，在 $[1, i]$ 中选了 $j$ 个数放进子序列是否可行。
- 暴力转移是 $O(n^3)$ 的，BIT 优化即可做到常数极小的 $O(n^2 \log n)$。

但是这个做法看上去没啥前途 /ng

~~至少我模拟赛时想了 40min 还是不会做（~~

但是注意到把 bool 作为状态值往往是浪费的，考虑把 $j$ 扔到状态值上去。

但是直接取 $\max$ 显然是不可取的，因为下一位是 `U` 还是 `D` 的影响不容忽视。

于是我们直接设 $f_i$ 表示考虑到 $i$，在 $[1, i]$ 中选了 $j + 1$ 个数放进子序列是否可行，满足 $s_{j + 1} = $ `U` 且尽可能大；$g_i$ 类似。

转移时讨论一下 $s_{f_i + 2}, s_{g_i + 2}$，并用 BIT 优化即可。时间复杂度为 $O(n \log n)$。

代码：
```cpp
#include <stdio.h>

inline int max(int a, int b){
	return a > b ? a : b;
}

inline int lowbit(int x){
	return x & (-x);
}

typedef struct {
	int tree[300007];
	
	inline int get_max(int x){
		int ans = 0;
		while (x > 0){
			ans = max(ans, tree[x]);
			x -= lowbit(x);
		}
		return ans;
	}
	
	inline void update(int n, int x, int k){
		while (x <= n){
			tree[x] = max(tree[x], k);
			x += lowbit(x);
		}
	}
} BIT;

BIT bit1, bit2, bit3, bit4;
int p[300007], dp1[300007], dp2[300007];
char s[300007];

int main(){
	int n, ni, ans = 0;
	scanf("%d", &n);
	ni = n - 1;
	for (register int i = 1; i <= n; i++){
		scanf("%d", &p[i]);
	}
	scanf("%s", &s[1]);
	for (register int i = 1; i <= n; i++){
		dp1[i] = max(bit1.get_max(p[i] - 1), bit2.get_max(n - p[i]));
		if (dp1[i] == 0 && s[1] == 'D'){
			dp1[i] = -1;
		} else if (dp1[i] < ni){
			if (s[dp1[i] + 2] == 'U'){
				bit1.update(n, p[i], dp1[i] + 1);
			} else {
				bit3.update(n, p[i], dp1[i] + 1);
			}
		}
		dp2[i] = max(bit3.get_max(p[i] - 1), bit4.get_max(n - p[i]));
		if (dp2[i] == 0 && s[1] == 'U'){
			dp2[i] = -1;
		} else if (dp2[i] < ni){
			if (s[dp2[i] + 2] == 'U'){
				bit2.update(n, n - p[i] + 1, dp2[i] + 1);
			} else {
				bit4.update(n, n - p[i] + 1, dp2[i] + 1);
			}
		}
		ans = max(ans, max(dp1[i], dp2[i]));
	}
	printf("%d", ans);
	return 0;
}
```
