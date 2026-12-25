原解法被 Kubic 老师吊打了，感觉太久不做组合题思维钝化了。

### Subtask 1

枚举全排列可以做到 $O(n!n)$。

### Subtask 1,2,4,6

以下我们简称循环为圈，称长度为 $c$ 的循环为 $c$-圈。不妨假设 $b=1$。

记答案为 $f_{a,n}$，记长为 $n$ 的排列中存在 $c$-圈的方案数为 $g_{c,n}$。

考虑递推求 $f_{a,n+1}$，枚举 $n+1$ 所在圈的情况。若 $n+1$ 为 $1$-圈，则有 $g_{a,n}$ 种方案。否则 $n+1$ 所在圈长大于 $1$，枚举圈长 $k+1$，则剩余数有 $f_{a,n-k}$ 种方案。得到递推式：

$$f_{a,n+1}=g_{a,n}+\sum_{k=1}^{n-a}n^{\underline{k}}f_{a,n-k}.$$

设 $A_{\{a_1,\dots,a_c\}}$ 表示集合 $\{a_1,\dots,a_c\}$ 中的元素构成圈的排列的集合，则 $k$ 个 $A_S$ 的交集有 $\displaystyle\dfrac1{k!}\prod_{i=0}^{k-1}\binom{n-ic}c$ 种可能性，每种可能性中有 $\left((c-1)!\right)^k(n-kc)!$ 个排列，故 $\displaystyle g_{c,n}=n!\sum_{k=1}^{n/c}\dfrac{(-1)^{k-1}}{k!c^k}$，这个在 oeis 也能找到。可以 $O(n)$ 预处理。

直接做 $f$ 的递推可以做到 $O(n^2)$。注意到

$$\sum_{k=1}^{n-a}n^{\underline{k}}f_{a,n-k}=\sum_{k=a}^{n-1}\dfrac{n!}{k!}f_{a,k},$$

原递推式的计算可以前缀和优化至 $O(n)$。

### Subtask 1-3

考虑最大元素最小的 $a$-圈，设它的最大元素为 $k$，则这样的 $a$-圈共有 $(k-1)^{\underline{a-1}}$ 种可能。需要满足在 $<k$ 的数之间不构成其他 $a$-圈，且在 $>k$ 的数之间存在 $b$-圈。

考虑容斥，容斥项为前 $k-a$ 个数有 $x$ 个 $a$-圈，后 $n-k$ 个数有 $y$ 个 $b$-圈，剩下数任意排列的方案数，容斥系数为 $(-1)^{x+y-1}$。其中 $x\ge0,y\ge1$。

类似计数，则可以写出表达式：

$$\begin{aligned}
&\,\,\,\,\,\,\,\sum_{k=a}^{n-b}(k-1)^{\underline{a-1}}\cdot\sum_{x=0}^{(k-a)/a}\dfrac{((a-1)!)^x}{x!}\prod_{i=1}^x\binom{k-a-(i-1)a}{a}\sum_{y=1}^{(n-k)/b}\dfrac{((b-1)!)^y}{y!}\prod_{j-1}^y\binom{n-k-(j-1)b}{b}\cdot(-1)^{x+y-1}(n-a-xa-yb)!\\
&=\sum_{k=a}^{n-b}\dfrac{(k-1)!}{(k-a)!}\cdot(k-a)!(n-k)!\sum_{x=1}^{k/a}\sum_{y=1}^{(n-k)/b}\dfrac{(-1)^{x+y-1}(n-xa-yb)!}{(x-1)!a^{x-1}(k-xa)!y!b^y(n-k-yb)!}.
\end{aligned}$$

可以 $O(n^3)$ 计算。

### Subtask 1-5

卷积优化上式可以做到 $O(n^2\log n)$。

事实上，发现可以不用真的枚举 $k$。考虑直接容斥存在 $x$ 个较小 $a$-圈和 $y$ 个较大 $b$-圈的排列，容斥系数为 $(-1)^{x+y}$，其中 $x,y\ge1$。

则先选出 $(xa+yb)$ 在圈中的数，剩余数任意排列，然后选出的数中较小的 $xa$ 个成 $a$-圈，较大的 $yb$ 个成 $b$-圈，可以写出表达式：

$$\begin{aligned}
&\,\,\,\,\,\,\,\sum_{x=1}^{n/a}\sum_{y=1}^{n/b}\binom{n}{xa+yb}(n-xa-yb)!\dfrac{(-1)^{x+y}(xa)!(yb)!}{x!a^xy!b^y}\\
&=\sum_{x=1}^{n/a}\sum_{y=1}^{n/b}\dfrac{(-1)^{x+y}(xa)!(yb)!n!}{x!a^xy!b^y(xa+yb)!}[xa+yb\le n].
\end{aligned}$$

可以 $O(n^2)$ 计算。

### Subtask 7

用卷积优化上式，记

$$F_a=\sum_{k\ge1}\dfrac{(-1)^k(ka)!}{k!a^k}x^{ak},$$

则答案为

$$n!\sum_{k=a+b}^n\dfrac1{k!}[x^k]F_aF_b.$$

时间复杂度 $O(n\log n)$。

Code:
```cpp
int n,a,b,L;
ll f[2100003],g[2100003],ia,ib,x;
ll fac[1000003],fic[1000003],sum;
inline int C(int m,int k){
	return fac[m]*fic[k]%ntf*fic[m-k]%ntf;
}int main(){
	cin>>n>>a>>b;fac[0]=1;
	for(rg int i=1;i<=n;++i)
		fac[i]=fac[i-1]*i%ntf;
	fic[n]=qpw(fac[n]);
	for(rg int i=n;i;--i)
		fic[i-1]=fic[i]*i%ntf;
	ia=qpw(a);ib=qpw(b);
	x=ia;for(rg int i=1;i*a<=n;++i){
		f[i*a]=fac[i*a]*fic[i]%ntf*x%ntf;
		x=x*ia%ntf;if(i&1)f[i*a]=ntf-f[i*a];
	}x=ib;for(rg int i=1;i*b<=n;++i){
		g[i*b]=fac[i*b]*fic[i]%ntf*x%ntf;
		x=x*ib%ntf;if(i&1)g[i*b]=ntf-g[i*b];
	}mlt(f,g);sum=0;
	for(rg int i=a+b;i<=n;++i)
		sum=(sum+f[i]*fic[i])%ntf;
	cout<<sum*fac[n]%ntf<<"\n";
	return 0;
}
```
