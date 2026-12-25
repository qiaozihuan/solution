树上计数，和度数有关，容易想到 prufer 序列。则转化为：在 
$[
1
,
n
−
2
]$
 中填 
$[
1
,
n
]$，使得出现次数最大的数出现 
$m
−
1$
 次。容斥一下，为不超过 
$m
−
1$
 减去不超过 $m
−
2$。
不超过 
$m$，可以使用生成函数。不难得出答案为

$$(n-2)![x^{n-2}]F^n(x)\\F(x)=\sum_{i=0}^{m}\frac{x^i}{i!}$$

其中生成函数的含义为可重集合的全排列。快速幂+ NTT 即可。时间复杂度 
$O
(
n
\log
^2
n
)$。

```cpp
int work(int m){
	register int i;
	for(i=0;i^m;++i)a[i]=ifac[i];
	polyln(n,a,b);
	for(i=0;i^n;++i)b[i]=1ll*b[i]*(n+1)%mod,a[i]=0;
	polyexp(n,b,a);i=n-1;ans=1ll*a[i]*fac[i]%mod;
	for(i=0;i^n;++i)a[i]=b[i]=0;
	return ans;
}
int main(){
	read(n);read(m);--n;
	register int i;prepare();
	write(sub(work(m),work(m-1)));
}
```
