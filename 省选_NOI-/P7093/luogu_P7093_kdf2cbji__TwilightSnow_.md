一道非常鬼畜的动态规划题。

为方便表达，做出以下约定：

1. 我们称能够合并成一块的序列为答案序列。
2. $\operatorname{lowbit}(i)$ 表示 $i$ 在二进制下的最低位一的值。

首先，我们发现，合并一定是越合越大的，那么，一个答案序列肯定是先单调递增，再单调递减的。也就是说，答案序列 $a$ 必然满足：

1. $a_1 < a_2 < a_3 < \dots < a_i$
2. $a_i > a_{i+1}> \dots > a_{n-1} > a_n$

所以，我们约定 $a_1,a_2,\dots,a_i$ 为左堆，$a_{i+1},a_{i+2},\dots,a_n$ 为右堆（为啥要将最大的放在左堆，我以后会解释）。

同时，因为所有的数都可以被表示成 $2^p$ 的形式，所以，设左堆的和为 $SL$，右堆的和为 $SR$，那么这个序列的两端就是 $\operatorname{lowbit}(SL)$ 与 $\operatorname{lowbit}(SR)$。而变化只会发生在两端，所以，我们只需要记录两个数：

1. 总和 $SA$。
2. 右堆和 $SR$（因为 $SL=SA-SR$）。

这也是我们使用动态规划的核心思路。

由上文，我们还可以得出三个结论：

1. 若 $a_{n+1}$ 要插入序列 $a$ 的左堆，那么 $SL = 0$ 或者 $a_{n+1} \le \operatorname{lowbit}(SL)$。
2. 若 $a_{n+1}$ 要插入序列 $a$ 的右堆，那么 $SR = 0$ 或者 $a_{n + 1} \le \operatorname{lowbit}(SR)$。
3. 若 $SR + a_{n+1}$ 为 $2^p$ 并且大于左堆最大的那一块，那么将其移至左堆，清空右堆（这样，我们就最后就可以只计算左堆了，会方便很多，这也就是我将最大的那一个块放在左堆的原因）。

综上，令 $f_{i,s}$ 表示当处理到第 $i$ 个块，右堆和为 $s$ 时上一步的右堆的和，$C_{i,s}$ 表示当处理到第 $i$ 个块，右堆和为 $s$ 时第 $i$ 个块是去左堆还是去右堆，然后根据题意一步步模拟即可。

具体看代码吧！


```cpp
#include <bits/stdc++.h>

using namespace std;

#define int long long
#define VI vector<int>
#define PII pair<int, int>
#define up(i, s, t) for (int i = s; i <= t; i++)
#define dw(i, s, t) for (int i = s; i >= t; i--)

const int S = 1 << 13, N = 1e3;

int n;
int f[N + 1][S + 1], lp[S + 1], C[N + 1][S + 1]; 
// f[i][s] 处理完i，右堆重s时上一步右堆的重量/lp不超过i的最大2的幂/C记录路径 
// f[i][s] 这样设计是为了方便输出路径 

int LB(int x) { return x & -x; } // low_bit
void init() { up(i, 1, S) lp[i] = (LB(i) == i) ? i : lp[i - LB(i)]; }
void print(int i, int j) { if (i) print(i - 1, f[i][j]), putchar("lr"[C[i][j]]); }
// 向前找路径，一步步递归即可，这里的putchar("lr"[C[i][j]])就相当于s="lr",cout << s[C[i][j]]; 
void solve() {
	f[0][0] = 0;
	int sa = 0; // 总重 s_all 左堆重 sl 右堆重 sr 
	for (int i = 0, a; i < n && cin >> a; i++, sa += a) { // sa 在结束时别忘了加上 a 
		fill(f[i + 1], f[i + 1] + sa + a + 1, -1); // 全部设为不可达
		// 我这里的 DP 写的是扩散型，只不过我太蒟了，不会写收集型。 
		up(sr, 0, sa) if (f[i][sr] != -1) { // 可达，则用 f[i][sr] 向后转移
			int sl = sa - sr;
			if (sl == 0 || a <= LB(sl)) // 可以放左堆 
				f[i + 1][sr] = sr, C[i + 1][sr] = 0; // 放左堆右堆和自然不变，C记录一下 
			if (sr == 0 || a <= LB(sr)) { // 可以放右堆
				int nws = sr + a; // 新的和 
				// 若右堆重量可以合并成2^p且大于左堆的所有块，则一至左堆 
				// 这样，最后直接计算左堆重量即可 
				if (nws == LB(nws) && nws >= lp[sl]) nws = 0; // 特殊处理
				f[i + 1][nws] = sr, C[i + 1][nws] = 1;  // 放右堆和要加上 a，但注意特殊处理 
			}
		} 
	}
	// 根据设计，右堆必然要合并成一块然后转移左堆，否则无解
	// 同样的，若左堆无法表示成2的幂的形式，也无解 
	if (f[n][0] != -1 && sa == LB(sa)) print(n, 0), puts("");
	else puts("no");
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	int T;
	cin >> T, init();
	while (T-- && cin >> n) solve();
	return 0;
}
```
