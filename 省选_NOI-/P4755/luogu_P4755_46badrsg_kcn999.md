提供一种题解区没有的做法。

---

依然是考虑分治，但是不需要令 $mid$ 为最大值位置，而是直接令 $mid = \dfrac{l+r}{2}$。

对于一个区间 $[l,r]$，设 $max1_j = \max\limits_{j \leq k \leq mid} \{ a_k \},max2_i = \max\limits_{mid < k \leq i} \{ a_k \}$，那么显然对于一个区间 $[j,i]$（$l \leq j \leq mid < i \leq r$)，如果 $a_j \times a_i \leq \max \{ max1_j,max2_i \}$，那么对答案的贡献为 $1$，否则为 $0$。

显然，$\forall j < j',max1_{j} \geq max1_{j'},\forall i > i',max2_i \geq max2_{i'}$，也就是 $max1,max2$ 都满足单调性。

我们可以在 $(mid,r]$ 中从左到右枚举 $i$，然后把 $[l,mid]$ 分成两个子区间 $S_1,S_2$，满足 $\forall j \in S_1,max1_j \geq max2_i,\forall j \in S_2,max1_j < max2_i$。显然 $S_1,S_2$ 满足 $S_1 = [l,c],S_2 = (c,mid]$ 的形式，并且随着 $i$ 不断增大（向右移），$c$ 只可能不变或变小（不动或向左移）。

![](https://cdn.luogu.com.cn/upload/image_hosting/x9xoe064.png)

对于 $[j,i]$（$j \in S_1$），对答案贡献 $1$ 的条件为 $a_j \times a_i \leq max1_j \Leftrightarrow a_i \leq \dfrac{max1_j}{a_j} \Leftrightarrow a_i \leq \left\lfloor \dfrac{max1_j}{a_j} \right\rfloor$。

对于 $[j,i]$（$j \in S_2$），对答案贡献 $1$ 的条件为 $a_j \times a_i \leq max2_i \Leftrightarrow a_j \leq \dfrac{max2_i}{a_i} \Leftrightarrow a_j \leq \left\lfloor \dfrac{max2_i}{a_i} \right\rfloor$。

那么我们可以开两个树状数组，分别维护 $S_1$ 中的 $\left\lfloor \dfrac{max1_j}{a_j} \right\rfloor$ 以及 $S_2$ 中的 $a_j$。枚举 $i$ 的时候，每当 $c$ 左移一位变成 $c-1$，就在 $S_1$ 的树状数组中删去 $\left\lfloor \dfrac{max1_c}{a_c} \right\rfloor$，并在 $S_2$ 的树状数组中增加 $a_c$。

计算贡献的时候，求出维护 $S_1$ 的树状数组中大于等于 $a_i$ 的个数，求出维护 $S_2$ 的树状数组中小于等于 $\left\lfloor \dfrac{max2_i}{a_i} \right\rfloor$ 的个数即可。

注意，这里要离散化，考虑我们只用维护 $\left\lfloor \dfrac{max1_j}{a_j} \right\rfloor$ 和 $a_j$，并且查询的时候只会查询 $a_i$ 和 $\left\lfloor \dfrac{max2_i}{a_i} \right\rfloor$，则离散化后最多只有 $4n$ 种元素，可以接受。

总复杂度为 $O(n \log^2 n)$。

```cpp
#include <cstdio>
#include <cctype>
#include <cstring>
#include <algorithm>
#define MAX_N (100000 + 5)
#define lowbit(x) ((x) & -(x))
using std::lower_bound;
using std::unique;
using std::sort;
using std::max;
using std::min;

int n;
int a[MAX_N], b[MAX_N * 4];
int s1[MAX_N * 4], s2[MAX_N * 4], cnt;
long long ans;

template <typename T>
void Read(T &x) {
	x = 0;
	char ch = getchar();
	while (!isdigit(ch)) ch = getchar();
	while (isdigit(ch)) x = x * 10 + ch - '0', ch = getchar();
}

template <typename T>
void Write(T x) {
	if (x >= 10) Write(x / 10);
	putchar(x % 10 + '0');
}

void Insert(int *s, int pos) {
	for (; pos <= cnt; pos += lowbit(pos)) 
		++s[pos];
}

void Delete(int *s, int pos) {
	for (; pos <= cnt; pos += lowbit(pos))
		--s[pos];
}

int Count(int *s, int pos) {
	int res = 0;
	for (; pos; pos -= lowbit(pos))
		res += s[pos];
	return res;
}


void Solve(int l, int r) {
	if (l == r) {
		if (a[l] == 1) ++ans;
		return;
	}
	int mid = l + r >> 1;
	Solve(l, mid);
	Solve(mid + 1, r);
	// 离散化
	cnt = 0;
	for (int i = mid, max1 = 0; i >= l; --i) {
		max1 = max(max1, a[i]);
		b[++cnt] = max1 / a[i];
	}
	for (int i = mid + 1, max1 = a[mid], max2 = 0, j = mid; i <= r; ++i) {
		max2 = max(max2, a[i]);
		while (l <= j && max1 < max2) {
			b[++cnt] = a[j];
			max1 = max(max1, a[--j]);
		}
		b[++cnt] = a[i];
		b[++cnt] = max2 / a[i];
	}
	sort(b + 1, b + cnt + 1);
	cnt = unique(b + 1, b + cnt + 1) - b - 1;
	// 计算贡献
	for (int i = mid, max1 = 0; i >= l; --i) {
		max1 = max(max1, a[i]);
		Insert(s1, lower_bound(b + 1, b + cnt + 1, max1 / a[i]) - b);
	}
	for (int i = mid + 1, max1 = a[mid], max2 = 0, j = mid; i <= r; ++i) {
		max2 = max(max2, a[i]);
		while (l <= j && max1 < max2) {
			Delete(s1, lower_bound(b + 1, b + cnt + 1, max1 / a[j]) - b);
			Insert(s2, lower_bound(b + 1, b + cnt + 1, a[j]) - b);
			max1 = max(max1, a[--j]);
		}
		ans += Count(s1, cnt) - Count(s1, lower_bound(b + 1, b + cnt + 1, a[i]) - b - 1);
		ans += Count(s2, lower_bound(b + 1, b + cnt + 1, max2 / a[i]) - b);
	}
	// 清空树状数组
	for (int i = mid, max1 = 0; i >= l; --i) {
		max1 = max(max1, a[i]);
		Delete(s1, lower_bound(b + 1, b + cnt + 1, max1 / a[i]) - b);
	}
	for (int i = mid + 1, max1 = a[mid], max2 = 0, j = mid; i <= r; ++i) {
		max2 = max(max2, a[i]);
		while (l <= j && max1 < max2) {
			Insert(s1, lower_bound(b + 1, b + cnt + 1, max1 / a[j]) - b);
			Delete(s2, lower_bound(b + 1, b + cnt + 1, a[j]) - b);
			max1 = max(max1, a[--j]);
		}
	}
}

int main() {
	Read(n);
	for (int i = 1; i <= n; ++i) {
		Read(a[i]);
		b[i] = a[i];
	}
	Solve(1, n);
	Write(ans);
	return 0;
}
```
