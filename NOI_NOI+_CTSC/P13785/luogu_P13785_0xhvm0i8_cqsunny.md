> 本文提供一种 **全局状态池** 的做法，复杂度 $O(n)$，额外空间 $O(1)$。
> 
> 核心结论：**只需要同时保留 6 个状态**，且这是必要的（池子减到 5 会出错）。

反例：

```
1
13
2 1 3 2 1 3 1 2 3 1 2 3 1
```

---

## 题意

称一个序列不友好，当且仅当任意两个距离 $\le 2$ 的元素不同。给定 $a_1,\ldots,a_n$，求最长不友好子序列的长度。

## 思路

### 概述

本题的正确性归结为一条插入引理：

> 最优解中，每个元素（非首元素）的前驱值，只需要在该元素位置之前、按最后出现位置排序的最靠右 $3$ 个不同值里取。

由此可把精确 dp 的状态数压到常数：$3$ 个候选前驱值 × 每个值 $top-2$ = $6$。

本文用一个小常数状态池来实现它，和目前题解区的按值分组 / 线段树 / 预处理位置数组都不同。

---

### 引理 1（相邻去重）

一段连续相同值 $x,x,\ldots,x$ 在任何子序列里最多只能取 $1$ 个 $x$（很显然，否则选相邻两个 $x$ 相同不满足条件）。

因此把所有相邻相同值压成一个 $x$，答案不变。下文假设序列已去重，$a_i \neq a_{i+1}$。

---

### 思路 1（暴力 dp）

设 $f_{p, q}$ = 以倒数第二个为 $p$，最后一个为 $q$ 结尾的最长不友好子序列长度（$p \neq q$）。

处理到值 $x =a_i$ 时，转移为 $f_{q,x} = \max(2, \max_{p \notin \{q, x\}} f_{p, q} + 1)$。

答案 = $\max$ 所有 $f_{u,v}$（当然答案至少为 $1$）。

这个做法状态 $O(v^2)$（$v$ 为不同值个数），需要离散化。

---

### 优化途径

观察到 dp 做法状态 $v^2$，很没用前途，虽然可以使用数据结构优化。

又因为题目的限制比较松，往贪心上考虑应该更有前途。

作者最先尝试反悔，然而因为决策过于复杂最终放弃，而采取了保留前 $k$ 大的做法。

### 引理 2（插入引理）

存在一个最优解，其中每个非首元素的前驱值，都属于该元素在 $a$ 中的位置之前、最靠右的 $3$ 个不同值（排除该元素自身的值）。

::::info[证明]
设最优子序列 $S$ 中某元素在 $a$ 中位置为 $i$、值为 $x = a_i$，其前驱为 $a_j(j<i)$。

- **规范前驱**
  
  若存在 $j'$ 满足 $j<j'<i$ 且 $a_{j'}=a_j$，把 $a_j$ 换成 $a_{j'}$。
值序列不变、顺序不变，而不友好性只取决于值序列，故仍合法且长度相同。

  因此可假设每个选中元素，都是其值在该位置之前的最后一次出现。

---

- **反证**：

  假设前驱 $a_j$ 不在最靠右 $3$ 个不同值里，则存在 $3$ 个互不相同的值 $w_1, w_2, w_3$，其最后出现位置都严格位于 $(j,i)$ 中。

  把某个 $w_t$ 的最后出现（位置 $p_t, j < p_t < i$）插入到 $a_j$ 与 $a_i$ 之间。

  新元素 $w_t$ 只可能与距离 $\le 2$的元素冲突：
  
  - 左 $1$ 位 $a_j$（值 $y_0$）：因 $w_t$ 的最后出现在 $p_t>j$，而 $a_j$ 是其值 $y_0$ 的最后出现（由 (a)），故 $y_0 \neq w_t$。
  - 右 $1$ 位 $a_i = x$：候选已排除 $x$。
  - 左 $2$ 位（$a_j$ 的前驱，值 $y_1$）、右 $2$ 位（$a_i$ 的后继，值 $y_2$）：真正需要避开的只有 $\{y_1,y_2\}$。
  
  $\{y_1, y_2\}$ 至多 $2$ 个值，$3$ 个互不相同的 $w_t$ 中必有 $1$ 个 $\notin\{y_1, y_2\}$，插入后长度 $+1$，与 $S$ 最优矛盾。
  :::info[为什么是 $3$？]
  插入时最多与左 $2$ 位和右 $2$ 位两个值冲突，$3 - 2 = 1$，必有 $1$ 个候选能插入。所以 $3$ 足够。
  :::
::::

---

### 引理 3（每值 top-2）

固定最后值 $q$，转移中的内层 $\max_{p \notin \{q, x \}} f_{p, q}$ 只排除 $p = x$（一个值）。

