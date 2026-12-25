听完巨佬的讲解后，感觉如果了解排序网络，这题最大难点在高维前缀和（？

## 思路
对于任意一个序列 $a$，我们关心的只是它里面元素之间的大小关系，而不是具体的值。所以，我们先考虑经过离散化之后的序列 $a'$，则其值域为 $[1,k]$，其中 $1\le k\le n$。

枚举一个阈值 $t$，将 $a'$ 中所有小于等于 $t$ 的元素变成 $0$，大于 $t$ 的变成 $1$。设新序列为 $b$，即：

$$
b_i=
\begin{cases}
0,a'_i\le t\\
1,a'_i>t
\end{cases}
$$

根据排序网络的知识，如果无论 $t$ 取何值，经过 $m$ 次操作后，形成的新序列 $b$ 都可以被排成有序的，那么 $a'$ 可以被排成有序的， $a$ 自然也可以被排成有序的。

#### 证明
实际上，$b$ 序列反应的是 $a'$ 序列相对于 $t$ 的大小关系。如果 $b$ 序列有序，则意味着在 $a'$ 序列中，所有小于等于 $t$ 的数都在大于 $t$ 的数的左边。

如果对于任意 $t$，都能满足所有小于等于 $t$ 的数都在大于 $t$ 的数左边的话，那么这个序列显然是有序的。也可以反证：假设存在 $i<j$ 但 $a'_i>a'_j$，则当 $t=a'_j$ 时，$a'_j\le t,a'_i>t$，然而 $a'_j$ 在 $a'_i$ 右边，与假设矛盾，故原命题得证。

于是，我们的求解步骤就明确了：先求出所有可以被 $m$ 次操作排成有序的 0-1 序列；然后求出对于任意 $t$，其对应 $b$ 序列都可以被排序的序列 $a'$；最后求出所有 $a'$ 对应的序列 $a$ 的数量。

### 0-1 序列
这个简单，直接暴力枚举所有 0-1 序列，然后暴力进行 $m$ 次操作，最后统计哪些是有序的就行了。由于不同形态的 0-1 序列只有 $2^n$ 个，故此部分时间复杂度为 $O(m2^n)$。


```cpp
void solve1(){
	for(int x = 0; x < (1 << n); x ++){
		for(int i = 0; i < n; i ++) a[i] = (x >> i) & 1;
		for(int i = 1; i <= m; i ++) if(a[ps[i]] > a[qs[i]]) swap(a[ps[i]], a[qs[i]]);
		tag[x] = 1;
		for(int i = 1; i < n; i ++) tag[x] = tag[x] & (a[i] >= a[i - 1]);
	}
}
```

### 0-1 序列 --> 离散化序列
这是最麻烦的一步。当然也不是特别麻烦。设 $dp_{i,j}$ 表示 $t=i$ 时 $b$ 序列状压为 $j$，且对于任意 $t\le i$，其对应的 $b$ 序列都可以被排成有序，满足以上条件的 $a'$ 序列的数量。有如下转移式：

$$
dp_{i,j}=
\begin{cases}
0,j\not\in S\\
\sum_{k}dp_{i-1,k},j\in S
\end{cases}
$$

其中，$S$ 表示可以被排成有序的 0-1 序列的压缩状态的集合，$k$ 表示 $j$ 的二进制表示的一个真子集。注意，因为 $a'$ 是离散化后的序列，所以元素的值域是连续的，一旦 $t$ 变化，则 $b$ 一定也要变化，故 $k$ 不能等于 $j$。

若直接枚举子集，总体复杂度复杂度是 $O(n3^n)$，根本撑不住。考虑使用高维前缀和，将每个二进制位视为一维，分别对每一维作前缀和处理，这样最后得到的就是某个状态的子集了。具体可以见代码。

高维前缀和预处理复杂度 $O(n2^n)$，故总体复杂度 $O(n^22^n)$。


