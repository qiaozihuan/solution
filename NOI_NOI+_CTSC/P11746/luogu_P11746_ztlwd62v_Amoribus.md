### $\rm Preface$

这是硬推式子的题解，和传统的容斥解题思路稍有不同。

这篇题解写得较为详细，每一步推导都写明白了，可能较为冗长，读者请见谅。

### 题意

考虑一个 $n \times m$ 的网格，每个格子可染成黑色或白色（共 $2^{nm}$ 种染色方式）。定义“单色行”为整行颜色相同，“单色列”为整列颜色相同。设 $T$ 为所有行和列的集合，共 $|T|=n+m$ 个元素。

目标是计算满足以下条件的染色方案数 $E$：

- 单色行和单色列的总数为偶数。

---

### $\rm Step~1$：$O(nm)$ 做法

显然 $n+m$ 为偶数时无解。

对于任意染色方案 $f$，定义 $X(f)$ 为单色行和单色列的集合。我们希望使得 $X(f)$ 为偶数的所有 $f$ 的数量。

#### $\rm Step~1.1$：利用指示函数，初步变形

我们考虑设置指示函数 $\mathbf{1}_{\text{偶数}}$，当 $|X(f)|$ 为奇数时值为 $0$，当 $|X(f)|$ 为偶数时值为 $1$。

答案即为 $E=\sum_f \mathbf{1}_{\text{偶数}}$。

利用恒等式：

$\mathbf{1}_{\text{偶数}} = \frac{1 + (-1)^{|X(f)|}}{2}$

可以得知 $E=\sum_f \mathbf{1}_{\text{偶数}}=\sum_f{\frac{1+(-1)^{|X(f)|}}{2}}=\frac{1}{2}(\sum_f{1}+\sum_f{(-1)^{|X(f)|}})$。

由于 $\sum_f 1$ 为总方案数，容易知道 $\sum_f 1=2^{nm}$。

继续变形，得到 $\boxed{E=\frac{1}{2}(2^{nm}+\sum_f{(-1)^{|X(f)|}})}$。

#### $\rm Step~1.2:$ 展开 $\sum_f{(-1)^{|X(f)|}}$ 项

注意到 $(-1)^{|X(f)|}=\prod\limits_{i\in T}{(-1)^{\mathbf{1}_{i}(f)}}$。

其中 $\mathbf{1}_{i}$ 为指示函数，当行或列是单色时为 $1$，否则为 $0$。

容易知道 $(-1)^{\mathbf{1}_{i}(f)}=1-2\times \mathbf{1}_i(f)$，于是就有：

$(-1)^{|X(f)|}=\prod\limits_{i\in T}{(-1)^{\mathbf{1}_{i}(f)}}=\prod\limits_{i\in T}{(1-2\times \mathbf{1}_{i}(f))}$。

我们利用公式：

$\prod\limits_{i\in T}(1+a_i)=\sum \limits_{S\subseteq T}\prod\limits_{i\in S} a_i$。

这个公式正确性显然，本质上就是取所有的子集乘积求和。

然后可以类似地化简上面那个式子：

$\prod\limits_{i\in T}{(1-2\times \mathbf{1}_{i}(f))}=\sum \limits_{S\subseteq T}\prod\limits_{i\in S}(-2\times \mathbf{1}_i(f))=\sum\limits_{S\subseteq T}(-2)^{|S|}\prod\limits_{i\in S} {\mathbf{1}_{i}(f)}$

刚刚我们变形了 $(-1)^{|X(f)|}$，现在我们加入 $\sum_f$ 项。

$\sum_f{(-1)^{|X(f)|}}=\sum_f \sum\limits_{S\subseteq T}(-2)^{|S|}\prod\limits_{i\in S} {\mathbf{1}_{i}(f)}=\sum\limits_{S\subseteq T}(-2)^{|S|}\sum_f\prod\limits_{i\in S} {\mathbf{1}_{i}(f)}$。

记 $\sum_f\prod\limits_{i\in S} \mathbf{1}_i(f)$ 为 $|A_S|$。$|A_S|$ 的意义是：有多少种方案使得所有的 $i\in S$ 的行或列都是同色的。

于是我们知道了 $\boxed{E=\frac{1}{2}(2^{nm}+\sum \limits_{S\subseteq T}(-2)^{|S|}|A_S|)}$。

#### $\rm Step~1.3$：按子集大小分类计算 $|A_S|$

将集合 $S$ 按照包含的行数 $r$ 和列数 $c$ 分类。

可以得到 $\sum \limits_{S\subseteq T}(-2)^{|S|}|A_S|=\sum\limits_{r=0}^n\sum\limits_{c=0}^m\binom{n}{r}\binom{m}{c}(-2)^{r+c}f(r,c)$。

其中，$f(r,c)$ 表示指定 $r$ 行 $c$ 列为单色的方案数。

$f(r,c)$ 分为 $4$ 类计算：

- $r=c=0$。就是随便染色。$f(0,0)=2^{nm}$。
- $r=0,c\geq 1$。其中 $c$ 列有限制，只能染黑白两色；另外 $m-c$ 列无限制。$f(0,c)=2^c\times (2^n)^{m-c}=2^{nm+c(1-n)}$。
- $r\geq 1,c=0$。其中 $r$ 行有限制，只能染黑白两色；另外 $n-r$ 列无限制。$f(r,0)=2^r\times (2^m)^{n-r}=2^{nm-r(1-m)}$。
- $r\geq 1,c\geq 1$。所有的 $r$ 行和 $c$ 列必须同色，只有两种方案。另外的 $(n-r)(m-c)$ 个格子随意。$f(r,c)=2^{1+(n-r)(m-c)}$。

