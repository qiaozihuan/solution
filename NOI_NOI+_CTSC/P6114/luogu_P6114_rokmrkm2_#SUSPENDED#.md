我似乎是在不知道模板的情况下推出来的？写了一个巨型代码通过了本题才去学的板子。



---

Solution：

我们做如下定义：

> $s_1s_2\cdots s_k$ 表示将字符串 $s_1,s_2,\cdots s_k$ 按序拼接成一个字符串。
> 
> $\text{Suffix}(S)$：$S$ 的后缀，即从某个位置 $i$ 开始到整个串 $S$ 末尾结束的一个特殊子串。
>
> $\text{Lyndon}$ 串：本身字典序严格小于所有 $\text{Suffix}(S)$ 的字典序的字符串 $S$。
>
> $\text{Lyndon}$ 分解：将字符串 $S$ 写成若干个字典序单调递减排序的 $\text{Lyndon}$ 串拼接的形式。形式化地讲，即 $S=S_1S_2 \cdots s_k$，$S_1 \geq S_2 \geq \cdots \geq s_k$。
>
> 近似 $\text{Lyndon}$ 串：可以分解成若干个相同的 $\text{Lyndon}$ 串拼接再接上一个该 $\text{Lyndon}$ 串的前缀的字符串。形式化地讲，即 $S=ss\cdots s_p$，其中 $s$ 是一个 $\text{Lyndon}$ 串，$s_p$ 是 $s$ 的前缀。因为前缀可以为空，所以一个 $\text{Lyndon}$ 串也是近似 $\text{Lyndon}$ 串。

首先我们容易知道，对于任意的字符串 $S$，$S$ 的 $\text{Lyndon}$ 分解一定存在且唯一。

接下来我们介绍一种可以在线性时间内求出某个串的 $\text{Lyndon}$ 分解的算法。

## Duval 算法

Duval 算法实际上是一个贪心思想。

在 Duval 算法中，要分解的串 $S$ 会呈现分成三个部分 $S_1,S_2,S_3$ 的状态。其中 $S_1$ 是一个已经记录过 $\text{Lyndon}$ 分解的 $\text{Lyndon}$ 串，$S_2$ 是一个 近似 $\text{Lyndon}$ 串，$S_3$ 是待处理串。

每一次，我们都尝试将 $S_3$ 的首字符添加到 $S_2$ 的末尾。如果 $S_2$ 不再是 $\text{Lyndon}$ 串，那么我们就将 $S_2$ 截出一部分前缀接在 $S_1$ 末尾。因为 $S_2$ 是 近似 $\text{Lyndon}$ 串，所以截出的前缀是一个对原来的串的 $\text{Lyndon}$ 分解段。

可以发现这样做一定是正确的。

那我们只需要维护三个指针 $i,j,k$，分别指向 $S_2$ 的首字符、$S_3$ 的首字符、$S_2$ 我们当前正在考虑的字符（即 $j$ 在 $S_2$ 上一个循环节对应的字符）。

为了尝试将 $s_j$ 添加到 $S_2$，只需要比较 $s_j$ 和 $s_k$：

- 若 $s_j=s_k$，则可以将 $s_j$ 添加到 $S_2$ 的末尾，因为不会影响 $S_2$ 的近似 $\text{Lyndon}$ 性。于是只需要让 $j,k$ 自增即可。
- 若 $s_j>s_k$，则 $S_2s_j$ 成为了一个 $\text{Lyndon}$ 串。于是将 $j$ 自增，$k$ 指向 $S_2$ 的首字符，这样 $S_2$ 就可以成为一个循环次数为 $1$ 的新 $\text{Lyndon}$ 串。
- 若 $s_j<s_k$，则 $S_2s_j$ 就不是一个近似 $\text{Lyndon}$ 串了。那么就要把 $S_2$ 分解出它的一个长度为 $j-k$（即循环节）的 $\text{Lyndon}$ 子串。于是 $S_2$ 变为分解完剩下的部分，并继续循环直到循环节被截完。

于是我们成功地找出了 $S$ 的 $\text{Lyndon}$ 分解。因为 $i$ 一直在增加，所以外层循环的次数不超过 $n$；而第二层内层循环作用是记录 $\text{Lyndon}$ 分解的方案，故其也是 $O(n)$ 的。同时，剩余的串长度和一定小于 $n$，所以内层循环仍然最多是 $O(n)$ 次。故总时间复杂度是 $O(n)$ 的。

代码实现非常短小精悍。

---


Main code：


```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5e6 + 5;
int n;
char s[N];
int main() {
	scanf("%s", s + 1);
	n = strlen(s + 1);
	int ans = 0;
	for(int i = 1; i <= n; ) {
		int j = i, k = i + 1;
		while(k <= n && s[j] <= s[k]) {
			j = (s[j] < s[k] ? i : j + 1);
			k++;
		}
		while(i <= j) ans ^= (i + k - j - 1), i += (k - j);
	}
	printf("%d\n", ans);
	return 0;
} 
```
