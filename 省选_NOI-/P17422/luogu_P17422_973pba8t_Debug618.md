评价：真被这个做法恶心到了。

**观前提醒：此做法虽然好想好理解，但实现起来可能十分复杂，而且可能需要一些卡常技巧。**~~当然也可能是我写太石了~~

如果有更好的实现方案欢迎一起讨论，发现题解有错误也欢迎指正。

---

## 题意简述

虽然题面已经够简洁了但还是讲一下。

维护一个序列，有两种操作，区间加和区间赋值，以及一种查询，给定一个位置 $x$，求有多少个在 $[l,r]$ 内的不同位置 $y$，使得位置在 $x\sim y$（含）的数中的最大值恰好在这个区间端点上。（若有多个最大值，任意一个在端点即可）

## 思路

看到前两个操作很容易想到线段树，但是询问貌似不是很好弄。~~也可能是我太菜了想不到~~

考虑答案由什么组成。先把 $l,r$ 的限制去掉，考虑 $y$ 从 $x$ 开始，不断向左或右扩展。先考虑向左的情况，设第一个大于 $a_x$ 的数为 $a_k$，发现在 $[k,x]$ 的 $y$ 都是合法的。然后由于 $a_k>a_x$，所以只要 $a_y<a_k~(y<k)$，这个区间就一定不合法。于是，在遇到下一个 $a_p\ge a_k$ 时，$p$ 也是一个合法的答案。

于是就有结论：找到 $x$ 左侧的第一个 $a_k>a_x$（这里也可以取等，但这样实现常数可能略大），然后不断找到左侧第一个 $a_p\ge a_k$，令 $p\leftarrow k$，直到找不到为止，每个 $p$ 以及一开始 $[k,x]$ 中的位置都是合法的答案。右侧同理。

加上 $l,r$ 的限制，就是刚刚合法的答案集合与 $[l,r]$ 的交。

但是如果这样暴力跳，显然 TLE。我们可以用 ST 表优化跳跃，但 ST 表是静态的，每次修改都要重新构建，$O(qn\log n)$ T 飞~~甚至比暴力慢~~。那怎么办呢？

既然不能一次构建全部，那么可以考虑分块。假设块长为 $b$，则一共有大约 $\dfrac{n}{b}$ 个块。

然后就是常规操作，区间加和赋值遇到整块就打懒标记，散块先应用懒标记然后暴力加。

因为我们还需要 st 表，所以每次数组变化后要重构。由于 st 表求的是下一个大于等于某个位置的值的位置，而整块加改变相对量不影响结果，整块赋值也好处理，相当于整块都能作为合法答案，可以直接判掉。所以对于整块的修改，不需要重构 st 表。

询问的时候，从 $x$ 所在块开始，先暴力找整块最大值第一个 $>a_x$ 的块，然后块内暴力找到首个 $>a_x$ 的确切位置，再从这个位置开始往左，每个块内跳 st 表。

这样时间复杂度达到 $O\bigg(q\left(b+\dfrac{n}{b}\right)\log b\bigg)$，考虑取 $b=\sqrt n$，算一下大概 $5.2\times10^8$，由于至多 $10$ 组 $n>1000$ 或 $m>1000$，大概 $5.2\times10^9$，又因为通常跑不满，并且实际上 $b=\sqrt n$ 不是最优值，微操一下块长，再卡卡常~~也许~~能过。

那么这样就可以了吗？

~~我一开始觉得行了就开始写代码，查询写一半才发现不对。~~

由于 st 表是块内构建的，没有办法从另一个块的某个位置跨块跳跃。所以我们还要实现，查找某个块内从左或右第一个大于等于一个值的位置。由于这个操作一个块只要一次，可以用二分，单次询问复杂度也是 $O\Big(\dfrac{n}{b}\log b\Big)$。这样需要额外维护每个块的前缀和后缀最大值，构建复杂度线性。

然而这样还不够，因为有些块可能会被 $x$ 或找到的第一个 $a_k>a_x$ 的 $k$ 割开，前后缀最大值就用不了了。或许需要再开一个 st 表？但猜测常数会炸飞。实际上容易发现，被割开的块最多只有 $2$ 个，于是这两个散块可以暴力找。

然后就结束了。可以开始~~愉快地~~写代码啦！

[提交记录](/record/297437147)

洛谷 9.55 s，CF 9.296 s，应该是最劣解罢。

不过没有卡得很细致，主要是代码太~~石~~长不想卡了。

:::info[我的实现]

