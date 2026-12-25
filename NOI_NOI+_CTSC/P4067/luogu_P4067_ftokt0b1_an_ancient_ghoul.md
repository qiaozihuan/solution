# [SDOI2016] 储能表题解

万机之神护佑我等！

## 题目描述

有一个 $n$ 行 $m$ 列的表格，行从 $0$ 到 $n-1$ 编号，列从 $0$ 到 $m-1$  编号。每个格子都储存着能量。最初，第 $i$ 行第 $j$ 列的格子储存着 $(i \oplus j)$ 点能量。所以，$k$ 个时间单位后，整个表格储存的总能量是

$$\sum_{i=0}^{n-1} \sum_{j=0}^{m-1} \max ((i  \oplus j)-k,0) \bmod{p} $$

计算这个值。

## Analysis

考虑 $ T = 5000 $，$ n \leq 10 ^ {18}  $，$ m \leq 10 ^ {18}  $，$ k \leq 10 ^ {18}  $，$ p \leq 10 ^ 9 $ 直接暴力 $\Theta(n)$  或者 $\Theta(\sqrt{n})$ 或者 $\Theta(\sqrt[3]{n})$ 是绝对不行的。

如此之大的数据，当然是要 $\Theta(\log_2{n})$ 啦！  
数位 dp：考虑对于每一位 $u$ 都有以 $f[u][higher\_n][higher\_m][lower\_k]$ 为是否卡住 $n$ 和 $m$ 的上界，贴着 $k$ 的下界的方案数。  
以 $b[u][higher\_n][higher\_m][lower\_k]$ 为对应的结果之和，从高到低递，从低到高归，最后统计最高位的结果。  
提前预处理出各位存好，dp 时直接枚举。  
答案即是 $f[1][1][1][1]-b[1][1][1][1]\bmod k$。

## Code
```cpp

#define _CRT_SECURE_NO_WARNINGS
#include<stdio.h>
#include<math.h>
#include<iostream>
#include<stack>
#include<map>
#include<list>
#include<unordered_map>
#include<vector>
#include<queue>
#include<deque>
#include <cstring>
#include <algorithm>
#include<set>
#include <cstdio>

//#include<bits/stdc++.h>
#define int long long
#define reg regisetr
#define maxn 75
using namespace std;
int t, n, m, k, p, hoschet;
//b为是否卡上界的异或和，f为方案数 
//[位数][卡n的上界][卡m的上界][卡k的下界] 
int b[maxn][2][2][2], f[maxn][2][2][2];
bool wm[maxn], wn[maxn], wk[maxn];
void dp(reg int u, reg bool higher_n, reg bool higher_m, reg bool lower_k)
{
	// 当前位数,是否卡n的上界,是否卡m的上界,是否卡k的下界
	//卡上界：指最大的n/m前u位和当前状态一样
	if (f[u][higher_n][higher_m][lower_k]) return;//减脂
	if (u > hoschet)
	{
		b[u][higher_n][higher_m][lower_k] = 0;
		f[u][higher_n][higher_m][lower_k] = 1;
		return;
	}
	reg int vb, vf, rn = (higher_n ? wn[u] : 1ll), rm = (higher_m ? wm[u] : 1ll), kw = wk[u];
	//卡到上界，就按照计算的上界取，没卡到就随意0/1
	for (reg int i = 0; i <= rn; i++)for (reg int j = 0; j <= rm; j++)
	{
		if (lower_k && ((i ^ j) < kw))continue;
		dp(u + 1, higher_n && (i == rn), higher_m && (j == rm), lower_k && ((i ^ j) == kw));
		vf = f[u + 1][higher_n && (i == rn)][higher_m && (j == rm)][lower_k && ((i ^ j) == kw)] % p;
		vb = b[u + 1][higher_n && (i == rn)][higher_m && (j == rm)][lower_k && ((i ^ j) == kw)] % p;
		f[u][higher_n][higher_m][lower_k] = (f[u][higher_n][higher_m][lower_k] + vf) % p;
		b[u][higher_n][higher_m][lower_k] = (b[u][higher_n][higher_m][lower_k] + ((i ^ j) << (hoschet - u)) % p * vf % p + vb) % p;
	}
}
signed main()
{
	ios_base::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> t;
	while (t--)
	{
		cin >> n >> m >> k >> p;
		n--, m--;
		memset(wn, 0, sizeof wn);
		memset(wm, 0, sizeof wm);
		memset(wk, 0, sizeof wk);
		memset(f, 0, sizeof f);
		memset(b, 0, sizeof b);
		hoschet = max((int)log2(n), max((int)log2(m), (int)log2(k))) + 1;
		for (reg int i = 1; i <= hoschet; i++) //从高到低倒着来
		{//
			wn[i] = (n & (1ll << (hoschet - i)));
			wm[i] = (m & (1ll << (hoschet - i)));
			wk[i] = (k & (1ll << (hoschet - i)));
		}
		//cout << "hoschet: " << hoschet << endl;
		dp(1, 1, 1, 1);
		cout << ((b[1][1][1][1] % p - k % p * f[1][1][1][1] % p) % p + p) % p << endl;
	}
	return 0;
}
//*/
```
