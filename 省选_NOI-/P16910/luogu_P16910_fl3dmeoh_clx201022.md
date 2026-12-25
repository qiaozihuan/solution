来点猎奇的。

## 思路

对每个操作做如下转化：

- 操作 1：放一个左括号，再放一个右括号。
- 操作 2：放一个左括号。
- 操作 3：放一个右括号。

对于每种方案，将 $a_i$ 从左到右依次分配给每个左括号，最后统计所有匹配成功的左括号的权值之和。

容易发现直接正序做会遇到一个问题：遇到一个左括号时，无法确定它最终是否会被匹配；但遇到右括号时，匹配关系是确定的。反过来想——考虑**倒序**枚举操作：倒着 DP，状态里记录“后面已经有多少个未匹配的右括号”，这样遇到左括号时就能立刻判断它是否会被匹配。

但倒序带来了另一个问题：无法确定左括号的权值。正序时，遇到第 $k$ 个左括号可以直接取 $a_k$；倒序时却不知道这个左括号是第几个。

数据范围允许 $\mathcal O(m^3)$，所以额外增设一维 $k$，**钦定前面（$1\sim i$）一共有多少个左括号**。

---

## 状态设计

设 $f_{i,j}$ 表示第 $i+1$ 个操作到第 $m$ 个操作中有 $j$ 个右括号未被匹配的**方案数**。

设 $g_{i,j,k}$ 表示：先钦定第 $1\sim i$ 个操作中共有 $k$ 个左括号，且第 $i+1\sim m$ 个操作中有 $j$ 个右括号未被匹配时，第 $i+1\sim m$ 个操作所有方案的**贡献总和**。

边界：

$$
f_{m,0}=1,\qquad g_{m,0,0\sim m}=0
$$

---

## 转移方程

对于第 $i$ 次操作，根据其可能的类型分别转移。

### 操作 1（弹出 A 队首放入 C）

相当于“左括号 + 右括号”，倒序处理时：

- 方案数：$f_{i,j}\to f_{i-1,j}$
- 贡献：$g_{i,j,k}+a_k\cdot f_{i,j}\to g_{i-1,j,k-1}$

### 操作 2（弹出 A 队首压入 B）

相当于“左括号”，倒序时它可能匹配后面一个未匹配的右括号：

- 方案数：$f_{i,j}\to f_{i-1,\max(0,j-1)}$
- 贡献：$g_{i,j,k}+a_k\cdot f_{i,j}\cdot[j\ne 0]\to g_{i-1,\max(0,j-1),k-1}$

### 操作 3（弹出 B 栈顶放入 C）

相当于“右括号”，倒序时直接增加一个未匹配的右括号：

- 方案数：$f_{i,j}\to f_{i-1,j+1}$
- 贡献：$g_{i,j,k}\to g_{i-1,j+1,k}$

---

## 一个隐蔽的错误

上面的转移看起来没问题，但写出来却过不了。原因出在**队列 $A$ 弹空之后**。

当 $k>n$ 时，说明前面钦定的左括号数量已经超过了 $a$ 的个数——也就是说，队列 $A$ 早就被弹空了，后面的操作 1 和操作 2 都应当被**忽略**，而不是继续消耗 $a$ 或匹配右括号。

最初的错误代码里，$k>n$ 时直接把 $a_k$ 当成 $0$ 来处理，这等价于“贡献为 0 但仍在消耗 $j$”，显然是错的。正确的做法是：$k>n$ 时，操作 1 和操作 2 不再消耗 $j$，也不再产生贡献。

---

## 正解

既然 $f$ 和 $g$ 现在都依赖 $k$，直接给 $f$ 也加上一维。用滚动数组优化空间。

:::success[哇多么好的代码呀！]

AI 润色似乎不支持折叠框。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef unsigned int ui;

const int maxn = 200, maxm = 2 * maxn;
const ull mod = 998244353;

int T, c;
int n, m;