```cpp
#include <bits/stdc++.h>
using namespace std; 

namespace io {
	const size_t BUFSIZE = 1 << 20; 
	
    char buf[BUFSIZE], *p1 = buf, *p2 = buf; 
    
    inline char getc () { return (p1 == p2 && (p2 = (p1 = buf) + cin.rdbuf()->sgetn(buf, BUFSIZE), p1 == p2) ? EOF : *p1++); }
    inline void putc (const char x) { cout.rdbuf()->sputc(x); }
    
    template<typename T>
    inline void readInt (T &x) {
        x = 0; 
        char ch = getc(); 
        while (ch != EOF && (ch < '0' || ch > '9')) ch = getc(); 
        while (ch >= '0' && ch <= '9') x = (x << 3) + (x << 1) + (ch & 15), ch = getc(); 
    }
	
    template<typename T>
    inline T readInt () { T s; readInt(s); return s; }
    
    template<typename T>
    inline void print (T x) {
        static char res[40]; 
        if (x < 0) putc('-'), x = -x; 
        int len = 0; 
        do { res[len++] = x % 10 ^ 48, x /= 10; } while (x); 
        while (len--) cout.rdbuf()->sputc(res[len]); 
    }
    
    inline void print (char ch) { cout.rdbuf()->sputc(ch); }
    
    template<typename T, typename ...Args>
    inline void readInt (T &x, Args &...args) { readInt(x); readInt(args...); }
    
    template<typename T, typename ...Args>
    inline void print (T x, Args ...args) { print(x); print(args...); }
}

using namespace io; 

const int N = 1e5 + 5, LENB = 90, B = N / LENB + 5, LG = __lg(LENB); 

long long a[N], adds[B], sets[B], pre[N], suf[N]; 
int bs[N], stls[LG + 1][N], strs[LG + 1][N], stk[B]; 

int n; 

// 构建区间 [l, r]
inline void build (int l, int r) {
	int top = 0; 
	pre[l] = a[l]; 
	for (int i = l; i <= r; i++) {
		if (i > l) pre[i] = max(pre[i - 1], a[i]); 
		while (top && a[stk[top - 1]] < a[i]) top--; 
		stls[0][i] = top ? stk[top - 1] : 0; 
		stk[top++] = i; 
	}
	top = 0; 
	suf[r] = a[r]; 
	for (int i = r; i >= l; i--) {
		if (i < r) suf[i] = max(suf[i + 1], a[i]); 
		while (top && a[stk[top - 1]] < a[i]) top--; 
		strs[0][i] = top ? stk[top - 1] : n + 1; 
		stk[top++] = i; 
	}
	for (int i = 1; i <= LG; i++) {
		for (int j = l; j <= r; j++) {
			stls[i][j] = stls[i - 1][stls[i - 1][j]]; 
			strs[i][j] = strs[i - 1][strs[i - 1][j]]; 
		}
	}
}

// 应用一个块的懒标记。如果没有懒标记返回 false，否则返回 true。
inline bool apply (int id) {
	long long num = sets[id], add = adds[id]; 
	if (!num && !add) return false; 
	adds[id] = sets[id] = 0; 
	int l = (id - 1) * LENB + 1, r = min(n, id * LENB); 
	if (num) for (int i = l; i <= r; i++) a[i] = num; 
	for (int i = l; i <= r; i++) a[i] += add; 
	return true; 
}

// 计算 x 在第 id 块内，应用懒标记后的真实值
#define calc(x, id) ((sets[id] ? sets[id] : x) + adds[id])

int main () {
	
	// freopen("std.in", "r", stdin); 
	// freopen("std.out", "w", stdout); 
	
	ios::sync_with_stdio(false); 
	cin.tie(nullptr); 
	
	int t; 
	readInt(t); 
	while (t--) {
		int m, op, l, r, x; 
		readInt(n, m); 
		for (int i = 1; i <= n; i++) {
			readInt(a[i]); 
			bs[i] = i > LENB ? bs[i - LENB] + 1 : 1; 
		}
		for (int i = 0; i <= LG; i++) {
			strs[i][n + 1] = n + 1; 
		}
		int tot = (n + LENB - 1) / LENB; 
		memset(adds, 0, tot + 1 << 3); 
		memset(sets, 0, tot + 1 << 3); 
		for (l = 1; l <= n; l += LENB) {
			build(l, min(l + LENB - 1, n)); 
		}
		while (m--) {
			readInt(op, l, r, x); 
			if (op == 1) {
				int bl = bs[l], br = bs[r], 
					blp = (bl - 1) * LENB + 1, brp = min(n, br * LENB); 
				bool flagl = blp != l, flagr = brp != r, flaglr = bl == br; 
                // 散块修改。判断的这一坨意思是，如果 l, r 在同一块并且 [l, r] 不是一个整块就只在第一个 if 处理，否则 l 所在块是散块就处理。
				if (flaglr && (flagl || flagr) || flagl) {
					apply(bl); 
					int lim = min(r, bl * LENB); 
					for (int i = l; i <= lim; i++) a[i] += x; 
					build(blp, min(n, bl * LENB)); bl++; 
				}
                // 如果 r 所在块是散块并且 l, r 不在同一块就处理
				if (!flaglr && flagr) {
					apply(br); 
					int lim = (br - 1) * LENB + 1; 
					for (int i = lim; i <= r; i++) a[i] += x; 
					build((br - 1) * LENB + 1, brp); br--; 
				}
				for (int i = bl; i <= br; i++) {
					adds[i] += x; 
				}
			} else if (op == 2) {
				int bl = bs[l], br = bs[r], 
					blp = (bl - 1) * LENB + 1, brp = min(n, br * LENB); 
				bool flagl = blp != l, flagr = brp != r, flaglr = bl == br; 
                // 同 op == 1
				if (flaglr && (flagl || flagr) || flagl) {
					apply(bl); 
					int lim = min(r, bl * LENB); 
					for (int i = l; i <= lim; i++) a[i] = x; 
					build(blp, min(n, bl * LENB)); bl++; 
				}
				if (!flaglr && flagr) {
					apply(br); 
					int lim = (br - 1) * LENB + 1; 
					for (int i = lim; i <= r; i++) a[i] = x; 
					build((br - 1) * LENB + 1, brp); br--; 
				}
				for (int i = bl; i <= br; i++) {
					adds[i] = 0; sets[i] = x; 
				}
			} else {
				int bx = bs[x], bl = bs[l], br = bs[r], bp; 
				if (apply(bx)) build((bx - 1) * LENB + 1, min(n, bx * LENB)); 
				int ans = l <= x && x <= r; // 单独算 y == x 的贡献
                // 往左跳
				long long val = a[x]; 
				if (l < x) {
                    // 找到第一个大于 a[x] 的位置
					int p = 0; 
					for (int i = bx; i; i--) {
						long long tmp = pre[min(x, i * LENB)]; 
						if (calc(tmp, i) > val) {
							int ll = (i - 1) * LENB + 1; 
							if (apply(i)) build(ll, min(n, i * LENB)); 
							for (int j = min(x - 1, i * LENB); j >= ll; j--) {
								if (a[j] > val) {
									val = a[j]; 
									p = j; 
									bp = i; 
									break; 
								}
							}
							if (p) break; 
						}
					}
					if (p <= r) ans += min(r, x - 1) - max(l, p) + 1; // 如果跳到 r 或 r 左边，[p, x-1] 就存在贡献
					else if (r + 1 < p) { // 如果 p 跳到 r+1 右边，[p+1, r-1] 中还要继续跳，这里因为不需要知道具体数量，直接取最大值即可
						int ll = r + 1, rr = p - 1, bl = bs[ll], br = bs[rr], 
							blp = (bl - 1) * LENB + 1, brp = min(n, br * LENB); 
						bool flagl = blp != ll, flagr = brp != rr, flaglr = bl == br; 
						if (flaglr && (flagl || flagr) || flagl) {
							int lim = min(rr, bl * LENB); 
							for (int i = ll; i <= lim; i++) {
								val = max(val, calc(a[i], bl)); 
							}
							bl++; 
						}
						if (!flaglr && flagr) {
							int lim = max(ll, (br - 1) * LENB + 1); 
							for (int i = lim; i <= rr; i++) {
								val = max(val, calc(a[i], br)); 
							}
							br--; 
						}
						for (int i = bl; i <= br; i++) {
							long long tmp = pre[min(n, i * LENB)]; 
							val = max(val, calc(tmp, i)); 
						}
					}
                    // 如果还有机会继续跳贡献答案就继续跳
					if (p > l) {
						for (int i = min(br, bp); i >= bl; i--) {
                            // [ll, rr] 表示这个块的实际计算区间
							int ll = max(l, (i - 1) * LENB + 1), 
								rr = min({r, p - 1, i * LENB}); 
							long long add = adds[i], tmp = sets[i] + adds[i]; 
                            // 被整块赋值了就直接判掉，整块都能贡献
							if (sets[i] && tmp >= val) {
								ans += rr - ll + 1; 
								p = min(n, i * LENB); 
								val = tmp; 
								bp = i; 
								continue; 
							} else if (sets[i]) continue; 
							if (ll > rr) continue; // 实际计算区间为空就 continue
                            // 能用二分就二分，否则暴力找
							if (rr == min(n, i * LENB)) {
								while (ll < rr) {
									int mid = ll + rr + 1 >> 1; 
									if (suf[mid] + add >= val) ll = mid; 
									else rr = mid - 1; 
								}
							} else {
								for (; rr >= ll && a[rr] + add < val; rr--); 
								if (rr < ll) continue; 
								ll = rr; 
							}
							tmp = a[ll] + add; 
							if (tmp >= val) {
								val = tmp; 
								p = ll; 
								ans++; 
							} else continue; 
							ll = max(l, (i - 1) * LENB + 1); 
							for (int j = LG; ~j; j--) {
								if (stls[j][p] >= ll) {
									ans += 1 << j; 
									p = stls[j][p]; 
									bp = i; 
								}
							}
							val = calc(a[p], i); 
						}
					}
				}
                // 往右跳。逻辑和往左跳相反，注释就不打了
				val = a[x]; 
				if (r > x) {
					int p = n + 1; 
					for (int i = bx; i <= tot; i++) {
						long long tmp = suf[max(x, (i - 1) * LENB + 1)]; 
						if (calc(tmp, i) > val) {
							int rr = min(n, i * LENB); 
							if (apply(i)) build((i - 1) * LENB + 1, rr); 
							for (int j = max(x + 1, (i - 1) * LENB + 1); j <= rr; j++) {
								if (a[j] > val) {
									val = a[j]; 
									p = j; 
									bp = i; 
									break; 
								}
							}
							if (p <= n) break; 
						}
					}
					if (p >= l) ans += min(r, p) - max(l, x + 1) + 1; 
					else if (p < l - 1) {
						int ll = p + 1, rr = l - 1, bl = bs[ll], br = bs[rr], 
							blp = (bl - 1) * LENB + 1, brp = min(n, br * LENB); 
						bool flagl = blp != ll, flagr = brp != rr, flaglr = bl == br; 
						if (flaglr && (flagl || flagr) || flagl) {
							int lim = min(rr, bl * LENB); 
							for (int i = ll; i <= lim; i++) {
								val = max(val, calc(a[i], bl)); 
							}
							bl++; 
						}
						if (!flaglr && flagr) {
							int lim = max(ll, (br - 1) * LENB + 1); 
							for (int i = lim; i <= rr; i++) {
								val = max(val, calc(a[i], br)); 
							}
							br--; 
						}
						for (int i = bl; i <= br; i++) {
							long long tmp = pre[min(n, i * LENB)]; 
							val = max(val, calc(tmp, i)); 
						}
					}
					if (p < r) {
						for (int i = max(bl, bp); i <= br; i++) {
							int ll = max({l, p + 1, (i - 1) * LENB + 1}), 
								rr = min(r, i * LENB); 
							long long add = adds[i], tmp = sets[i] + adds[i]; 
							if (sets[i] && tmp >= val) {
								ans += rr - ll + 1; 
								p = min(n, i * LENB); 
								val = tmp; 
								bp = i; 
								continue; 
							} else if (sets[i]) continue; 
							if (ll > rr) continue; 
							if (ll == (i - 1) * LENB + 1) {
								while (ll < rr) {
									int mid = ll + rr >> 1; 
									if (pre[mid] + add >= val) rr = mid; 
									else ll = mid + 1; 
								}
							} else {
								for (; ll <= rr && a[ll] + add < val; ll++); 
								if (ll > rr) continue; 
							}
							tmp = a[ll] + add; 
							if (tmp >= val) {
								val = tmp; 
								p = ll; 
								ans++; 
							} else continue; 
							rr = min(r, i * LENB); 
							for (int j = LG; ~j; j--) {
								if (strs[j][p] <= rr) {
									ans += 1 << j; 
									p = strs[j][p]; 
									bp = i; 
								}
							}
							val = calc(a[p], i); 
						}
					}
				}
				print(ans, '\n'); 
			}
		}
	}
	return 0; 
}

```

