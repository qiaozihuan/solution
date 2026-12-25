现在的计算机非常快，所以我们可以在较高的复杂度下通过。

首先我们要明确一点，C++ 中 `__builtin_popcountll` 函数跑得相当快。经测试（洛谷），给 $3\times10^9$ 个数的 $\text{popcount}$ 异或起来只需要消耗 1.2s 左右，不到 $4\times10^9$ 个 CPU 时钟周期，再把异或消耗的时间减掉后，可以发现调用一次 `__builtin_popcountll` 平均只需要消耗 $1.1$ 个 CPU 时钟周期。这听起来十分不可思议，但事实确实如此。所以以后不要预处理 $\text{popcount}$ 了，直接调用函数要快得多。

我们来分析问题，由于 $x<y$，我们需要做的只有让 $x$ 乘二、加一和让 $y$ 加一，让 $y$ 乘二只能使我们离答案越来越远。

首先我们要做的是让 $x$ 一直翻倍，直到大于 $y$。设翻倍后的 $x$ 为 $x'$，翻倍次数 $t=\log_2{\dfrac{x'}x}$（此时至少翻倍了一次），那么此时的答案为 $t+x'-y$。

然后让 $x'$ 除以 $2$，$t$ 减一，此时 $x'<y$，设 $k=y-x'$。

$k$ 的第 $t$ 位二进制位以上的部分只能由最初的 $x$ 一直加一得到，花费为 $\left\lfloor\dfrac{k}{2^t}\right\rfloor$。然后花费还要加上 $k$ 低 $t$ 位二进制中一的个数。此时总花费为 $t+\left\lfloor\dfrac{k}{2^t}\right\rfloor+\text{popcount}(k\bmod2^t)$。

但是这不一定最优，我们可能通过给 $y$ 加一来减少 $k\bmod2^t$ 二进制中一的个数，但是加一的次数一定不会超过 $\log V$ 次，否则答案会变劣，枚举加的数计算即可。

代码（96 分），[记录](https://www.luogu.com.cn/record/262753020)：

```cpp
ll binary(ll x,ll y){
	int t=__lg(y)-__lg(x);
	x<<=t;
	if (x==y) return t;
	if (x<y) t++,x<<=1;
	ll ans=t+x-y;
	t--,x>>=1;
	const ll mask=(1ll<<t)-1,k=y-x;
	ll res=(k>>t)+__builtin_popcountll(k&mask);
	for (int i=1;i<=60;i++){
		res=min(res,i+((k+i)>>t)+__builtin_popcountll((k+i)&mask));
	}
	return min(ans,res+t);
}
```

我们发现这并不能通过（实际上，这份代码在本地只跑了 1.5s），考虑进一步优化。

我们给 $y$ 加一的目的是为了减少 $k\bmod2^t$ 二进制中一的个数，但如果加一后一的个数反而增多了，那就得不偿失了。我们发现只有在进位时一的个数会减少，所以每次加上 $k$ 的最低位的一表示的数（lowbit），这样只需要计算 $O(\log\log V)$ 次，可以通过。

代码，[记录](https://www.luogu.com.cn/record/262771455)，本地测试仅耗时 0.2s：

```cpp
ll binary(ll x,ll y){
	int t=__lg(y)-__lg(x);
	x<<=t;
	if (x==y) return t;
	if (x<y) t++,x<<=1;
	t--,x>>=1;
	const ll mask=(1ll<<t)-1;
	ll k=y-x;
	ll ans=(x<<1)-y+1;
	for (ll i=0;i<=60;i+=k&(-k),k+=k&(-k)){
		ans=min(ans,i+(k>>t)+__builtin_popcountll(k&mask));
	}
	return ans+t;
}
```

~~不知道为什么 qoj 这么慢，喜提最劣解。洛谷更慢，空跑都要占 1.6s。也许是函数没被内联的原因。~~
