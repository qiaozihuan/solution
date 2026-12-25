## 题目描述
给定一个长度为 $ n $ 的数组 $ a $（下标从 $ 1 $ 开始），支持以下修改操作共 $ q $ 次：

* 给定 `l r k`，将 $ a $ 的第 $ l $ 个到第 $ r $ 个元素组成的连续子序列选中并删除，并整体插入到未被选中的第 $ k $ 个元素之后（$ k=0 $ 为插入到数组开头）。操作参数保证：$ 1 \le l\bm{\color{red}\colorbox{yellow}{<}}\color{black}r \le |a| $，$ 0 \le k \le |a|-r+l-1 $，$ |a| $ 为操作前 $ a $ 数组的长度。

对于 $ T $ 组输入数据，他使用了一个众所周知的数据结构很快地给出了最终的 $ a $ 序列，但是他发现他丢失了 $ q $ 和操作流程序列。

你的任务是：给定长度为 $ n $ 的初始的 $ a $ 序列，和长度为 $ m $ 的操作完成后的 $ a $ 序列，还原出 $ q $ 的值和符合题目操作限制约定的操作流程序列，**你只需要给出任意一组正确的解即可**。注意每个测试点都有 $ q $ 的限制范围，若无解或不存在 $ q_{max} $ 次数范围内的解（即 $ 0 \le q \le q_{max} $ 的解），输出 `-1`。

## 简明题意
定义一次操作：在 $a$ 中选择一段**长度大于 $1$** 的区间移动位置。
eg. $1~2~3~[4~5~6]~7\to1~[4~5~6]~2~3~7$

求从序列 $a$ 变到序列 $b$ 的一种操作方法（操作次数有限制）

## 初步考虑
先考虑边界或无解情况：\
$①$ 当 $n\not=m$ 时，必然无解，证明极其显然

$②$ 当 $a$ 集合元素和 $b$ 集合元素不同时，必然无解，证明极其显然

$③$ 当 $n=m=2$ 时，如果 $a_1=b_1,a_2=b_2$ 时显然为 $0$，当 $a_1=b_2,a_2=b_1$ 时无解（由于长度大于 $1$，不能把 $a_1,a_2$ 分开）

$④$ 当 $n=m=3$ 时，如果 $(a_1,a_2,a_3)=(b_1,b_2,b_3)$ 则答案为 $0$；\
如果 $(a_3,a_1,a_2)=(b_1,b_2,b_3)$ 时，则把 $[a_1,a_2]$ 放到结尾，即输出 `1\n1 2 1\n`；\
如果 $(a_2,a_3,a_1)=(b_3,b_1,b_2)$ 时，则把$[a_2,a_3]$ 放到开头，即输出 `1\n2 3 0\n`; 

$⑤$ 于是可以证明，不满足 $①②③④$ 时，都可以在规定次数内完成

## 构造
【前提准备】我们先考虑把所有全部变成 $a$ 为一个 $1\sim n$ 的排列，$b$ 为 $1\sim n$ 本身；对于有重序列，我们可以通过将第二次出现 $+eps$ （类似）的方式区分开来，于是在进行一步映射，就可以了

【主要思想】每次想办法复原前面元素

【举例】 $[4~3~2]~1\to1~[4~3]~2\to[1~2~4]~3\to3~[1~2]~4\to1~2~3~4$

【具体构造】枚举 $i~(1\le i\le n-2)$ 表示 $1\sim (i-1)$ 已经到最初始位置了，现在的目标是将 $i$ 元素归位

情况 $1$：$1~2~...~(i-1)~i~...$ 直接不用处理

情况 $2$：$1~2~...~(i-1)~x~i~...$ 那么将 $i+1\sim n$ 的位置全部移动到 $(i-1)$ 后面，即操作 `[i+1, n, i-1]`

情况 $3$：$1~2~...~(i-1)~x~...~y~i(...)$ （最后一个小括号的含义是：有可能 $i$ 为末尾元素），那么记录第 $i$ 个元素的位置 $pos$ ，于是将 $i\sim pos-1$ 的元素移到 $i$ 元素后面，即操作 $[i, pos-1, i]$

【特殊情况】这样最后可能存在 $1~2~3~...~(n-2)~n~(n-1)$ 的情况。此时就无法通过情况 $1,2,3$ 来完成，但注意到此时最多只会操作 $n-2$ 次（因为这时候只枚举 $i\in [1,n-2]$），\
那么此时可以使用操作小技巧：将 $1~n-1$ 位置元素全部放到最后，再将 $2~n-1$ 元素移到最前，就和前面【举例】中的最后两步一样：分别是 `[1,n-1,1][2,n-1,0]`

【综合分析】这个方法最多次数为 $(n-2)+2=n$ 次正好满足条件，维护很容易用 $O(n^2)$ 维护，已经可以拿到 $85pts$ 了

## 进一步优化
【核心思路】使用树状数组记录每个元素的**实际位置**，而定义**计算位置**用来表示元素之间的相对位置，可能存在一些点没有元素，用 $0$ 代替；使用**链表**维护当前元素链（删除头上已经排好序的元素）

