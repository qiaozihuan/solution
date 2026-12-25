宝宝数数。

只考虑求出所有序列的权值，最后除以总方案数得到期望。经典地，对平方考虑组合意义，一个极长颜色段长度的平方等于在其中选择两个有序的可以相同的位置的方案数，那么一个序列的权值相当于求出满足 $\min(x,y)$ 到 $\max(x,y)$ 全部同色的下标对 $(x,y)$ 数目。简单转化变成求出序列的同色子区间数。

方便起见把区间改为成左闭右开 $[l_i,r_i)$。记前后缀积数组 $p_i=\prod_{j=1}^i (r_j-l_j),s_i=\prod_{j=i}^n (r_j-l_j).$

考虑枚举同色子区间 $[a,b]$，区间外面随便填，区间内要求同色，方案数是：
$$p_{a-1}s_{b+1}\max(0,\min_{i=a}^b r_i-\max_{i=a}^b l_i).$$

把 $\min r_i$ 和 $\max l_i$ 分开考虑。枚举右端点 $b$，用两个单调栈分别维护 $p_{a-1}\min_{i=a}^b r_i$ 和 $p_{a-1}\max_{i=a}^b l_i$。最后总贡献乘以 $s_{b-1}$。维护是 trivial 的。但是同色子区间必须得存在至少一种方案，即要求 $\min r_i > \max l_i$，于是把单调栈换成单调队列，维护一个指针 $p$ 表示最小的满足 $\min_{j=p}^b r_i > \max_{j=p}^b l_i$ 的下标。然后做完了。细节有点，场上调了半天。

时间复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 2e6 + 10;
const ull MOD = 998244353;
ull Qpow(ull x, ull k, ull P) {
	ull ret = 1, tmp = (x + P) % P;
	while (k) {
		if (k & 1) ret = ret * tmp % P;
		tmp = tmp * tmp % P; k >>= 1;
	} return ret;
}
int n, L[N], R[N];
int q1[N], q2[N], fr1, fr2, tl1, tl2;
ull suf[N], pre[N], sum[N];
int main() {
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n; ull Ans = 0;
	for (int i = 1; i <= n; i ++) cin >> L[i] >> R[i], R[i] ++;
	pre[0] = suf[n + 1] = 1;
	for (int i = 1; i <= n; i ++) 
		pre[i] = pre[i - 1] * (R[i] - L[i]) % MOD, 
		sum[i] = (sum[i - 1] + pre[i - 1]) % MOD;
	for (int i = n; i >= 1; i --) suf[i] = suf[i + 1] * (R[i] - L[i]) % MOD;
	q1[tl1 = fr1 = 1] = 1, q2[tl2 = fr2 = 1] = 1; 
	ull curr = R[1], curl = L[1];
	Ans = pre[n];
	for (int i = 2, lst = 1; i <= n; i ++) {
		while (tl1 >= fr1 && R[q1[tl1]] >= R[i])
			curr = (curr + MOD - R[q1[tl1]] 
				 * (sum[q1[tl1]] + MOD - sum[q1[tl1 - 1]]) % MOD) % MOD, 
			tl1 --;
		while (tl2 >= fr2 && L[q2[tl2]] <= L[i])
			curl = (curl + MOD - L[q2[tl2]] 
				 * (sum[q2[tl2]] + MOD - sum[q2[tl2 - 1]]) % MOD) % MOD, 
			tl2 --;
		curr = (curr + R[i] * (sum[i] + MOD - sum[q1[tl1]]) % MOD) % MOD;
		curl = (curl + L[i] * (sum[i] + MOD - sum[q2[tl2]]) % MOD) % MOD;
		q1[++ tl1] = i, q2[++ tl2] = i;
		while (tl1 >= fr1 && tl2 >= fr2 && L[q2[fr2]] >= R[q1[fr1]]) {
			if (q2[fr2] < q1[fr1]) {
				curr = (curr + MOD - R[q1[fr1]] 
					 * (sum[q2[fr2]] + MOD - sum[lst - 1]) % MOD) % MOD;
				curl = (curl + MOD - L[q2[fr2]] 
					 * (sum[q2[fr2]] + MOD - sum[lst - 1]) % MOD) % MOD;
				lst = q2[fr2 ++] + 1;
			} else {
				curr = (curr + MOD - R[q1[fr1]] 
					 * (sum[q1[fr1]] + MOD - sum[lst - 1]) % MOD) % MOD;
				curl = (curl + MOD - L[q2[fr2]] 
					 * (sum[q1[fr1]] + MOD - sum[lst - 1]) % MOD) % MOD;
				lst = q1[fr1 ++] + 1;
			}
		}
		q1[fr1 - 1] = q2[fr2 - 1] = lst - 1;
		Ans = (Ans + (curr + MOD - curl) * suf[i + 1] % MOD) % MOD;
	}
	cout << (Ans * 2 + MOD - pre[n] * n % MOD) % MOD 
			* Qpow(pre[n], MOD - 2, MOD) % MOD << "\n";
	return 0;
}
```
