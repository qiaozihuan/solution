### 一、题目大意

给定 $n$ 个非负整数 $A_1,A_2,\dots,A_n$，可以重复选择下标，按顺序拼接成一个十进制串，要求：

- 拼接结果不能有前导零（长度为 $1$ 时允许 $A_i=0$，结果为 `"0"`）；
- 拼接得到的整数 $X < k$；
- 求不同下标数组的数量，对 $998244353$ 取模。

考虑 dfs，但朴素 dfs 是指数级的，所以需要剪枝和记忆化。

### 二、思路

考虑从左到右拼接数字。假设当前已经拼接出的字符串为 $S$，长度为 $L$。我们只关心最终拼接结果是否小于 $k$，因此可以维护 $S$ 与 $k$ 的前 $L$ 位的大小关系：

- 若 $S < k[0,L)$，记为 $cm = 0$；
- 若 $S = k[0,L)$，记为 $cm = 1$；
- 若 $S > k[0,L)$，记为 $cm = 2$。

其中 $k[0,L)$ 表示 $k$ 的前 $L$ 个字符组成的字符串。

所以：

- 当 $cm = 0$ 时，只要总长度不超过 $|k|$，最终结果一定小于 $k$；
- 当 $cm = 1$ 时，$S$ 与 $k$，后续需要继续比较；
- 当 $cm = 2$ 时，最终结果长度一定小于 $k$。

按以上递归。

### 三、状态转移

设去重后的候选字符串为 $b_1, b_2, \dots, b_m$，每个字符串 $b_i$ 在原数组中出现了 $c_i$ 次，在转移时要注意乘以它的出现次数 $c_i$。

对于状态 $(L, cm)$，我们遍历所有 $b_i$，设其长度为 $sz$。若 $L + sz > |k|$，则拼接后长度超过 $k$，一定不合法。由于 $b$ 已按长度升序排序，一旦出现 $L + sz > |k|$，后面的字符串长度只会更大，可以直接跳出循环。

对于每个满足的 $b_i$，计算拼接后的新状态 $nc$：

- 若 $cm = 0$，则 $nc = 0$；
- 若 $cm = 2$，则 $nc = 2$；
- 若 $cm = 1$，则需要比较 $k$ 从位置 $L$ 开始、长度为 $sz$ 的子串与 $b_i$ 的大小：
  - 若 $k[L, L+sz) < b_i$，则 $nc = 2$；
  - 若 $k[L, L+sz) = b_i$，则 $nc = 1$；
  - 若 $k[L, L+sz) > b_i$，则 $nc = 0$。

判断是否合法：

- 若 $L + sz < |k|$，当前长度小于 $k$，一定合法；
- 若 $L + sz = |k|$，只有当 $nc = 0$ 时当前结果才合法。

若当前拼接结果合法，则它自身构成 $c_i$ 个方案。同时，如果 $L + sz < |k|$，还可以继续往后拼接，因此计算 $\text{dfs}(L+sz, nc)$，得到方案数 $sub$。总贡献为 $c_i \times (1 + sub)$（$+1$ 是因为包含自身）。

**注意取模和首位不能为零**。

以上，复杂度为 $O(|k| \times \sum|A_i|)$，其中 $\sum|A_i| \le |k| \times 2000 = 1001 \times 2000$，最多为 $2\times10^6$，完全可过。

