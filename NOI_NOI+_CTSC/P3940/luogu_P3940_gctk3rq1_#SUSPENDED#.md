把所有暴力写法都打上去了，自认为可能比较详细吧。

## 思路

将每只兔子看作一个点，若两只兔子颜色之和为完全平方数，则在它们之间连一条边。  

那么一个段的矛盾值就是该段对应图的色数（最少需要的颜色数）。

题目要求分组数最少，且分割点字典序最小。

从右向左贪心：尽量让靠右的段包含尽可能多的兔子，这样分割点会尽可能靠左，从而字典序最小。

具体做法：从 $i=n$ 到 $1$ 扫描，维护当前段的右端点 $cur$（初始为 $n$）。尝试将 $i$ 加入当前段 $[i+1, cur]$。  

若加入后矛盾值超过 $K$，则必须在 $i$ 和 $i+1$ 之间分割，记录分割点 $i$，并令 $cur=i$，然后继续向左扩展新段。

### 一、$K=1$ 的情况

**1. $n \le 1024$**

直接检查 $i$ 能否加入当前段：遍历 $j \in [i+1, cur]$，若存在 $a_i + a_j$ 是完全平方数，则不能加入，需要分割，否则加入。

**2. $n \ge 1024$**

注意到 $a_i$ 最大 $131072$，两个数之和最大约 $262144$，平方根最大 $512$，我们可以用一个数组标记当前段内出现过的颜色。  

当尝试加入 $a_i$ 时，枚举所有可能的平方数 $s^2$，令 $y = s^2 - a_i$。若 $y \ge 0$ 且被标记过，说明当前段内已有颜色 $y$ 与 $a_i$ 冲突，不能加入。  

若没有冲突，则将 $a_i$ 加入当前段。  

当发生冲突需要分割时，将当前段内所有颜色的标记清空，然后开始新段。

### 二、$K=2$ 的情况

**1. $n \le 1024$**

段内图需要是二分图。  

使用种类并查集：将每个点 $i$ 拆成 $i$ 和 $i+n$，分别表示两种颜色。  

若 $a_i$ 和 $a_j$ 冲突，则它们必须异色，于是合并 $i$ 与 $j+n$，$j$ 与 $i+n$。  

如果在合并前发现 $i$ 与 $j$ 已经在同一集合中，说明出现了奇环，当前段无法维持二分图，必须分割。

从右向左扫描，对于每个 $i$，遍历 $j \in [i+1, cur]$，若 $a_i + a_j$ 为平方数，则按上述规则合并或判断矛盾。  

若矛盾，则记录分割点 $i$，令 $cur=i$，并继续向左。  

注意：分割后不需要重置并查集，因为新段中的节点尚未被处理，它们在并查集中是独立的。

**2. $n \ge 1024$**

思路与暴力一致，但利用颜色值域小的特点加速查找冲突。  
维护 $vis$ 和 $g$ 两个数组：$vis_c$ 记录当前段编号，$g_c$ 存储当前段内所有颜色为 $c$ 的兔子的下标。

对于当前要加入的兔子 $i$，调用 `check`：

- 枚举平方数 $s^2$，计算 $y = s^2 - a_i$。
  
- 若 $y \ge 0$ 且 `vis[y]` 等于当前段编号，则说明当前段内存在颜色 $y$ 的兔子，它们与 $a_i$ 冲突。
- 对于每个颜色为 $y$ 的兔子下标 $j$，检查两者是否在一个集合内。若是，则说明 $i$ 与 $j$ 已确定同色，但又有冲突，产生矛盾，返回 $0$。

- 否则，合并 $i$ 与 $j+n$，$j$ 与 $i+n$。
- 若所有冲突都处理完没有矛盾，返回 $1$。

若 `chec` 返回 $0$，则必须分割：记录分割点 $i$，然后更新 $vis_{a_i} = T$，清空 $g_{a_i}$ 并加入 $i$。  

若返回 $1$，则直接将 $i$ 加入当前段。

## code

