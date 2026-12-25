## 题意回顾

给定一个长度为 $ n $ 的数组，你需要进行操作：

* 选取一个长度大于 $ 1 $ 的子段，将这个子段插入到其他位置。

你最多进行 $ q_{max} $ 次操作，以把数组转化为给定的目标形态，请判断可行性（20 分）并输出方案（80 分）。

$ q_{max} \ge n $，$ 1 \le n \le 5 \times 10^4 $。单组测试点内 $ n $ 的和不超过 $ 10^5 $。

## 分析

### 第一问：判断是否有解（20 分）

先判断 $ a $ 和 $ a' $ 的元素组成一致性。

> 观察 1：如果存在 $ |R| \ge 2 $ 且 $ R $ 同时为 $ a,a' $ 的子段，则可以在 $ n-2 $ 步内转换。

每次找到 $ R $ 在 $ a' $ 中出现的位置的相邻一个元素，然后把 $ a $ 在 $ S $ 中移动使得拼接上那个元素，此时 $ a,a' $ 的公共子段长度增加 $ 1 $。故最多 $ n-2 $ 步即可完成。

> 观察 2：当 $ n \ge 4 $ 时必然可以在 $ 2 $ 步内制造出观察 1 中提到的公共子段 $ R $。


对于元素 $ a_1 $，进行以下分类讨论（数组中下标均认为从 $ 1 $ 开始）:

* 对于 $ a_1 = a'_1 $ 的情况：
  * 若 $ a_2=a'_2 $，已经存在公共子段 $ R $；
  * 若 $ a_2 \ne a'_2 $，必有 $ a_i=a'_2 (3 \le i \le n $），则 $ i<n $ 时，可以把 $ a_i $ 和 $ a_{i+1} $ 一起移动到 $ a_1 $ 后面，进入 $ a_2= a'_2 $ 情况；若 $ i=n $ 则可以把 $ a_2 \sim a_{i-1} $ 的部分移动到 $ a_n $ 之后，进入 $ a_2 = a'_2 $ 情况。故可以在 $ 1 $ 次内制造出公共子段 $ R $。
* 对于 $ a_1 \ne a'_1 $ 的情况：
  * 必有 $ a'_1=a_i(2 \le i \le n) $；
  * 若 $ i < n $ 可以把 $ a_i $ 和 $ a_{i+1} $ 一起移动到 $ a_1 $ 前面，进入 $ a_1=a'_1 $ 情况；
  * 若 $ i=n $ 则可以把 $ a_1 \sim a_{n-1} $ 移动到 $ a_n $ 后面，进入 $ a_1=a'_1 $ 情况。
  * 故本情况可以在 $ 2 $ 次内制造出公共子段 $ R $。

> 观察 3：$ n \le 2 $ 时，能转换的充要条件是 $ a = a' $；$ n=3 $ 时，能转换的充要条件是 $ a' $ 是 $ a+a $ 的子段，$ a+a $ 为两个 $ a $ 拼接到一起。

前者显然，后者可以发现 $ n=3 $ 时每次有意义的移动操作都可以理解为把 $ a_1 $ 移动到 $ a_3 $ 之后，或反向操作，相当于把 $ a $ 前后连接成环后取出一段子段。显然只有 $ 1 $ 次操作是必要的。

则根据以上结论进行判断、模拟即可。

### 第二问：进行输出方案（80 分）

$ n \le 3 $ 时，容易完成操作。

当 $ a,a' $ 的最长公共子段 $ R $ 的长度 $ |R| < 2 $ 时，因为操作只有两步可以暴力模拟。

当 $ 2 \le |R| < n $ 时，这 $ n-2 $ 步操作可以理解为：

* 找到 $ R $ 在 $ a' $ 中出现的首个开头位置 $ p $；
* 找到 $ a'_{p+|R|}=a_{t} $ 且 $ a_t $ 不在 $ R $ 在 $ a $ 中出现的首段范围中；
* 将 $ R $ 在 $ a $ 中出现的首段范围移动到 $ a_t $ 之前。

可以把 $ R $ 在 $ a $ 中的位置压缩成一个标记，这样 $ a $ 中的字符是不断减少的，我们可以用树状数组找到前 $ i $ 个字符中未被删除的字符个数即可求出插入位置 $ k $。

而 $ R $ 在 $ a' $ 中的出现位置，本构造方法下是一段从 $ 1 $ 开始的连续段，即前缀。因此只需要找到 $ a'_{p+|R|} $ 相同的字符在 $ a $ 中的所有出现位置即可，可以开一个动态数组表来记录所有位置，每次拼接进 $ R $（即从 $ a $ 中删除，放进标记中）一个字符就将这个字符从表中删除。

时间复杂度为 $ O(n \log n) $，瓶颈在于树状数组的单点修改和前缀和查询。

## 标程

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <queue>
using namespace std;
const int N = 5e4 + 5;
int T;
int n, m, q;
int a[N], b[N], a1[N], a2[N];
int buc[N];
struct node {
	int l, r, k;
};
vector<node> vec;
queue<int> pos[N];
int c[N];
inline int lowbit(int x) {return x & (-x);}
inline void update(int x, int v) {
    for(int i = x; i <= n; i += lowbit(i)) c[i] += v;
}
inline int query(int x) {
    int res = 0;
    for(int i = x; i >= 1; i -= lowbit(i)) res += c[i];
    return res;
}
void Move(int l, int r, int k) {
    if(l >= 1) {
        int px = 0;
        for(int i = 1; i <= n; i++) {
            if(l <= i && i <= r) {
                continue;
            }
            a1[++px] = a[i];
        }
        int qx = 0;
        for(int i = 1; i <= k; i++) a2[++qx] = a1[i];
        for(int i = l; i <= r; i++) a2[++qx] = a[i];
        for(int i = k + 1; i <= px; i++) a2[++qx] = a1[i];
        for(int i = 1; i <= n; i++) a[i] = a2[i];
    } else l = -l;
    if(l == 1 && k == 0) return;
	vec.push_back((node){l, r, k});
}
int main() {
	cin >> T >> q;
	for(int ti = 1; ti <= T; ti++) {
		vec.clear();
		cin >> n >> m;
		for(int i = 1; i <= 5e4; i++) buc[i] = 0;
		for(int i = 1; i <= n; i++) scanf("%d", &a[i]), buc[a[i]]++;
		for(int j = 1; j <= m; j++) scanf("%d", &b[j]), buc[b[j]]--;
		int ok = 0;
		int tk = 0;
		for(int i = 1; i <= 5e4; i++) ok += (buc[i] != 0), tk += (i <= n) && (a[i] == b[i]);
		if(ok) {puts("-1"); continue;}
		else if(tk == n) {}
		else if(n <= 2) {puts("-1"); continue;}
		else if(n == 3) {
			int z[12] = {0};
			for(int i = 1; i <= 6; i++) z[i] = a[(i - 1) % 3 + 1];
			for(int i = 2; i <= 3; i++) {
				z[0] = i;
				for(int j = i; j <= i + 2; j++) {
					if(b[j - i + 1] != z[j]) z[0] = 0;
				}
				if(z[0]) break;
			}
			if(z[0] == 0) {puts("-1"); continue;}
			else if(z[0] == 2) Move(2, 3, 0);
			else if(z[0] == 3) Move(1, 2, 1);
		} else {
			if(a[1] != b[1]) {
				for(int i = 2; i <= n; i++) {
					if(b[1] == a[i]) {
						if(i < n) Move(i, i + 1, 0);
						else Move(1, n - 1, 1);
						break;
					}
				}
			}
			if(a[2] != b[2]) {
				for(int i = 3; i <= n; i++) {
					if(b[2] == a[i]) {
						if(i < n) Move(i, i + 1, 1);
						else Move(2, i - 1, 2);
						break;
					}
				}
			}
			for(int i = 3; i <= n; i++) {
                pos[a[i]].push(i);
			}
			for(int i = 3; i <= n; i++) update(i, 1);
			int ps = 2;
			for(int i = 3; i <= n; i++) {
                int pb = pos[b[i]].front(); pos[b[i]].pop();
                Move(-query(ps) - 1, query(ps) + i - 1, query(pb - 1));
                update(pb, -1);
                ps = pb;
			}
		}
        printf("%d\n", (int)vec.size());
        for(int i = 0; i < vec.size(); i++) printf("%d %d %d\n", vec[i].l, vec[i].r, vec[i].k);
	}
	return 0;
}
```

## 后记

checker 采用了题目描述中所说的“众所周知”的数据结构，因为 checker 的运行时间限制本题数据范围很小。
