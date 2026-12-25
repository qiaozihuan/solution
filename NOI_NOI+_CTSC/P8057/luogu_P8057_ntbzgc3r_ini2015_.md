其实奶龙吧，为什么我总是做不出来呢。

首先考虑 $N$，我们其实可以认为操作 2 是先清空再加 $x$，这样可以更清晰地发现我们只需要求出 $N=1$ 的答案，再乘上 $\frac{N+1}2$ 即可。

下面我们只考虑 $N=1$，考虑一个东西被操作 $k$ 次后的期望值，其只和最后一次情况相关，枚举这个东西，答案就是
$$
f(k)=\sum_{i=1}\frac i{2^i}+\frac k{2^k}=2-\frac 1{2^{k-1}}
$$
然后这样你还会发现一个数真正重要的是其被操作多少次，别的位置没有影响这个，对其是没有影响的。

假设求出第 $x$ 个位置的答案，记 $p=\frac{x(n-x+1)}{\binom {n+1} 2}$，那么
$$
\begin{aligned}
ans&=\sum_{i=0}^qf(i)p^i(1-p)^{q-i}\binom q i\\
&=2\sum_{i=0}^qp^i(1-p)^{q-i}\binom q i-2\sum_{i=0}^q(\frac{p}2)^i(1-p)^{q-i}\binom q i \\
&=2-(1-\frac p 2)^q
\end{aligned}
$$
其中最后一个等号是二项式定理。

按照这个式子模拟即可。
```
int n,m,q,v;
signed main(){
	n=read(),m=read(),q=read(),v=read();
	int iv2=(mod+1)/2;
	int r=fpow(n*(n+1)%mod*iv2%mod,mod-2);
	while(m--){
		int x=read();
		int p=x*(n+1-x)%mod*r%mod*iv2%mod;
		int res=2*fpow(mod+1-p,q)%mod;
		res=2+mod-res;
		int ans=res*(v+1)%mod*iv2%mod;
		printf("%lld ",ans);
	}
	return 0;
}
```
