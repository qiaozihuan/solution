# 前言
传教这一块。

刷题时看见了这题，然而并不会斜率优化做法，想起来了机房某人的[这篇文章](https://www.luogu.com.cn/article/tyjrreil)，遂有感而发，学习了新科技。（貌似不新？）

应某人的邀请，写下来这篇题解，传播我们大拉吃教。

关于简化 LARSCH 算法的讲解，大家可以看其他文章，我这里简单带过，并讲一下自己的见解。

下文假设你已经学会了普通决策单调性优化（分治）与 wqs 二分。
# 正文
## 简化 LARSCH 算法
### 介绍
这是一种可以在 $O(n\log n)$ 时间复杂度内**半在线**实现求解决策单调性 dp 问题的算法。对比常规的算法，它可以处理**动态计算** $w(j,i)$ 的决策单调性 dp 问题。

考虑进行一些不一样的分治。

我们如果要求解区间 $(l,r]$ 的问题，我们需要在**求解之前**求出：

- 区间 $[1,l]$ 的最小最优决策点 $opt(i)$ 与最优值 $dp(i)$
- 只对区间 $[1,l]$ 向 $r$ 进行转移时的 $opt_l(r)$ 与 $dp_l(r)$

对于求解时，我们需要进行以下操作：

1. 对于所有决策 $i\in [opt(l),opt_l(r)]$，用 $i$ 更新 $opt_l(m)$ 与 $dp_l(m)$
2. 递归区间 $(l,m]$
3. 对于所有决策 $i\in (l,m]$，用 $i$ 更新 $opt_m(r)$ 与 $dp_m(r)$
4. 递归区间 $(m,r]$

当 $l=r$ 时退出（此时区间已经更新完毕）。

时间复杂度为 $T(n)=2T(\frac{n}{2})+O(n)$，为 $O(n\log n)$。
### 正确性~~证明~~口胡
显然，对于 $l+1=r$ 时，区间已经只有一个 $r$，无须更新。

对于一个区间，首先因为问题满足决策单调性，所以就有 $opt(l)<opt_l(m)<opt_l(r)$，所以操作 $1$ 会处理出 $opt_l(m)$ ，从而满足操作 $2$ 的条件。

于是我们就求出了 $(l,m]$ 的 $dp$ 值，再加上我们已经用 $[1,l]$ 更新了 $opt_l(r),dp_l(r)$，所以操作 $3$ 后就可以正确求出 $opt_m(r),dp_m(r)$，满足操作 $4$ 的条件。从而求出整个区间的 $dp$ 值。

### 代码实现
```cpp
int w(int i,int j)
{
	//求出 w(j,i) 的值 (i<=j)
}
void check(int i,int j)
{
	//用 i 决策更新 j
	if(w(i,j)<dp[j])
	{
		dp[j]=w(i,j);
		opt[j]=i;
	}
}
void getans(int l,int r)
{
	if(l+1==r)return;// 因为 l+1==r 时只有 r 一个值，不用更新；
	int m=(l+r)>>1;
	for(int i=opt[l];i<=opt[r];i++)check(i,m);
	getans(l,m);
	for(int i=l+1;i<=m;i++)check(i,r);
	getans(m,r);
}
void LARSCH()
{
	//清空 dp 与 opt 数组
	check(0,1),check(0,n);//见下文注意事项
	check(1,n);
	getans(1,n);
}
```
:::warning[注意事项]
对于最初始的区间 $(1,n]$，我们需要先进行一遍 `check(1,n)`，从而更新 $opt_1(n),dp_1(n)$。

对于 $0$ 号节点也会有贡献的情况（比如这道题），我们需要进行 `check(0,1),check(0,n)`。详情请见题解开头的文章。
:::
## 题解
终于可以讲题了。

首先，观察到这个式子可以化简。

下面用 $x$ 表示原数组，$sum$ 表示前缀和数组。

计算 $[l,r]$ 分成一段的值：
$$
\begin{align*}
&\frac{((\sum\limits_{i=l}^rx_i\times \bar{x})+\bar{x})^2}{\bar{x}^2} \\
&=\frac{(\bar{x}\times(\sum\limits_{i=l}^rx_i)+\bar{x})^2}{\bar{x}^2}\\
&=\frac{\bar{x}^2((\sum\limits_{i=l}^rx_i)+1)^2}{\bar{x}^2}\\
&=((\sum\limits_{i=l}^rx_i)+1)^2\\
&=(sum_r-sum_{l-1}+1)^2
\end{align*}
$$

我们猜测它是具有凸性的。

------
**~~证明~~口胡**：对于两个区间 $[l,m],[m+1,r]$，合并的值 $w_1=(sum_r-sum_{l-1}+1)^2$，分开的值 $w_2=(sum_r-sum_{m}+1)^2+(sum_m-sum_{l-1}+1)^2$，

$$\begin{align*}
w_2-w_1=&(sum_r-sum_{l-1}+1)^2-(sum_r-sum_{m}+1)^2+(sum_m-sum_{l-1}+1)^2\\

=
&(sum_r^2+sum_{m}^2+1+2sum_r+2sum_{m}-2sum_rsum_{m}\\
&+sum_m^2+sum_{l-1}^2+1+2sum_m+2sum_{l-1}-2sum_msum_{l-1})\\
&-(sum_r^2+sum_{l-1}^2+1+2sum_r+2sum_{l-1}-2sum_rsum_{l-1})\\
=&2sum_m^2+1+2sum_m+2sum_rsum_{l-1}-2sum_rsum_{m}-2sum_msum_{l-1}\\
=&2(sum_m-sum_{l-1})(sum_m-sum_r)+2sum_m+1\\
=&-2(sum_m-sum_{l-1})(sum_r-sum_m)+2sum_m+1\\
\end{align*}$$

先不管右面的 $2sum_m+1$，因为凸函数加一次函数还是一个凸的。注意到 $-2(sum_m-sum_{l-1})(sum_r-sum_m)$ 的意义为两个区间各自 $sum$ 的乘积的 $-2$ 倍，又因为分的段越多，$sum$ 显然越小，因此 $w'$ 会不断增大，满足单调性，积分回去就发现 $w$ 满足凸性。

------

所以这个 $m$ 的限制完全可以通过 wqs 二分处理掉，只剩下后面的 dp 了。

我们注意到，
$$
\begin{align*}
w_{l,r}+w_{l+1,r+1} =& (sum_r-sum_{l-1}+1)^2+(sum_{r+1}-sum_{l}+1)^2\\
=&sum_r^2+sum_{l-1}^2+1+2sum_r+2sum_{l-1}-2sum_rsum_{l-1}\\
&+sum_{r+1}^2+sum_{l}^2+1+2sum_{r+1}+2sum_{l}-2sum_{r+1}sum_{l}\\
\\
w_{l,r+1}+w_{l+1,r} =& (sum_{r+1}-sum_{l-1}+1)^2+(sum_{r}-sum_{l}+1)^2\\
=&sum_{r+1}^2+sum_{l-1}^2+1+2sum_{r+1}+2sum_{l-1}-2sum_{r+1}sum_{l-1}\\
&+sum_{r}^2+sum_{l}^2+1+2sum_{r}+2sum_{l}-2sum_{r}sum_{l}\\
\\
(w_{l,r}+w_{l+1,r+1})-(w_{l,r+1}+w_{l+1,r})&=2sum_{r+1}sum_{l-1}+2sum_{r}sum_{l}-2sum_{r}sum_{l-1}-2sum_{r+1}sum_{l}\\
&=2(sum_{r+1}-sum_r)(sum_{l-1}-sum_l)\\
&=2x_r(-x_l)\\
&=-2x_rx_l\\
&<0\\
\\
\therefore w_{l,r}+w_{l+1,r+1}&<w_{l,r+1}+w_{l+1,r}
\end{align*}
$$
所以满足四边形不等式，可以决策单调性。

我们设 $dp_i$ 为以 $i$ 结尾的最小值。

则有：
$$
dp_i=\min_{j=0}^{i-1}dp_j+(sum_i-sum_j+1)^2
$$

注意到转移时有一个 $dp_j$ 是动态的，因此**不可以通过普通决策单调性转移**，必须要用简化版 LARSCH。

然后套到模板里面就行了。
:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[100010],dp[100010],opt[100010],cnt[100010],n;
inline int w(int i,int j,int x){return dp[i]+(a[j]-a[i]+1)*(a[j]-a[i]+1)-x;}
inline void check(int l,int r,int x)
{
    if(w(l,r,x)<dp[r])
    {
        dp[r]=w(l,r,x);
        cnt[r]=cnt[l]+1;
        opt[r]=l;
    }
}
inline void getans(int l,int r,int x)
{
    if(l+1==r)return;
    int m=l+r>>1;
    for(int i=opt[l];i<=opt[r];i++)check(i,m,x);
    getans(l,m,x);
    for(int i=l+1;i<=m;i++)check(i,r,x);
    getans(m,r,x);
}
inline void wqs(int x,int &tot,int &ans)
{
    for(int i=0;i<=n;i++)dp[i]=0x3f3f3f3f3f3f3f3f,cnt[i]=opt[i]=0;
    dp[0]=0;
    check(0,1,x);
    check(0,n,x);
    check(1,n,x);
    getans(1,n,x);
    tot=cnt[n];
    ans=dp[n];
}
int k;
int tot,ans,ma;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	cin>>n>>k;
    for(int i=1;i<=n;i++)cin>>a[i],a[i]+=a[i-1];
    int l=-1e15,r=1;
    while(l+1!=r)
    {
        int m=l+r>>1;
        wqs(m,tot,ans);
        if(tot<=k)
        {
            l=m;
            ma=ans+k*m;
        }
        else r=m;
    }
    cout<<ma;
}
```
:::
可以发现非常短啊。

拉吃好闪，拜谢拉吃。

# 参考文献
[OI Wiki 四边形不等式优化 简化 LARSCH 算法](https://oiwiki.com/dp/opt/quadrangle/#%E7%AE%80%E5%8C%96-LARSCH-%E7%AE%97%E6%B3%95)

[减少地皮码量，重铸 LARSCH 荣光](https://www.luogu.com.cn/article/tyjrreil)

[在线决策单调性地皮还能单老哥分治做？](https://www.luogu.com.cn/article/vqf42hah)

# 尾声

ri 大佬的文章里提到的那篇博客机房电脑打不开，在此不做列举。

:::epigraph[——@[卡帕瓦_KAPawa](/user/1271334)]
很明显我没有任何感言。
