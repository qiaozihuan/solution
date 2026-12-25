# [P10036 A trip to Macao](https://www.luogu.com.cn/problem/P10036)

## 前言

赛时空间限制开了 $16\;\texttt{MB}$ 然后让我的 `bitset` 草过去了还拿了个首杀。

于是~~毒瘤~~出题人赛后把空间限制改成了 $8\;\texttt{MB}$……

然后想了一想优化，过了。~~但是还是被别人的优秀做法暴打了……~~

## 题解

~~不会有人题面都没看懂就来翻题解吧……~~

### 20 分

首先注意到 $b$ 数列是严格递增的，所以可以以当前的筹码数为状态 dp。

设 $dp_{i}$ 为最后一个数为 $i$ 时的方案数。另外，令 $init_i$ 为初始筹码中有无 $i$（有为 $1$，无为 $0$）。

则初始时令 $dp_i\gets init_i$，之后 $dp_i$ 转移时，可以转移到 $dp_{i+1},\ldots,dp_{2i}$，答案即为 $dp_n$。时间复杂度 $\Theta(n^2+m)$，空间复杂度 $\Theta(n)$。期望得分 20。

### 60 分

可以发现这个 dp 是一次更新一段区间的 $dp$ 值。考虑前缀和优化。

令 $f_i=dp_{i}-dp_{i-1}$（这里的变量指的是最终的答案），即 $dp$ 的差分。 那么这个 dp 就转化成了：

> 初始时，令所有的 $f_i=init_i-init_{i-1}$，并令 $cur\gets0$。
>
> 依次枚举 $i=1,2,\ldots,n$，执行：
>
> - 令 $cur\gets cur+f_i$，此时 $cur$ 即为 $dp_i$ 的值。
> - 要对 $j\in[i+1,2i]$ 的 $dp_j$ 都加上 $cur$，所以令 $f_{i+1}\gets f_{i+1}+cur,f_{2i+1}\gets f_{2i+1}-cur$。 
>
> 最后 $cur$ 的值为 $dp_n$，即答案。

时间复杂度为 $\Theta(n+m)$，空间复杂度为 $\Theta(n)$（到目前为止还是需要存下 $f$ 和 $init$ 的值）。期望得分 60。

### 100 分

现在的算法用的是刷表法，不好优化空间。考虑改成填表法。**注意执行完 $i$ 后时的 $cur$ 值就是 $dp_i$。**

> 考虑 $f_i$ 能被什么东西影响到。
>
> 首先是 $init$ 里面的值。
>
> 然后就是枚举到 $i-1$ 时的 $cur$，即 $dp_{i-1}$。
>
> 最后是 $dp_x$ 对 $f_{2x+1}$ 造成的影响。可以发现当且仅当 $i$ 为奇数时，$f_i$ 要减去 $dp_{\frac{i-1}2}$。

那么就有：

$$f_i=\begin{cases}init_i-init_{i-1}+dp_{i-1},&2\mid i\\init_i-init_{i-1}+dp_{i-1}-dp_{\frac{i-1}2},&2\nmid i\end{cases}$$

即

$$dp_i=dp_{i-1}+f_i=\begin{cases}init_i-init_{i-1}+2dp_{i-1},&2\mid i\\init_i-init_{i-1}+2dp_{i-1}-dp_{\frac{i-1}2},&2\nmid i\end{cases}$$

来看这个式子。$dp_{i-1}$ 就是转移前的值，它是简单的。

先暂时不管 $init$，只看 $dp_{\frac{i-1}2}$。这个东西怎么维护呢？

注意到 $\dfrac{i-1}2=\dfrac{(i-2)-1}2+1$，所以当枚举到 $i-2$ 时，就已经知道了 $dp_{\frac{i-3}2}$ 的值。所以其实可以直接把这东西向后转移一位，就得到了 $dp_{\frac{i-1}2}$ 的值。

这启发我们使用递归。具体的，可以存储并维护下列值：

$$dp_i,dp_{\lfloor\frac{i-1}2\rfloor},dp_{\lfloor\frac{i-3}4\rfloor},\ldots,dp_1$$

这样，每次转移某个位置时，如果它的新位置是**不小于 $3$ 的**奇数（注意 $i=1$ 时 $\frac{i-1}2=0$，也就是从 $dp_3$ 开始才会减掉东西），则把其后面的一个 $dp$ 值也转移一位，然后减去后面位置的值；如果新位置是偶数，则可以直接转移。

注意到第 $t$ 个位置只会被转移 $\Theta\left(\left\lfloor\dfrac n{2^t}\right\rfloor\right)$ 次，所以转移次数仍然为 $\Theta(n)$，同时这部分的空间复杂度变成了 $\Theta(\log n)$。

最后一个问题：怎么维护 $init$ 数组的查询？

可以想到开 `std::bitset`。但空间为 $\dfrac{10^8}8\;\texttt B\approx12\;\texttt{MB}$，不能卡进 $8\;\texttt{MB}$。

注意到把原筹码数组存下来只需要 $4\;\texttt{MB}$，可以开下，而且题目保证了原数列递增。而每次的 $dp$ 转移都只会移动一位，所以对于存储的每一个 $dp$ 值双指针维护即可。

时间复杂度 $\Theta(n+m)$，空间复杂度 $\Theta(m+\log n)$。

## 代码片段

下面 `f` 数组是存下的 $dp$ 值，`pos` 是存储的 $dp$ 位置，`ptr` 是维护的指针。短短的，~~很可爱~~。

```cpp
const int N=1000005,L=28,MOD=1000000007;
int n,m;
int val[N];
int pos[L],f[L],ptr[L];
void inc(int p)
{
	++pos[p];
	f[p]<<=1;
	if(val[ptr[p]-1]==pos[p]-1)f[p]--;
	if(val[ptr[p]]==pos[p])++ptr[p],f[p]++;
	if((pos[p]&1)&&(pos[p]>1))inc(p+1),f[p]-=f[p+1];
	f[p]%=MOD;if(f[p]<0)f[p]+=MOD;
}
void Solve()
{
	cin>>n>>m;
	for(int i=1;i<=m;i++)cin>>val[i];val[m+1]=INT_MAX,val[0]=INT_MIN;
	fill(ptr+1,ptr+28,1);
	for(int i=1;i<=n;i++)inc(1);
	cout<<f[1];
}
```

---

完结撒花！
