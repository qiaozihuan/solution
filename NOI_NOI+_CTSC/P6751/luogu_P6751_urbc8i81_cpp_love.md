# 题解：P6751 \[IOI 2019] 视觉程序

本文若有纰漏或不妥的地方，请各位指出，我会尽量及时更改。

本文由[洛谷题解格式化工具](https://tj.imken.dev "洛谷题解格式化工具")格式化。

---

题目大意就不写了吧，题面讲的很清楚了。

## 1. 解法

~~（这题看似很难，实则一点也不简单，真的不太好想）~~

### 1.1 思路

既然要检测两个黑点之间的距离是否为 $K$，那就直接算出来吧（

把两个黑点的行坐标设为 $r_1$ 和 $r_2$，且保证 $r_2 \geq r_1$。

我们先算两个黑点的所在行的距离差（即题目中的 $r_2 - r_1$），列的距离差同理。

先说做法：

1. 计算每一行的所有元素的异或和。
2. 对上一步的结果序列再做一遍前缀异或和。
3. 把上一步的结果序列的所有值累加起来，就得到了两个黑点的所在行的距离差。

:::success[大概解释]
我们分类讨论。

#### 1.1.1 如果两个黑点在同一行内

那么第一、二步的结果序列中所有的值都是 $0$。
所以累加一定也是 $0$，正确。

---

#### 1.1.2 如果两个黑点在同一行内

可以发现，第一步的序列中的第 $i$ 个值为 $1$ 当且仅当 $i = r_1$ 或 $i = r_2$。

那么第二步的序列中的第 $i$ 个值为 $1$ 当且仅当 $r_1 \leq i \lt r_2$。

那么最终答案自然就是 $r_2 - r_1$ 了。
:::

---

### 1.2 实现细节

我们要解决的问题是如何表示一个整数和如何让其与 $K$ 比较。

#### 1.2.1 如何表示整数

了解计算机原理的我们马上就想到用多个 bit 表示一个整数。

我们要累加的整数 $x$ 的取值范围是 $0 \leq x \leq H + W- 2$，所以 $x$ 最大为 $200 + 200 - 2 = 398$，不超过 9 个 bit，那么就用 9 个 bit 来表示。

我们还要实现一个整数加一个 bit 的操作。~~（玩过图灵完备的应该都会吧）~~

那么我们就模拟竖式加法，循环处理每一位：将当前位与前一位的进位异或得到计算后当前位的结果，将原始的当前位与前一位的进位进行与运算得到这一位的进位。至于第一位，可以把要加的那个 bit 视为前一位的进位简化操作。

#### 1.2.2 如何让整数与 $K$ 比较

我们知道 $K$ 的值，那么就可以把 $K$ 的每一位也表示出来，与这个整数逐位比较：如果 $K$ 的这一位是 $0$，要让结果为真就要让这一位取非为真；如果 $K$ 的这一位是 $1$，要让结果为真就要让这一位本身为真。然后把这些结果进行与运算得到比较结果。

---

### 1.3 正确性

粗略估计，指令数一定小于等于 $20H + 20W + 10$，读入数一定小于等于 $2HW + 38H + 38W + 18$，肯定在范围内。

那么，祝大家愉快 AC！

## 2. AC 代码展示

:::success[in C++]
**禁止直接复制！**

```cpp line-numbers
#ifndef ENABLE_DEBUG
#define NDEBUG
#endif
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using uint = unsigned int;
using ll = long long;
using ull = unsigned long long;
using i128 = __int128_t;
using ui128 = __uint128_t;
#define amin(x, y) x = min(x, y)
#define amax(x, y) x = max(x, y)

int add_not(int n);
int add_and(std::vector<int> Ns);
int add_or(std::vector<int> Ns);
int add_xor(std::vector<int> Ns);

// 正整数，用 9 个 bit 表示。
struct uinteger {
	std::vector<int> bits; // 当前所有位的值的位置（可能不满 9 个 bit）。
};

// 用于将 bit 位置的值加到 itg 中。
void plus_bit(uinteger &itg, int bit) {
	if (itg.bits.size() < 9) {
		int over = bit; // 进位的位置。
		for (int &cbit : itg.bits) {
			int tmp = add_and({cbit, over}); 
			cbit = add_xor({cbit, over});
			over = tmp;
		}
		// 当前位数还没满 9，可能会进位，保险起见把进位加上。
		itg.bits.push_back(over);
		return;
	}
	int over = bit; // 进位的位置。
	for (int i = 0; i < 8; ++i) {
		int &cbit = itg.bits[i];
		int tmp = add_and({cbit, over}); 
		cbit = add_xor({cbit, over});
		over = tmp;
	}
	// 位数满 9 了一定不会进位，就不用处理进位了。
	int &cbit = itg.bits[8];
	cbit = add_xor({cbit, over});
}

// 用于比较 itg 和 val 是否相等，最后加的门的结果就是是否相等。
void compare_integer(const uinteger &itg, int val) {
	// 采用逐位比较然后统一 and。

	vector<int> ans; // 存储逐位比较的结果。
	ans.reserve(itg.bits.size());
	for (int bit : itg.bits) {
		if (val & 1) {
			ans.push_back(bit);
		} else {
			ans.push_back(add_not(bit));
		}
		val >>= 1;
	}
	// 保证 val 在范围内，所以应该不用判断 val 是不是不空。
	assert(val == 0);
	add_and(std::move(ans));
}

void construct_network(int H, int W, int K) {
	vector<int> rows; // 每行的异或和。
	rows.reserve(H);
	for (int i = 0; i < H; ++i) {
		vector<int> currow; // 装当前行的所有下标。
		currow.reserve(W);
		for (int j = 0; j < W; ++j) {
			currow.push_back(i * W + j);
		}
		rows.push_back(add_xor(std::move(currow)));
	}

	vector<int> cols; // 每列的异或和。
	cols.reserve(W);
	for (int j = 0; j < W; ++j) {
		vector<int> curcol; // 装当前列的所有下标。
		curcol.reserve(H);
		for (int i = 0; i < H; ++i) {
			curcol.push_back(i * W + j);
		}
		cols.push_back(add_xor(std::move(curcol)));
	}

	uinteger itg; // 最终存储两点直接的距离。
	itg.bits.push_back(rows[0]);
	int rowxor = rows[0]; // rows 的前缀异或和。
	for (int i = 1; i < H; ++i) { // rows[0] 已经计算过了，从 1 开始。
		rowxor = add_xor({rowxor, rows[i]});
		plus_bit(itg, rowxor);
	}

	plus_bit(itg, cols[0]);
	int colxor = cols[0]; // cols 的前缀异或和。
	for (int i = 1; i < W; ++i) { // cols[0] 已经计算过了，从 1 开始。
		colxor = add_xor({colxor, cols[i]});
		plus_bit(itg, colxor);
	}

	// 将距离与 K 比较，得到答案。
	compare_integer(itg, K);
}
```
:::
