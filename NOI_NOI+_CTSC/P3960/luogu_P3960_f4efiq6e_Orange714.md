思路原创 @[huangjieming0703](luogu://user/1098988)

%%% hjm dalao 线段树 + vector 做法钛强了！！！

## 思路分析
先来分析 $n = 1$ 的情况，也就是题目中的二维平面是一个数列。

当我们把位置为第 $x$ 个数字删掉并放在队尾时，情况如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/wvl56het.png)

这时如果朴素模拟，那就需要把 $x + 1$ 到 $m$ 的每个数都往前面移动一位，再把 $x$ 上的元素放到 $m$ 上。  
显然，复杂度炸了。

为了保护复杂度~~和洛谷评测机~~，我们肯定不能把 $x + 1$ 到 $m$ 的元素都暴力往前移。而对于多出来的放在队尾的第 $x$ 个元素，那就需要额外处理。这里考虑使用一个动态数组来存储被移出来的元素。  
但 $x + 1$ 到 $m$ 的元素如何用其他方法处理？当前面的第 $x$ 个元素被删除之后，把它看作一个空位，那么在这个序列中，每个元素的当前位置就是它当前在这个序列中的排序（除去空位），而它的编号就是它当前的下标，也就是它的原位。

那这个问题也就转换成了一个区间查询第 $k$ 小，直接用线段树解决。  
每次删除第 $x$ 个元素，先查询序列中除去空位的第 $x$ 个位置，输出答案，再把这个位置更新为空位。  
对于把它插入序列尾部的操作，用 vector 动态数组处理即可。  
最多进行 $3\times10^5$ 次操作，时间复杂度和空间复杂度都没锅。

再来看二维平面中的情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/7qlgp4h5.png)

发现按照题面要求操作，发生变化的行列只有第 $x$ 行和第 $m$ 列。  
相当于把第 $x$ 行第 $y$ 个元素删除，在末尾补上 $(x + 1,m)$；把第 $m$ 列第 $x$ 个元素删除，并在末尾补上 $(x,y)$。

那么，只需要把原二维空间拆解成 $n + 1$ 个序列：

![](https://cdn.luogu.com.cn/upload/image_hosting/lwt2hlhh.png)

每次按如上说明，进行两次一维序列上的操作即可。

## Code

```cpp
#include <cctype>
#include <cstdio>
#include <vector>
#define int long long

using namespace std;

int num; char c;
inline int read () {
	num = 0, c = getchar();
	while (!isdigit(c)) c = getchar();
	while (isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
	return num;
}

const int N = 3e5 + 5, hjm = N * 2;
int n, m, q;
int rt[N];
struct huangjieming0703 {
	int lc, rc, sum;
} t[N * 20]; int idx;
vector <int> v[N];

void update (int &p, int l, int r, int x) {
	if (!p) p = ++ idx;
	t[p].sum ++;
	if (l == r) return;
	int mid = l + r >> 1;
	if (x <= mid) update(t[p].lc, l, mid, x);
	else update(t[p].rc, mid + 1, r, x);
}
int query (int p, int l, int r, int k) {
	if (!p) return l + k - 1;
	if (l == r) return l;
	int mid = l + r >> 1, val = mid - l + 1 - t[t[p].lc].sum;
	if (val >= k) return query(t[p].lc, l, mid, k);
	else return query(t[p].rc, mid + 1, r, k - val);
}
inline int iChen (int x, int y, int len) {
	int val = query(rt[x], 1, hjm, y);
	update(rt[x], 1, hjm, val);
	if (val > len) {
		return v[x][val - len - 1];
	} else {
		if (x == n + 1) return val * m;
		else return val + (x - 1) * m;
	}
}

signed main () {
	n = read(), m = read(), q = read();
	int x, y;
	while (q --) {
		x = read(), y = read();
		if (y == m) {
			int ans = iChen(n + 1, x, n);
			v[n + 1].push_back(ans);
			printf("%lld\n", ans);
		} else {
			int ans1 = iChen(x, y, m - 1), ans2 = iChen(n + 1, x, n);
			v[x].push_back(ans2), v[n + 1].push_back(ans1);
			printf("%lld\n", ans1);
		}
	}
	return 0;
} 
```
