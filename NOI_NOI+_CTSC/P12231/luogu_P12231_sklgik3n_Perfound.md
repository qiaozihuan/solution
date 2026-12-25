上面那个萌新连组合意义是什么都没有解释，直接默认会形式幂级数，还是太佬了。

这里给出一个完全不用到生成函数并且不用逆元的方法。

$[x^S]G(x)=e^{F(x)}$ 是选出的为将 S 划分成若干不交集合之并的方案数，而 $[x^S]F(x)$ 是 S 本身的方案数。

考虑从小到大加入 $i$ 来求出含有 $0-i$ 的方案数。

现在加入 $i$ ，那么 $S(i \in S)$ 的方案数 $[x^S]G(x)$ 就是含有 i 的方案数乘之前得到的不含 i 的方案数的和，即：

$$g_s=\sum_{i \in t,t \subseteq s} f_t g_{s-t}$$

$$f_s=g_s-\sum_{i \in t,t \subset s} f_t g_{s-t}$$

现在可以得到以下代码：

```cpp
for(int i=0;i<n;i++){
	for(int s=0;s<(1<<i);s++){
		x=0;
		for(int t=s;t;t=(t-1)&s)
			x+=f[s^t|(1<<i)]*g[t];
		f[s|(1<<i)]=g[s|(1<<i)]-x;
	}
}
```

记 $F_s=f_{s \cup \{i\}}$ 那么：

$$F_s=g_{s \cup \{i\}}-\sum_{t \subset s} F_t g_{s-t}$$

只要求出了所有 $popcount(t)<s$ 的 $F_t$ 那么接下来子集卷积出的 $F_s$ 就没有问题。这样只要从小到大枚举 $popcount$ 就可以计算。

于是就得到复杂度是 $O(\sum i^22^i)=O(n^22^n)$ 的做法。

```cpp
for(int i=0;i<(1<<n);i++)a[cs[i]][i]=g[i];
for(int i=0;i<=n;i++)fwt(a[i],1<<n);
for(int i=0;i<n;i++){
	for(int j=0;j<=i;j++)for(int s=0;s<(1<<i);s++)b[j][s]=0;
	for(int j=0;j<=i;j++){
		ifwt(b[j],1<<i);
		for(int s=0;s<(1<<i);s++)
			F[s]=(cs[s]!=j)?0:f[s|(1<<i)]=g[s|1<<i]-b[j][s];
		fwt(F,1<<i);
		for(int k=0;j+k<=i;k++)for(int s=0;s<(1<<i);s++)b[j+k][s]+=F[s]*a[k][s];
	}
}
```

因为常数太大，在这个 $n \leq 20$ 范围下这些 $O(n^22^n)$ 算法并没有比原来的子集枚举快多少倍。~~在现在某些人 $O(n^22^n)$ 做法被卡常的时限下，[卡一下常数子集枚举](https://www.luogu.com.cn/record/295210872)也可以过~~。
