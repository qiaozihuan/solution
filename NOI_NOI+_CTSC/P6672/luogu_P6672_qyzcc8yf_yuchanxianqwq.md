## 析

### 转化

首先我们可以发现答案只和 $n$ 与 $m$ 有关系的。分布是无伤大雅的呀。

考虑证明。

令在一种排列中 $a$ **触发** $b$，表示在该排列中抽到其中的第 $a$ 张特殊牌，可导致抽到第 $b$ 张特殊牌。

令在一种排列中 $a$ **恰能触发** $b$，表示在该排列中抽到其中的第 $a$ 张特殊牌，可导致抽到第 $b$ 张特殊牌。在使用第 $b$ 张特殊牌前，玩家不能以任何形式使用特殊牌而抽牌。

讨论。

::::info[甲：$a$ 触发 $b$ 且交换后 $b$ 触发 $a$]
考虑把 $a$ 移一张增量给 $b$。

交换后的 $b$ 原可以触发 $a$，移动增量后 $b$ 抽牌更多，因此必可以触发 $a$。

然而 $a$ 并不一定能触发 $b$，不能的情况是 $a$ 原来恰能触发 $b$。
::::

::::info[乙：$a$ 触发 $b$ 然交换后 $b$ 不触发 $a$]
考虑把 $b$ 移一张增量给 $a$。

这一定不会改变结果。

提前增量只能让不可能变为可能，延迟增量只能让可能变为不可能。
::::

::::info[丙：$a$ 不触发 $b$ 然交换后 $b$ 触发 $a$]
考虑把 $a$ 移一张增量给 $b$。

这一定不会改变结果。

提前增量只能让不可能变为可能，延迟增量只能让可能变为不可能。
::::

::::info[丁：$a$ 不触发 $b$ 且交换后 $b$ 不触发 $a$]
考虑把 $b$ 移一张增量给 $a$。

交换后的 $b$ 原不可以触发 $a$，移动增量后 $b$ 抽牌更少，因此必不可以触发 $a$。

然而 $a$ 可能能触发 $b$，能的情况是 $a$ 加上 $1$ 增量后恰能触发 $b$。
::::

> 然而 $a$ 并不一定能触发 $b$，不能的情况是 $a$ 原来恰能触发 $b$。

> 然而 $a$ 可能能触发 $b$，能的情况是 $a$ 加上 $1$ 增量后恰能触发 $b$。

我们发现了差异！

::::success[图解]

![](https://cdn.luogu.com.cn/upload/image_hosting/1ifkaekj.png)

::::

其实是可以一一对应的。

然后甲乙丙丁四种讨论的移动增量方式，加上甲丁的对称移动方式，可以造出任意一种特殊牌增量集合。

### 解决

考虑 $n$ 张特殊牌中有 $n - 1$ 张增量为 $1$（我们称其为小牌），另一张增量为 $m - n + 1$（我们称其为大牌）。

率先考虑普通牌，显然不能放在大牌前面，不然你就抽不到大牌了。前面的小牌必须连续直到大牌出现才能实现抽复抽，直至触发大牌。

于是全排所有普通牌，方案数 $(m - n) !$，全排小牌，方案数 $(n - 1) !$。然后考虑将 $(n - 1)$ 张小牌插进大牌和普通牌组成的 $(m - n + 2)$ 个缝隙里，方案数 $\binom {m} {n - 1}$。

乘一起就是：

$$
\binom {m} {n - 1} (m - n) ! (n - 1) !\\
= \frac {m !} {(n - 1) ! (m - n + 1) !} (m - n) ! (n - 1) !\\
= \frac {m !} {m - n + 1}
$$

得。

## 码

::::info[Code.]
```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 4000005
#define endl "\n"
#define nullptr 0
#define mod 998244353ll
#define I ios::sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int fac[maxn] ,facny[maxn];


int ksm (int d ,int z)
{
    if (z < 0)
        return ksm (d ,mod + z - 1);
	if (z == 0)	return 1;
	if (z == 1)	return d;
	int t = ksm (d ,(z >> 1));
	if (z & 1)	return ((t * t) % mod * d) % mod;
	return (t * t) % mod;
}


void init (int k)
{
	fac[0] = 1;
	for (int i = 1 ;i <= k ;i ++)
		fac[i] = (fac[i - 1] * i) % mod;
    facny[k] = ksm (fac[k] ,mod - 2);
	for (int i = k - 1 ;i >= 0 ;i --)
		facny[i] = facny[i + 1] * (i + 1) % mod;
}


int n ,m ,w[maxn];


signed main()
{
	I AK CSP

    init (4000000);

    cin >> n;
    for (int i = 1 ;i <= n ;i ++)
        cin >> w[i] ,m += w[i];

    cout << fac[m] * ksm (m - n + 1 ,- 1) % mod << endl;
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.
```

::::
