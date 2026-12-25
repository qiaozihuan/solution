# [P6173 [USACO16FEB] Circular Barn P](https://www.luogu.com.cn/problem/P6173)

## 题意
有一个环形谷仓，由 $n$ 个房间组成，每个房间有一定数量的奶牛。  
需要在其中选择 $k$ 个房间作为出口（打开门），每个房间的奶牛会沿着顺时针方向走到最近的出口。  
求所有奶牛行走距离之和的最小值。
## 分析

### 破环成链

由于在环上，先考虑把长度为 $n$ 的环转为长度为 $2n$ 的链，枚举链的端点再分别求解。

### 链上 DP

在链上，设计 DP。  
定义 $\operatorname{val}(l, r)$ 为仅打开谷仓 $l$ 时，目的地为 $l$ 到 $r$ 之间的奶牛产生的距离和。

需要通过预处理前缀和，$O(1)$ 求出 $\operatorname{val}(l, r)$。  
我们写出表达式并化简：

$$
\begin{aligned}
\operatorname{val}(l, r) &= \sum_{i=l}^{r} (i - l) r_i \\
&= \sum_{i=l}^{r} i r_i - l \sum_{i=l}^{r} r_i \\
&= \left(\sum_{i=1}^{r} i r_i - l \sum_{i=1}^{r} r_i\right) - \left(\sum_{i=1}^{l-1} i r_i - l \sum_{i=1}^{l-1} r_i\right)
\end{aligned}
$$

那么需要维护：

$$
s_i = \sum_{j=1}^{i} j r_j, \quad sr_i = \sum_{j=1}^{i} r_j
$$

则 $\operatorname{val}(l, r) = s_r - s_{l-1} - l(sr_r - sr_{l-1})$，可以 $O(1)$ 得到。

### DP 状态设计

记链的左右端点分别为 $L$ 和 $R$。用 $f_{i, t}$ 表示考虑了前 $i$ 个谷仓，开了 $t$ 个门的最小答案（下标 $i$ 在长度为 $2n$ 的链上）。  
状态数为 $O(nk)$，可以接受。

### 转移方程

枚举第 $t$ 个被打开的门的前一个谷仓 $j$：

$$
f_{i, t} = \min_{L-1 \le j < i} \left( f_{j, t-1} + \operatorname{val}(j+1, i) \right)
$$

特别地，$t = 1$ 时直接使用 $\operatorname{val}(L, i)$ 计算。

### 斜率优化

直接枚举的时间复杂度为 $O(n^2 k)$，外面再枚举链 $O(n)$ 次就变成 $O(n^3 k)$，需要优化。

展开转移方程：

$$
\begin{aligned}
f_{i, t} &= \min_{L-1 \le j < i} \left( f_{j, t-1} + s_i - s_j - (j+1)(sr_i - sr_j) \right) \\
&= \min_{L-1 \le j < i} \left( f_{j, t-1} + s_i - s_j - j \cdot sr_i + j \cdot sr_j - sr_i + sr_j \right)
\end{aligned}
$$

去掉 $\min$，将只与 $j$ 有关的项移到一边：

$$
f_{j, t-1} - s_j + j \cdot sr_j + sr_j = sr_i \cdot j + sr_i - s_i + f_{i, t}
$$

令：

$$
y(j, t-1) = f_{j, t-1} - s_j + j \cdot sr_j + sr_j, \quad x(j) = j
$$

则等式为：

$$
y(j, t-1) = sr_i \cdot x(j) + (sr_i - s_i + f_{i, t})
$$

要求最小值，维护下凸壳。由于斜率 $sr_i$ 与横坐标 $j$ 单调递增，可以使用单调队列维护。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)

const int N = 1005, M = 10;
const ll INF = 0x3f3f3f3f3f3f3f3fLL;

int n, k;
int r[N << 1];
// 破环成链后的奶牛数量
ll sr[N << 1], s[N << 1];
// sr: 前缀和, s: 加权前缀和
ll f[N << 1][M];
int q[N << 1], ql, qr;
// 手写单调队列

// 计算 y 值，用于斜率优化
inline ll y(int i, int j){
	return f[i][j] + sr[i] * (i + 1) - s[i];
}

void solve(int l, int r){
	// 初始化 t = 1 的情况
	rep(i, l, r){
		f[i][1] = s[i] - s[l - 1] - (sr[i] - sr[l - 1]) * l;
	}

	// 转移 t = 2 到 k
	rep(t, 2, k){
		ql = qr = l;
		rep(i, l, r) q[i] = 0;
		q[ql] = l - 1;
		// 初始决策点

		rep(i, l, r){
			// 弹出队首不优的点
			while (ql < qr && (y(q[ql + 1], t - 1) - y(q[ql], t - 1)) <= (q[ql + 1] - q[ql]) * sr[i]){
				ql++;
			}

			int j = q[ql];
			f[i][t] = f[j][t - 1] + s[i] - s[j] - (sr[i] - sr[j]) * (j + 1);

			// 维护凸壳，弹出队尾不优的点
			while (ql < qr && (y(q[qr], t - 1) - y(q[qr - 1], t - 1)) * (i - q[qr]) >= (y(i, t - 1) - y(q[qr], t - 1)) * (q[qr] - q[qr - 1])){
				qr--;
			}
			q[++qr] = i;
		}
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

	cin >> n >> k;
	rep(i, 1, n){
		cin >> r[i];
		r[i + n] = r[i];
		// 破环成链
	}

	// 预处理前缀和
	rep(i, 1, n << 1){
		sr[i] = sr[i - 1] + r[i];
		s[i] = s[i - 1] + 1LL * i * r[i];
	}

	ll ans = INF;
	rep(i, 1, n){
		solve(i, i + n - 1);
		ans = min(ans, f[i + n - 1][k]);
	}
	cout << ans <<  '\n';

	return 0;
}
```

## 注意事项

- 比较斜率时使用交叉相乘，避免使用 `double` 防止精度问题
- 相乘时注意转为 `long long` 防止溢出