### 代码

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
#define endl '\n'
#define int long long
using namespace std;
using namespace __gnu_pbds;
constexpr int N = 2e3 + 10;
constexpr int MOD = 998244353;
constexpr int K = 10010;
int q(char c) { return c - 48; }
int n, m;
string k;
string a[N], b[N];
int c[N];
int vis[K][3];
bool q(const string& x, const string& y) {
	if (x.size() != y.size()) return x.size() < y.size();
	return x < y;
}
bool cmp(const string& x, const string& y) {
	if (x.size() != y.size()) return x.size() < y.size();
	return x < y;
}
void solve1() {}
int dfs(int L, int cm) {
	if (L >= (int)k.size()) return 0;
	if (vis[L][cm] != -1) return vis[L][cm];
	int res = 0;
	for (int i = 1; i <= m; i++) {
		int sz = b[i].size();
		if (L + sz > (int)k.size()) break;
		if (L == 0 && b[i] == "0") {
			if (q("0", k)) res = (res + c[i]) % MOD;
			continue;
		}
		int nc;
		if (cm == 0)
			nc = 0;
		else if (cm == 2)
			nc = 2;
		else {
			int t = k.compare(L, sz, b[i]);
			if (t < 0)
				nc = 2;
			else if (t == 0)
				nc = 1;
			else
				nc = 0;
		}
		if (L + sz < (int)k.size() || nc == 0) {
			int sub = dfs(L + sz, nc);
			res = (res + c[i] * ((1 + sub) % MOD)) % MOD;
		}
	}
	vis[L][cm] = res;
	return res;
}
void solve() {
	memset(vis, -1, sizeof vis);
	sort(a + 1, a + 1 + n, cmp);
	m = 0;
	for (int i = 1; i <= n; i++) {
		if (m && b[m] == a[i])
			c[m]++;
		else
			b[++m] = a[i], c[m] = 1;
	}
	cout << dfs(0, 1) % MOD << endl;
}
signed main() {
	//  freopen(".in", "r", stdin);
	//  freopen(".out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k;
	for (int i = 1; i <= n; i++) cin >> a[i];
	solve();
	return 0;
}
```

:::info[Deepseek v4.1 添加注释版本]
```cpp
#include <bits/stdc++.h>				  // 包含常用标准库
#include <ext/pb_ds/assoc_container.hpp>  // pb_ds 头文件，本题未使用
#include <ext/pb_ds/tree_policy.hpp>	  // pb_ds 头文件，本题未使用
#define endl '\n'	   // 定义换行符为 '\n'，加快输出
#define int long long  // 将 int 宏定义为 long long，方便大数运算
using namespace std;   // 使用标准命名空间
using namespace __gnu_pbds;		// 使用 pb_ds 命名空间
constexpr int N = 2e3 + 10;		// 最大 n 为 2000，数组大小
constexpr int MOD = 998244353;	// 取模常数
constexpr int K = 10010;  // k 的最大长度约 10001，数组开 10010 足够
int q(char c) { return c - 48; }  // 字符转数字，'0' -> 0
int n, m;			// n 为输入个数，m 为去重后不同字符串个数
string k;			// 上限 k，用字符串存储
string a[N], b[N];	// a 存原始输入，b 存排序去重后的字符串
int c[N];			// c[i] 表示 b[i] 在原数组中出现的次数
int vis[K][3];	// 记忆化数组，vis[L][cm] 记录状态 (L, cm) 的答案，-1 表示未计算
bool q(const string& x, const string& y) {	// 大数比较函数，x < y 返回 true
	if (x.size() != y.size()) return x.size() < y.size();  // 先比长度
	return x < y;  // 长度相同比字典序
}
bool cmp(const string& x, const string& y) {			   // 排序比较函数
	if (x.size() != y.size()) return x.size() < y.size();  // 按长度升序
	return x < y;  // 长度相同按字典序升序
}
void solve1() {	 // 备用函数，本题未使用
}
int dfs(int L,
		int cm) {  // 记忆化搜索，L 为当前拼接长度，cm 为与 k 前缀比较结果
	if (L >= (int)k.size())
		return 0;  // 长度已达到或超过 k，不可能再小于 k，返回 0
	if (vis[L][cm] != -1) return vis[L][cm];  // 如果该状态已计算，直接返回
	int res = 0;							  // 当前状态的方案数
	for (int i = 1; i <= m; i++) {	// 遍历所有去重后的字符串
		int sz = b[i].size();		// 当前字符串长度
		if (L + sz > (int)k.size())
			break;	// 拼接后长度超过 k，后面的更长，直接退出循环
		if (L == 0 && b[i] == "0") {  // 首位为 0 的特殊情况：只能作为单项
			if (q("0", k))
				res = (res + c[i]) % MOD;  // 如果 "0" < k，则贡献 c[i] 个方案
			continue;  // 不能继续递归，否则会产生前导零
		}
		int nc;	 // 新的比较状态
		if (cm == 0)
			nc = 0;	 // 之前已小于 k 前缀，拼接后仍小于
		else if (cm == 2)
			nc = 2;	 // 之前已大于 k 前缀，拼接后仍大于
		else {		 // cm == 1，需要比较 k 从 L 开始的子串与 b[i]
			int t = k.compare(L, sz, b[i]);	 // 比较 k[L, L+sz) 与 b[i]
			if (t < 0)
				nc = 2;	 // k 子串 < b[i]，则新串大于 k 前缀
			else if (t == 0)
				nc = 1;	 // 相等
			else
				nc = 0;	 // k 子串 > b[i]，则新串小于 k 前缀
		}
		if (L + sz < (int)k.size() || nc == 0) {  // 判断当前拼接结果是否合法
			int sub = dfs(L + sz, nc);			  // 递归计算后续方案数
			res = (res + c[i] * ((1 + sub) % MOD)) %
				  MOD;	// 当前串本身算 1 个方案，加上后续方案，乘以出现次数
		}
	}
	vis[L][cm] = res;  // 记忆化
	return res;		   // 返回当前状态方案数
}
void solve() {					  // 处理每组数据的函数
	memset(vis, -1, sizeof vis);  // 初始化记忆化数组为 -1
	sort(a + 1, a + 1 + n, cmp);  // 将输入字符串按长度升序、字典序升序排序
	m = 0;						  // 去重后字符串个数
	for (int i = 1; i <= n; i++) {	// 遍历排序后的数组
		if (m && b[m] == a[i])
			c[m]++;	 // 如果与上一个去重字符串相同，计数加一
		else
			b[++m] = a[i], c[m] = 1;  // 否则新开一个，计数为 1
	}
	cout << dfs(0, 1) % MOD
		 << endl;  // 从长度 0、比较状态 1（相等）开始搜索，输出答案
}
signed main() {	 // 主函数，signed 对应 #define int long long
				 //  freopen(".in", "r", stdin); // 调试用，重定向输入
	//  freopen(".out", "w", stdout); // 调试用，重定向输出
	ios::sync_with_stdio(false);  // 关闭同步，加速 cin/cout
	cin.tie(0);					  // 解除 cin 与 cout 的绑定
	cout.tie(0);				  // 解除 cout 的绑定
	cin >> n >> k;				  // 读入 n 和 k
	for (int i = 1; i <= n; i++)  // 读入 n 个 A_i
		cin >> a[i];
	solve();   // 调用求解函数
	return 0;  // 程序结束
}
```
:::

:::warning[AIGC 使用说明]
仅限于代码添加注释
:::