因此对每个 $q$，只需维护 $f_{p, q}$ 的前 $2$ 大（按 $p$ 互不相同）。若最大值恰在 $p = x$ 用次大值，否则用最大值。

---

### 结论：状态上界 $3\times 2=6$

由引理 2，倒数第二 $q$ 只需枚举最靠右 $3$ 个不同值，由引理 3，每个 $q$ 只需保留 $top - 2$。

**同时需要维护的状态数 $= 3\times 2=6$**，每步转移 $O(1)$。

---

### 具体做法

用一个数组 `mx[6]` 滚动维护 $(u,v,L)$，表示存在长度为 $L$ 的不友好子序列，倒数第二个 $=u$，最后一个 $=v$，初始全部为 $0$。每次利用 `mx` 生成候选，排序选择前 $3$，相同 $u,v$ 的合并，不同 $u,v$ 尝试淘汰 `mx` 中最小。

---

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace rm{
	static const int maxsize = 1 << 18, maxsize2 = 1 << 16;
	static char inbuf[maxsize], outbuf[maxsize2], *p1 = inbuf, *p2 = inbuf, *p3 = outbuf;
	#define gc() ((p1 == p2) ? (p2 = (p1 = inbuf) + fread(inbuf, 1, maxsize, stdin), (p1 == p2) ? EOF : *p1 ++) : *p1 ++)
	#define pc(ch) ((p3 == outbuf + maxsize2) && (fwrite(outbuf, 1, maxsize2, stdout), p3 = outbuf), *p3 ++ = ch)
	#define flush() (fwrite(outbuf, 1, p3 - outbuf, stdout), p3 = outbuf)
	inline unsigned u_read(){
		char ch = gc(); unsigned x = 0;
		while(ch < 48 || ch > 57) ch = gc();
		while(ch >= 48 && ch <= 57) x = (x << 3) + (x << 1) + (ch ^ 48), ch = gc(); 
		return x;
	}
	inline void u_write(unsigned x){
		int stk[10], tp = 0;
		while(x) stk[tp ++] = x % 10, x /= 10; 
		if(!tp) pc(48);
		else while(tp --) pc(stk[tp] + 48);
	}
}
using namespace rm;
const unsigned N = 2e5 + 10;
unsigned T, n;
array<unsigned, N> a;
int main(){
	T = u_read();
	while(T --){
		n = u_read();
		unsigned cnt = 0, lst = 0;
		//1. 相邻去重（引理 1）
		for(unsigned i = 1; i <= n; ++ i){
			unsigned x = u_read();
			if(lst != x) a[++ cnt] = x, lst = x;
		}
		//2. 状态池：mx[j] = {倒数第二, 最后, 长度}，0 为哨兵
		//容量 6 = 3 个候选前驱值 × 每个值 top-2（见证明）
		array<unsigned, 3> mx[6];
		memset(mx, 0, sizeof(mx));
		for(unsigned i = 1; i <= cnt; ++ i){
			array<pair<unsigned, unsigned>, 6> t;
			//3. 生成候选：状态 (u,w,L)，若 v 与 u,w 都不同，可得 (w, v, L+1)
			for(unsigned j = 0; j < 6; ++ j){
				if(mx[j][0] != a[i] && mx[j][1] != a[i]) t[j] = {mx[j][2] + 1, mx[j][1]};
				else t[j] = {0, 0};
			}
			sort(t.begin(), t.end());
			//4. 只取最长的 3 个候选（对应“最靠右 3 个不同值”）
			for(unsigned k = 5; k >= 3; -- k){
				if(!t[k].first) break;
				int ps = 0;
				int u = mx[0][2];
				for(unsigned j = 0; j < 6; ++ j){
					//相同合并
					if(a[i] == mx[j][1] && t[k].second == mx[j][0]){
						mx[j][2] = max(mx[j][2], t[k].first);
						ps = -1;
						break;
					}
					if(mx[j][2] < u) u = mx[j][2], ps = j;
				}
				//淘汰最短的槽，放入新状态
				if(ps != -1){
					if(t[k].first > u) mx[ps][0] = t[k].second, mx[ps][1] = a[i], mx[ps][2] = t[k].first;
					else break;//当前的一定比后面的更大，如果更新不了最小的说明后面也不可能
				}
			}
		}
		unsigned maxn = 0;
		for(unsigned i = 0; i < 6; ++ i) maxn = max(maxn, mx[i][2]);
		u_write(maxn), pc('\n');
	}
	flush(); 
	return 0;
} 
```
::::

## 说明

本文章参考其他题解的理论并使用了 Arena.ai Agent Mode 辅助完成正确性证明，并进行结构的调整和润色。

话说 AI 为什么给引理取这么奇怪的名字。
