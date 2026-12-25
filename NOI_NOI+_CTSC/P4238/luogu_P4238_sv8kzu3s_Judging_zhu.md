NTT 版子就不用讲了吧，来讲一下迭代版的乘法逆。
### 推论
容易得到
$$
F(x)G(x) \equiv 1 \pmod {x^{n}}
$$
假设我们已经求得 $G_1(x)$ 满足：
$$
F(x)G_1(x) \equiv 1 \pmod {x^{n/2}}
$$
综合两式得到：
$$
G(x) \equiv G_1(x) \pmod {x^{n/2}}
$$
移项得到
$$
G(x)-G_1(x) \equiv 0\pmod {x^{n/2}}
$$
模的阶数是 $n/2$，看着就难受，要怎么把它变成 $n$ 呢？有了，平方就行！
$$
(G(x)-G_1(x))^2 \equiv 0\pmod {x^n}
$$
移项并展开得到：
$$
G(x)^2-2G(x)G_1(x)+G_1(x)^2 \equiv 0\pmod {x^n}
$$
要让这个式子与 $F(x)$ 有点关系，怎么办呢？两边同乘 $F(x)$ 呗！稍微跳个步哈，移项，让 $G(x)$ 移到左边得到：
$$
G(x) \equiv 2G_1(x)-G_1(x)^2F(x) \pmod {x^n}
$$
这样，我们就能从 $G_1(x)$ 求得 $G(x)$ 这样就能次数倍增了。你以为这就结束了吗，不，因为这个方法容易被卡常。

我们再观察一下这个关系式：
$$
G(x) \equiv 2G_1(x)-G_1(x)^2F(x) \pmod {x^n}
$$
发现这个关系式里实际要用 NTT 的是 $G_1(x)^2F(x)$，所以我们只需要先算出 $F(x)G_1(x)$ 再乘上 $G_1(x)$（可能有点抽象）

但这样还是会被卡常，怎么办呢？用牛顿迭代公式，最后得到下面的代码。
```cpp
void inv_NTT(int *x,int n){
	int lim=1,tot=0;
	while(lim<n){
		lim<<=1;
		tot++;
	}tot--;
	static int tmp[N],b[N];
	b[0]=quick_pow(x[0],mod-2);
	for(int p=2;p<=lim;p<<=1){
		int len=p<<1;
		static int tr[N];
		for(int i=0;i<len;i++)tr[i]=(tr[i>>1]>>1)|((i&1)?(p):0);
		for(int i=0;i<p;i++)tmp[i]=x[i];
		for(int i=p;i<len;i++)tmp[i]=0;
		NTT(b,1,len,tr);NTT(tmp,1,len,tr);
		for(int i=0;i<len;i++)b[i]=(2-tmp[i]*b[i]%mod+mod)%mod*b[i]%mod;
		NTT(b,0,len,tr);
		for(int i=p;i<len;i++)b[i]=0;
	}
	for(int i=0;i<n;i++)x[i]=b[i];
}
```