ui o[maxm + 1];
ull a[maxn + 1];

template <class T1, class T2>
inline T1 &madd(T1 &x, T2 y) 
{
	x += y;
	if (x >= mod) x -= mod;
	return x;
}

ui f[2][maxm + 1][maxm + 1];
ui g[2][maxm + 1][maxm + 1]; 

void solve() 
{
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= m; i++) cin >> o[i];
	memset(f, 0, sizeof f);
	memset(g, 0, sizeof g);
	for (int k = 0; k <= m; k++) f[m & 1][0][k] = 1;
	for (int id = m; id >= 1; id--)
	{
        int i = id & 1, p = 1 - i;
        memset(f[p], 0, sizeof f[p]);
        memset(g[p], 0, sizeof f[p]);
		if (o[id] & 1)
		{
			for (int j = 0; j <= m - i; j++)
			{
				for (int k = 1; k <= m; k++)
				{
					madd(f[p][j][k - 1], f[i][j][k]);
					ull ak = (k <= n ? a[k] : 0) * f[i][j][k] % mod;
					madd(ak, g[i][j][k]);
					madd(g[p][j][k - 1], ak);
				}
			}
		} // 操作 1 
		if (o[id] & 2)
		{
			for (int j = 0; j <= m - i; j++)
			{
				for (int k = 1; k <= m; k++)
				{
					// 神秘空行，存在的意义就是为了让你疑惑（bushi）
					if (k <= n)
					{
						madd(f[p][max(0, j - 1)][k - 1], f[i][j][k]);
						ull ak = (j == 0 ? 0 : a[k] * f[i][j][k] % mod);
						madd(ak, g[i][j][k]);
						madd(g[p][max(0, j - 1)][k - 1], ak);
					}
					else
					{
						madd(f[p][j][k - 1], f[i][j][k]);
						ull ak = 0;
						madd(ak, g[i][j][k]);
						madd(g[p][j][k - 1], ak);
					}
				}
			}
		} // 操作 2
		if (o[id] & 4)
		{
			for (int j = 0; j <= m - i; j++)
			{
				for (int k = 0; k <= m; k++)
				{
					madd(f[p][j + 1][k], f[i][j][k]);
					madd(g[p][j + 1][k], g[i][j][k]);
				}
			}		   
		} // 操作 3
	}
	ui ans = 0;
	for (int j = 0; j <= m; j++) madd(ans, g[0][j][0]);
	cout << ans << '\n';
}

int main() 
{
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> T >> c;
	while (T--) solve();
	return 0;
}
```

:::

## 特别鸣谢

@[NegetiveEdgeWeight](luogu://user/1210193) 同志的辅助调试、@[shaun2000](luogu://user/351679) 同志给出的可能问题、@[Trent900](luogu://user/1145280) 同志的 LA 宣传。

以及 Deepseek 小姐三次锲而不舍的帮助我调试：

1. <https://chat.deepseek.com/a/chat/s/131ef133-9406-42c9-8c14-3f8302474149>
2. <https://chat.deepseek.com/a/chat/s/00cbe795-27d5-4951-8abf-9a3b5583a608>
3. <https://chat.deepseek.com/a/chat/s/f48430e3-e12d-4b82-9f4e-fc3ad35e7270>

期间她曾提出了正确做法的大致思想，但是被我给忽略了，导致调试时间超级加倍。（这段内容在润色后被删掉了，似乎是由于 Dpsk 小姐比较谦虚）

## 创作声明

本文遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议。

由某以水生哺乳动物为形象的赛博猫娘润色，[Solution Formatter](https://tj.imken.dev/#/) 检查并经过人工核查。

转载示例：

> ```py
> [原文](https://www.luogu.com.cn/article/fl3dmeoh)作者为 [clx201022](https://www.luogu.com.cn/user/552688)，转载人保证会遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议：以适当的方式署名，不以盈利为目的进行转载，并以相同方式共享。
> ```
