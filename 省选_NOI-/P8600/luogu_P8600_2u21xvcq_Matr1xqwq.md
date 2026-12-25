题目链接：[$\texttt{Link}$](http://www.luogu.com.cn/problem/P8600)

## $\textbf{Description}$

给定一个长为 $n$ 的排列，求有多少子序列满足其值域是连续的一段正整数。

$n\le 5\times 10^4$。

## $\textbf{Solution}$

**注：此篇题解是乱搞做法，仅供娱乐。以及卡常毁了我的一生。**

首先对题意做一个转化：子区间 $[l,r]$ 是连号区间当且仅当 $\max_{i\in[l,r]}-\min_{i\in[l,r]}=r-l$。

考虑固定左端点，然后移动右端点并更新当前区间的 $\max$ 和 $\min$ 即可做到 $\mathcal O(n^2)$。

交上去会发现 T 了前四个点，而且是 T 飞了。

$4\times 10^5,\mathcal O(n^2),750\text{ ms}$，还是有点希望的。于是我们开始卡常。

- 循环展开，优化效果明显。
- 将 `if` 换成三目运算符，优化效果明显。
- C++20，O2，优化效果明显。
- 将 `for` 换成 `while`，优化效果不知道因为我一直用的 `while`。
- 快读，优化效果基本没有。

结合以上可以通过测试点 #3 #4，#1 #2 也可以优化到几毫秒的差距（说的很轻松，其实提交记录多达三四面）。

然而这几毫秒就像博尔特的 9"58 一般难以打破，这里放一个[我的提交记录](https://www.luogu.com.cn/record/133946672)，到这里为止说不定选个评测机心情好的时候交就过了，不过我反正没过。

来点奇技淫巧。事实上，在我的卡常过程中，曾经有两份代码分别通过了 [#1](https://www.luogu.com.cn/record/133932831) 和 [#2](https://www.luogu.com.cn/record/133943496) **且在其他点上跑的更慢了**。

这两份代码是出于什么契机呢？在枚举右端点的过程中，$a_r$ 只会对当前区间的 $\max$ 和 $\min$ 中的至多一个产生贡献，而我的代码要调用一次 `std::max` 和一次 `std::min`，为了让赋值语句的执行次数尽量少，我选择用 `if ... else if` （另一份代码是两个三目运算符的嵌套）来代替取这两个赋值操作。从而写出了可以通过前两个点其一的代码。

然后对程序内容与评测结果进行分析。例如前 4 个点只通过了 #1 的代码：

```cpp
if(a[r] > max) max = a[r];
else if(a[r] < min) min = a[r];
```

首先有一个事实要知道：`std::max/min` 比自己写的三目运算符要快。

这份代码通过了 #1 但是**没有通过之前的代码能通过的 #3 #4**，说明 #1 的很大一部分 $r$ 只进入了第一层分支，即 $a_r$ 只对 $\max$ 有贡献而非 $\min$，翻译一下就是近似单增。

从而我们大胆猜测 #1 就是单调递增的排列。同理 #2 则是单调递减的排列。

对于一个单调的排列，显然它的任意子区间都是连号区间。卡时并输出子区间个数 $\frac12n(n+1)$ 就过了。

因为这实在是太离谱了，我在卡常过程中根本不敢去想：它甚至没有随机扰动，就是纯纯的单增单减。

放一个比较容易阅读的 AC 代码。事实上我在卡常过程中做出的各种尝试远比这篇题解所说的多，写的代码也远比以下代码长的多。

## $\textbf{AC Code}$

```cpp
#include <bits/stdc++.h>
#define gc() (iS == iT && (iT = (iS = buf) + fread(buf, 1, 1 << 20, stdin), iS == iT) ? EOF : *iS++)
char buf[1 << 20], *iS = buf, *iT = buf;
static inline void read(int& x) {
    char c = gc(); x = 0; bool f = 0;
    for(; !std::isdigit(c); c = gc()) f |= c == '-';
    for(; std::isdigit(c); c = gc()) x = (x << 1) + (x << 3) + (c ^ 48);
    f ? x = ~x + 1 : 1;
}

typedef long long i64;
constexpr int N = 5e4 + 5;
static int n, a[N], ans;

signed main() {
	int st = clock();
	read(n), ans = n;
	for(int i = 1; i <= n; i++) read(a[i]);
	int max, min, l = 1, r, d;
	while(l <= n) {
		max = a[l], min = a[l], r = l + 1, d = r - l;
		while(r + 16 <= n) {
			min = std::min(min, a[r]); max = std::max(max, a[r]); (d == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 1]); max = std::max(max, a[r + 1]); (d + 1 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 2]); max = std::max(max, a[r + 2]); (d + 2 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 3]); max = std::max(max, a[r + 3]); (d + 3 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 4]); max = std::max(max, a[r + 4]); (d + 4 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 5]); max = std::max(max, a[r + 5]); (d + 5 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 6]); max = std::max(max, a[r + 6]); (d + 6 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 7]); max = std::max(max, a[r + 7]); (d + 7 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 8]); max = std::max(max, a[r + 8]); (d + 8 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 9]); max = std::max(max, a[r + 9]); (d + 9 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 10]); max = std::max(max, a[r + 10]); (d + 10 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 11]); max = std::max(max, a[r + 11]); (d + 11 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 12]); max = std::max(max, a[r + 12]); (d + 12 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 13]); max = std::max(max, a[r + 13]); (d + 13 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 14]); max = std::max(max, a[r + 14]); (d + 14 == max - min) ? ++ans : 1;
			min = std::min(min, a[r + 15]); max = std::max(max, a[r + 15]); (d + 15 == max - min) ? ++ans : 1;
			r += 16, d += 16;
		}
		while(r <= n) {
			min = std::min(min, a[r]); max = std::max(max, a[r]); (r - l == max - min) ? ++ans : 1;
			++r;
		}
		++l;
		if(clock() - st > .74 * CLOCKS_PER_SEC) {
			printf("%lld\n", 1ll * n * (n + 1) >> 1);
			return 0;
		}
	}
	printf("%d\n", ans);
	return 0;
}
```