```cpp
void solve2(){
	dp[0][0] = 1;
	for(int i = 1; i <= n; i ++){
		for(int j = 0; j < (1 << n); j ++) s[i - 1][j] = dp[i - 1][j];
		for(int k = 0; k < n; k ++){
			for(int l = 0; l < (1 << n - 1); l ++){
				int j0 = (l & (1 << k) - 1) | ((l >> k) << k + 1);
				s[i - 1][j0 | (1 << k)] = (s[i - 1][j0] + s[i - 1][j0 | (1 << k)]) % p;
			}
		}
		for(int j = 0; j < (1 << n); j ++) if(tag[j]) dp[i][j] = (s[i - 1][j] + p - dp[i - 1][j]) % p;
	}
}
```


### 离散化序列 --> 原序列

这也是非常简单的一步。我们知道，对于值域为 $[1,k]$ 的 $a'$，共有 $dp_{k,2^n-1}$ 种。我们可以将其中的每个元素 $i$，对应映射到某个值 $v_i$ 上，满足 $1\le v_1<v_2<\dots<v_k\le V$。这样，每一组 $\{v_i\}$，都构建了一个从 $a'$ 到 $a$ 的双射。由排列组合知识知，这样的 $\{v_i\}$ 有 $\binom{V}{k}$ 种。

所以，最终答案为：

$$\sum_{k=1}^n\binom{V}{k}dp_{k,2^n-1}$$

这部分计算时间为 $O(n^2)$，可以忽略。


```cpp
ll solve3(){
	ll ans = 0;
	for(int i = 1; i <= n; i ++){
		ll C1 = 1, C2 = 1;
		for(ll j = 1; j <= i; j ++) C1 = C1 * (v - j + 1) % p, C2 = C2 * j % p;
		ans = (ans + C1 * qpow(C2, p - 2) % p * dp[i][(1 << n) - 1] % p) % p;
	}
	return ans;
}
```


于是，总体时间复杂度 $O((n^2+m)2^n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 20, maxm = 505, maxv = (1 << 18) + 5, p = 1e9 + 7;

int n, m;
ll v;
int ps[maxm], qs[maxm], a[maxn], tag[maxv];
ll dp[maxn][maxv], s[maxn][maxv];
void solve1(){
	for(int x = 0; x < (1 << n); x ++){
		for(int i = 0; i < n; i ++) a[i] = (x >> i) & 1;
		for(int i = 1; i <= m; i ++) if(a[ps[i]] > a[qs[i]]) swap(a[ps[i]], a[qs[i]]);
		tag[x] = 1;
		for(int i = 1; i < n; i ++) tag[x] = tag[x] & (a[i] >= a[i - 1]);
	}
}
void solve2(){
	dp[0][0] = 1;
	for(int i = 1; i <= n; i ++){
		for(int j = 0; j < (1 << n); j ++) s[i - 1][j] = dp[i - 1][j];
		for(int k = 0; k < n; k ++){
			for(int l = 0; l < (1 << n - 1); l ++){
				int j0 = (l & (1 << k) - 1) | ((l >> k) << k + 1);
				s[i - 1][j0 | (1 << k)] = (s[i - 1][j0] + s[i - 1][j0 | (1 << k)]) % p;
			}
		}
		for(int j = 0; j < (1 << n); j ++) if(tag[j]) dp[i][j] = (s[i - 1][j] + p - dp[i - 1][j]) % p;
	}
}
ll qpow(ll a, ll x){
	ll res = 1;
	while(x){
		if(x & 1) res = res * a % p;
		a = a * a % p;
		x >>= 1;
	}
	return res;
}
ll solve3(){
	ll ans = 0;
	for(int i = 1; i <= n; i ++){
		ll C1 = 1, C2 = 1;
		for(ll j = 1; j <= i; j ++) C1 = C1 * (v - j + 1) % p, C2 = C2 * j % p;
		ans = (ans + C1 * qpow(C2, p - 2) % p * dp[i][(1 << n) - 1] % p) % p;
	}
	return ans;
}

int main(){
	scanf("%d %lld %d", &n, &v, &m);
	for(int i = 1; i <= m; i ++){
		scanf("%d %d", &ps[i], &qs[i]);
		ps[i] --, qs[i] --;
	}
	solve1();
	solve2();
	printf("%lld\n", solve3());
	return 0;
}
```