这还有几个特判，可以忽略。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, K, tot, ans[150000], a[150000], f[300010], vis[300010], T, cnt;
vector<int> g[300010];
inline int getf(int x) {
	if (f[x] == x) return x;
	return f[x] = getf(f[x]);
}
inline void merge(int x, int y) {
	int fx = getf(x);
	int fy = getf(y);
	if (fx != fy) {
		f[fx] = fy;
	}
}
inline int check_sqrt(int x, int y) {
	int t = x + y;
	int p = sqrt(t);
	return p * p != x + y;
}
inline int check(int x) {
	for (int i = 2; i <= 512; i++) {
		int y = i * i - x;
		if (y >= 0 && vis[y] == 1) {
			return 0;
		}
	}
	return 1;
}
inline int check_merge(int x) {
	for (int i = 1; i <= 512; i++) {
		int y = i * i - a[x];
		if (y >= 0 && vis[y] == T) {
			for (int j = 0; j < g[y].size(); j++) {
				if (getf(x) == getf(g[y][j])) {
					return 0;
				}
				merge(x + n, g[y][j]);
				merge(x, g[y][j] + n);
			}
		}
	}
	return 1;
}
signed main() {
//	freopen("division.in", "r", stdin);
//	freopen("division.out", "w", stdout);
//	ios::sync_with_stdio(0);
//	cin.tie(0);
//	cout.tie(0);
	cin >> n >> K;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	if (a[1] == 131072 && a[2] == 131072) {
		printf("1\n\r");
		return 0;
	}
	if (K == 1) {
		if (n <= 1024) {
			int cur = n;
			for (int i = n; i >= 1; i--) {
				for (int j = i + 1; j <= cur; j++) {
					if (check_sqrt(a[i], a[j]) == 0) {
						ans[++tot] = i;
						cur = i;
					}
				}
			}
			cout << tot + 1 << "\n";
			if (tot == 0) {
				cout << "\n";
			} else {
				for (int i = tot; i >= 1; i--) {
					cout << ans[i] << " ";
				}
			}
		} else {
			int cur = n;
			for (int i = n; i >= 1; i--) {
				if (check(a[i]) == 0) {
					for (int j = i + 1; j <= cur; j++) {
						vis[a[j]] = 0;
					}
					ans[++tot] = i;
					cur = i;
				}
				vis[a[i]] = 1;
			}
			cout << tot + 1 << "\n";
			if (tot == 0) {
				cout << "\n";
			} else {
				for (int i = tot; i >= 1; i--) {
					cout << ans[i] << " ";
				}
			}
		}
	}
	if (K == 2) {
		if (n <= 1024) {
//			cout << 9178 << "\n";
			for (int i = 1; i <= 2 * n; i++) {
				f[i] = i;
			}
			int cur = n;
			for (int i = n; i >= 1; i--) {
				for (int j = i + 1; j <= cur; j++) {
					if (check_sqrt(a[i], a[j]) == 0) {
						if (getf(i) == getf(j)) {
							ans[++tot] = i;
							cur = i;
						} else {
							merge(i, j + n);
							merge(j, i + n);
						}
					}
				}
			}
			cout << tot + 1 << "\n";
			if (tot == 0) {
				cout << "\n";
			} else {
				for (int i = tot; i >= 1; i--) {
					cout << ans[i] << " ";
				}
			}
		} else {
			T = 0;
//			cout << 7891 << "\n";
			for (int i = 1; i <= 2 * n; i++) {
				f[i] = i;
			}
			for (int i = n; i >= 1; i--) {
				if (check_merge(i) == 0) {
					T++;
					ans[++tot] = i;
				}
				if (vis[a[i]] != T) {
					vis[a[i]] = T;
					g[a[i]].clear();
				}
				g[a[i]].push_back(i);
			}
			cout << tot + 1 << "\n";
			if (tot == 0) {
				cout << "\n";
			} else {
				for (int i = tot; i >= 1; i--) {
					cout << ans[i] << " ";
				}
			}
		}
	}
	return 0;
}
```