:::

---

### 额外的内容

多次询问 d 老师和 g 老师才调出来。

::::info[关于块长]

粗略分析一下，不保证严谨性。

主要复杂度其实都在构建 st 表。虽然二分和跳 st 表是 $\dfrac{n}{b}\log b$，但是这两个实际上一般都跑不满，所以希望块长尽量小一点。那么往 $\sqrt n$ 小了调。

当然实际复杂度不太好分析，最好随几个大数据本地测试一下。

目前我的实现块长取 $90$ 比较优秀。不过参考价值可能不大，如果你要实现的话，还是自己调一调。

::::

### 几个易错点

1. 该开 long long 的开 long long。不保证这种做法加 `#define int long long` 能卡过。
2. 多测清空
3. 计算块右端点时记得和 $n$ 取 $\min$。其他范围也要注意。
4. 散块暴力修改时不要重复算了，特别是区间端点在同一个块的情况。
5. $y=x$ 的情况单独判断，往左跳和往右跳都不要包含 $y=x$ 的情况，否则写得不好很可能会出问题。
6. 取整块的值时（例如一个块的前后缀最大值），记得如果有懒标记没有应用，要先应用。
7. 一定要保证当前在计算的区间非空（比如说被分割开的块的区间，可能是空），否则可能算错。
8. 应用完懒标记记得重构 st 表和前后缀最大值。