具体的，对于情况 $2$：实际改变则是 **（对于链表）** 删除元素 $i$，将 $prev_i$ 放到尾部；**（对于实际位置）** 后面元素整体实际位置减一；**（对于计算位置）** 修改 $prev_i$ 的计算位置（最尾端）

对于情况 $3$：实际改变是 **（对于链表）** 删除元素 $i$；**（对于实际位置）** 原先 $i$ 前面的所有元素位置加一；**（对于计算位置）** 并没有什么影响...

于是由于要再链尾加入元素，所以维护**链尾元素**，需要修改时进行修改（很容易忘记，本人调了两个小时！！）

其中加黑体的就是我们着重考虑的内容：**链表，链尾元素，计算位置，实际位置**，每次操作后就考虑维护以上四个内容

具体的，定义 $loc[i]$ 是元素映射计算位置，$bit$（树状数组）是计算位置映射实际位置

然后就每次考虑这四个内容的维护即可

（个人认为本题**构造想法**和**代码难度**平分本题难度，**构造能力**和**码力**都必不可少）

## AC 代码
细节很多...有点长...
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define debug(x) cout << #x << " = " << x << endl
const int N = 3e5 + 7;
int n, m, M, T, h, nxt[N], pre[N], a[N], b[N], ctA[N], ctB[N], loc[N];
map<int, int> mp;
struct BIT {
	int tr[N];
	void init() { for (int i = 1; i <= M; ++i) tr[i] = 0; }
	void add(int x, int k = 1) { for (int i = x; i <= M; i += (i & -i)) tr[i] += k; }
	int sum(int x) { int res = 0; for (int i = x; i; i &= i - 1) res += tr[i]; return res; }
} bit;

struct Oper {
	int l, r, k;
};

vector<Oper> answ;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T >> h;
	while (T--) {
		bool noAns = 0;
		cin >> n >> m; M = 2 * n;
		bit.init(); answ.clear(); mp.clear();
		for (int i = 0; i < N; ++i)
			ctA[i] = ctB[i] = 0;
		for (int i = 0; i < N; ++i) 
			nxt[i] = pre[i] = loc[i] = 0;
		
		for (int i = 1; i <= n; ++i) cin >> a[i];
		for (int i = 1; i <= m; ++i) cin >> b[i];
		
		if (n != m) {
			cout << "-1" << endl;
			continue;
		}
		if (n == 2) {
			if (a[1] == b[1] && a[2] == b[2])
				cout << 0 << endl;
			else cout << -1 << endl;
			continue;
		}
		if (n == 3) {
			if (a[1] == b[1] && a[2] == b[2] && a[3] == b[3]) cout << 0 << endl;
			else if (a[1] == b[2] && a[2] == b[3] && a[3] == b[1]) cout << "1\n1 2 1\n";
			else if (a[1] == b[3] && a[2] == b[1] && a[3] == b[2]) cout << "1\n2 3 0\n";
			else cout << -1 << endl;
			continue;
		}
		// 3 1 2
		for (int i = 1; i <= n; ++i) {
			int t = a[i] * (n + 1) + ctA[a[i]];
			++ctA[a[i]], a[i] = t;
		}
		for (int i = 1; i <= m; ++i) {
			int t = b[i] * (n + 1) + ctB[b[i]];
			++ctB[b[i]], b[i] = t, mp[t] = i;
		}
		
		for (int i = 1; i <= n; ++i) {
			if (mp[a[i]] == 0) { cout << -1 << endl; noAns = 1; break; }
			a[i] = mp[a[i]];
		}
		if (noAns) continue;
		
		for (int i = 1; i <= n; ++i) {
			if (i < n) nxt[a[i]] = a[i + 1];
			if (i > 1) pre[a[i]] = a[i - 1];
		}
		for (int i = 1; i <= n; ++i) loc[a[i]] = i;
		for (int i = 1; i <= n; ++i) bit.add(i, 1);
		
		int nw = n, lanw = a[n];
		for (int i = 1; i <= n - 2; ++i) {
			int p = bit.sum(loc[i]);
			if (p == i) continue;
			if (p == i + 1) {
				answ.push_back({p, n, p - 2});
				++nw, bit.add(1, -1);
				int tmp = n - bit.sum(nw);
				int pv = pre[i], nx = nxt[i];
				bit.add(nw, tmp);
				loc[pv] = nw, loc[i] = -1; 
				pre[nx] = 0, nxt[lanw] = pv;
				pre[pv] = lanw, nxt[pv] = 0; lanw = pv;
				pre[i] = nxt[i] = 0;
			} else {
				answ.push_back({i, p - 1, i});
				bit.add(1, 1);
				if (nxt[i]) {
					bit.add(loc[nxt[i]], -1);
					nxt[pre[i]] = nxt[i];
					pre[nxt[i]] = pre[i];
				} else {
					lanw = pre[lanw];
					nxt[pre[i]] = 0;
				}
				loc[i] = -1, pre[i] = nxt[i] = 0;
			}
		}
		if (loc[n - 1] > loc[n]) {
			answ.push_back({1, n - 1, 1});
			answ.push_back({2, n - 1, 0});
		}
		cout << answ.size() << endl;
		for (auto c : answ) cout << c.l << ' ' << c.r << ' ' << c.k << endl;
	}
}
```
