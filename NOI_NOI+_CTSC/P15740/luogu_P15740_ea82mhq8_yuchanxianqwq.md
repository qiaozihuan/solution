## 问候

记 $\max_{i = 1} ^t p_i = \operatorname {premxm} (t)$，$\min_{i = t} ^k p_i = \operatorname {sufmnm_k} (t)$ 并 $\min_{i = t} ^n p_i = \operatorname {sufmnm_n} (t)$。

## 析

有序排列与补全之排列所含有的元素是一致的。因此有

$\sum p_i = \sum i$ 即 $\sum p_i - i = 0$。

然而

$$\sum p_i - i\\ = \sum_{p_i > i} p_i - i + \sum_{p_i < i} p_i - i + \sum_{p_i = i} p_i - i\\ = 0$$

末一项为 0，故

$$|\sum_{p_i > i} p_i - i| = |\sum_{p_i < i} p_i - i|$$

绝对值符号内和式里每一项均同号，于是可以通过调整符号，拆之。

$$\sum_{p_i > i} p_i - i = \sum_{p_i < i} i - p_i$$

然后可以发现 $\frac{1}{2} \sum_{i=1}^{N} |p_i - i|$ 的两倍就等于 $\sum_{p_i > i} p_i - i + \sum_{p_i < i} i - p_i$，即 $2\sum_{p_i < i} i - p_i$。

于是 $\frac{1}{2} \sum_{i=1}^{N} |p_i - i| = \sum_{p_i < i} i - p_i$。

考虑如何对逆序对进行优雅地描述。于是我们拟将比 $p_i$ 大的元素放到 $i$ 之前。这样的元素一共有 $n - p_i$ 个，刨去把后面放满的 $n - i$ 个，还有 $p_i - i$ 个必须放到 $i$ 前。于是逆序对数恒不小于 Bob 的估价。

考虑如何取等。其实证明对此有大帮助，就是对于即将放的位置 $i$ ，要么让它成为 $\operatorname {premxm} (i)$，否则便为 $\operatorname {sufmnm_n} (i)$。

计数先不说吧，先来判无解。即存在位置 $i \in \Z \land 1 \le i \le k \land p_i \neq \operatorname {premxm} (i) \land p_i \neq \operatorname {sufmnm_k} (i)$，就~~喂掉~~无解了。

于是考虑数形结合。

一个点从 $(k ,\operatorname {premxm} (k))$ 走到 $(n ,n)$ 以此的规则。

1、让新来的数成为 $\operatorname {premxm} (i)$，若最大值提升了 $dt$，则 $y$ 坐标增加 $dt$。

2、让新来的数成为 $\operatorname {sufmnm_n} (i)$，若最大值提升了 $dt$，则 $y$ 坐标增加 $dt$。

3、每以上两条法则移动，$x$ 坐标均增加 $1$。

4、任意时刻此点不应被直线 $y = x - 1$ 穿过或在其下方。

考虑容斥。答案为：为所欲为，最终走到终点的方案数减去犯禁一次后，为所欲为，最终走到终点的方案数。

第一项简单不表。第二项考虑对称。$(k ,\operatorname {premxm} (k))$ 的对应点为 $(\operatorname {premxm} (k) + 1 ,k - 1)$。由是到终点必过 $y = x - 1$。合乎题意。

## 码

::::success[Code.]

```cpp
#include<bits/stdc++.h>
#define int long long
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 400005
#define endl "\n"
#define nullptr 0
#define mod 998244353ll
#define I ios::sync_with_stdio (nullptr);
#define AK cin.tie (nullptr);
#define CSP cout.tie (nullptr);


using namespace std;


int ksm (int d ,int z)
{
    if (z < 0)
        return ksm (d ,z + mod - 1);
    if (z == 0)
        return 1;
    if (z == 1)
        return d;
    int t = ksm (d ,(z >> 1));
    if (z & 1)
        return t * t % mod * d % mod;
    return t * t % mod;
}


int f (int x)
{
    if (x == 1)
        return 1;
    else
        return ksm (x ,x - 2);
}


int n ,k ,a[maxn] ,pre_mxm[maxn] ,suf_mnm[maxn];


int fac[maxn] ,facny[maxn];


void init (int k)
{
	fac[0] = 1;
	for (int i = 1 ;i <= k ;i ++)
		fac[i] = fac[i - 1] * i % mod;
	facny[k] = ksm (fac[k] ,- 1);
	for (int i = k - 1 ;~ i ;i --)
		facny[i] = facny[i + 1] * (i + 1) % mod;
	return ;
}


int C (int a ,int b)
{
    if (a < 0 || b < 0 || a < b)
        return 0;
    return fac[a] * facny[b] % mod * facny[a - b] % mod;
}


signed main()
{
	I AK CSP

    init (400000);

    cin >> n >> k;
    for (int i = 1 ;i <= k ;i ++)
        cin >> a[i];
    
    pre_mxm[1] = a[1] ,suf_mnm[k] = k;
    for (int i = 2 ;i <= k ;i ++)
        pre_mxm[i] = max (pre_mxm[i - 1] ,a[i]) ,suf_mnm[k - i + 1] = min (suf_mnm[k - i + 2] ,a[k - i + 1]);
    for (int i = 2 ;i < k ;i ++)
        if (pre_mxm[i - 1] > a[i] && a[i] > suf_mnm[i + 1])
        {
            cout << 0 << endl;
            return 0;
        }

    cout << (C (2 * n - k - pre_mxm[k] ,n - pre_mxm[k]) - C (2 * n - k - pre_mxm[k] ,n - pre_mxm[k] - 1) + mod) % mod << endl;
        
	return !!!!! ("ShZhao" && "SHzhao");
}
//Code by Lyyq.
//wage.
```


::::
