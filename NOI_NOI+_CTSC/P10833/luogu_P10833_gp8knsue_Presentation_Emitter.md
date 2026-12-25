猜想：满足条件的二元组数量很少。

证明：考虑一个更弱的条件：在 $a_l,a_{l+1},\cdots,a_r$ 中 $1$ 仅出现一次，且最大值为 $r-l+1$。我们可以这样去找满足弱化条件的二元组：

1. 找到所有 $1$ 的位置 $p_1,p_2,\cdots,p_m$（$m$ 为 $1$ 的出现次数，并钦定 $p_0=0,p_{m+1}=N+1$）
2. 选择一个 $p_i$，对于 $p_{i-1}+1 \sim p_i-1$ 中的位置 $j$，$(j,j-1+\max\limits_{j \le k \le p_i}a_k)$ 是一个**可能**满足条件的二元组。对于 $p_i+1 \sim p_{i+1}-1$ 中的位置 $j$，$(j+1-\max\limits_{p_i \le k \le j}a_k,j)$ 是一个**可能**满足条件的二元组。

于是我们找到了符合条件的一个必要条件以及符合这个条件的所有二元组，同时这样的二元组数量小于 $2N$。接下来就剩下判定二元组是否符合条件的问题。这是一个经典问题，可以使用[随机化哈希](https://oi-wiki.org/misc/rand-technique/#%E9%9A%8F%E6%9C%BA%E5%8C%96%E7%94%A8%E4%BA%8E%E5%93%88%E5%B8%8C)或 ST 表等方法实现。

代码中使用了随机化哈希，为 $1 \sim N$ 中的每一个元素赋予了一个 $2^{64}$ 以内（不含 $2^{64}$）的哈希值 $f_i$ 并令 $s_i=\bigoplus\limits_{1 \le k \le i}f_i$，对于每一个 $(l,r)$ 判定 $\bigoplus\limits_{l \le k \le r}f_{a_i}=s_{r-l+1}$ 是否成立。时间复杂度 $\Theta(n)$。

Code:

```cpp
int n,a[1000005],ans;ull f[1000005],s[1000005],h[1000005];
mt19937_64 rng(58);
int main()
{
	n=rd();
	for(int i=1;i<=n;++i)a[i]=rd(),s[i]=(f[i]=rng())^s[i-1];
	for(int i=1;i<=n;++i)h[i]=h[i-1]^f[a[i]];
	for(int i=1,l=1;i<=n;++i)
	{
		if(a[i]^1)continue;
		int mx=1,r=i+1;
		while(r<=n&&(a[r]^1))
		{
			tomax(mx,a[r]);
			if(r-mx+1>=l&&(h[r]^h[r-mx])==s[mx])++ans;
			++r;
		}
		--r;
		mx=1;
		for(int j=i-1;j>=l;--j)
		{
			tomax(mx,a[j]);
			if(j+mx-1<=r&&(h[j+mx-1]^h[j-1])==s[mx])++ans;
		}
		l=i+1;i=r;++ans;
	}
	prt(ans);
	ret 0;
}
```