代入之后，可以得到最终答案：

$\displaystyle \boxed{E=\frac{1}{2}(2^{nm}+\sum\limits_{r=0}^n\sum\limits_{c=0}^m\binom{n}{r}\binom{m}{c}(-2)^{r+c}f(r,c))}$。

忽略快速幂复杂度，是 $O(nm)$ 的，可以获得 56 分。

### $\rm Step~2$：$O(n+m)$ 做法

单独考虑 $\displaystyle T=\sum\limits_{r=0}^n\sum\limits_{c=0}^m\binom{n}{r}\binom{m}{c}(-2)^{r+c}f(r,c)$。

在上文中所推出的式子可拆分为四类：

- $r=c=0$。这个东西的计算是 $O(1)$ 的。
- $r=0,c\geq 1$。这个东西的计算是 $O(m)$ 的。
- $r\geq 1,c=0$。这个东西的计算是 $O(n)$ 的。
- $r\geq 1,c\geq 1$。这个东西的计算是 $O(nm)$ 的。

第四类的计算是复杂度的瓶颈，我们考虑对第四类式子进行变形。

设第四类式子为 $T_4$，则 $\displaystyle T_4=\sum\limits_{r=1}^n\sum\limits_{c=1}^m\binom{n}{r}\binom{m}{c}(-2)^{r+c}\times 2^{1+(n-r)(m-c)}$。

继续变形。对于内层求和，把只和 $n,r$ 相关的项尽量移出去，然后你会看到惊喜。

$\displaystyle T_4=\sum\limits_{r=1}^n\binom{n}{r}(-2)^r2\sum\limits_{c=1}^m\binom{m}{c}(-2)^c(2^{n-r})^{m-c}$。

然后对于 $\sum\limits_{c=1}^m\binom{m}{c}(-2)^c(2^{n-r})^{m-c}$，你想到了二项式定理，就像李彦璋想到李欣怡一样自然。

**二项式定理：**

$\displaystyle (a+b)^m=\sum\limits_{i=0}^m\binom{m}{i}a^ib^{m-i}$。

令 $a=-2,b=2^{n-r}$，只要再减去 $c=0$ 的项即可。

于是，得到 $\sum\limits_{c=1}^m\binom{m}{c}(-2)^c(2^{n-r})^{m-c}=\boxed{(2^{n-r}-2)^m-(2^{n-r})^m}$。

回代，得到：

$\boxed{\displaystyle T_4=\sum\limits_{r=1}^n\binom{n}{r}(-2)^r2[(2^{n-r}-2)^m-(2^{n-r})^m]}$。

顺便把前三类式子也算出来：

$\boxed{T_1=2^{nm}}$。

$\boxed{T_2=\sum\limits_{c=1}^m\binom{m}{c}(-2)^c2^{nm+c(1-n)}}$。

$\boxed{T_3=\sum\limits_{r=1}^n\binom{n}{r}(-2)^r2^{nm+r(1-m)}}$。

最后：

$\boxed{E=\frac{1}{2}(2^{nm}+T_1+T_2+T_3+T_4)}$。

以上。

### $\rm Code$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(x,y,z) for(int x=y;x<=z;x++)
#define per(x,y,z) for(int x=y;x>=z;x--)
const int mod=998244353;
const int N=1e6+7;
int T,n,m,fac[N],inv[N];
inline int fastmi(int a,int b){
	int mul=1;
	while(b){
		if(b&1) mul=mul*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return mul%mod;
}
void init(){
	fac[0]=inv[0]=1;
	rep(i,1,N-1) fac[i]=fac[i-1]*i%mod;
	inv[N-1]=fastmi(fac[N-1],mod-2);
	per(i,N-2,1) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int n,int m){
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int solve(int n,int m){
	if((n+m)%2==0) return 0;
	int T1=fastmi(2,n*m%(mod-1));
	int T2=0,T3=0,T4=0,E=0;
	rep(c,1,m){
		T2+=(C(m,c)*fastmi(mod-2,c)%mod*fastmi(2,(n*m+c*(1-n))%(mod-1))%mod);
		T2%=mod;
	}
	rep(r,1,n){
		T3+=(C(n,r)*fastmi(mod-2,r)%mod*fastmi(2,(n*m+r*(1-m))%(mod-1))%mod);
		T3%=mod;
	}
	rep(r,1,n){
		int k=fastmi((fastmi(2,n-r)-2+mod)%mod,m)-fastmi(fastmi(2,n-r),m);
		k=(k+mod)%mod;
		T4+=(C(n,r)*fastmi(mod-2,r)%mod*2*k%mod);
		T4%=mod;
	}
	E=2*T1+T2+T3+T4;
	E%=mod;
	E=E*fastmi(2,mod-2)%mod;
	return E;
}
signed main()
{
	init();
	cin>>T;
	while(T--){
		cin>>n>>m;
		cout<<solve(n,m)<<"\n";
	}
	return 0;
}
```
