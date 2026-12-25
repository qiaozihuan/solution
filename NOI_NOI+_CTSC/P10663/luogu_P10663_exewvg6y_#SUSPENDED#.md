### $f$ 的性质

首先我们先用简单归纳法看一下 $f$ 有什么性质。

$$
\begin{aligned}
(1-\sqrt 2)^n&=(1-\sqrt 2)^{n-1}(1-\sqrt 2)
\\
e(n)+\sqrt 2f(n)&=(e(n-1)+\sqrt 2f(n-1))(1-\sqrt 2)
\\
e(n)+\sqrt 2 f(n)&=(e(n-1)-2f(n-1))+\sqrt 2(f(n-1)-e(n-1))
\end{aligned}
\\
\Rightarrow 
\begin{cases}
e(n)=e(n-1)-2f(n-1)\\
f(n)=f(n-1)-e(n-1)
\end{cases}
$$

我们所求的是 $f$ 所以尝试将带 $e$ 的式子代掉，发现有一点递归的样子。

$$
\begin{aligned}
f(n)&=f(n-1)+2\sum_{i=1}^{n-2}f(i)
\\
&=f(n-1)+f(n-2)+f(n-2)+2\sum_{i=1}
^{n-3} f(i)
\\
&=f(n-1)+f(n-2)+f(n-1)
\\
&=2f(n-1)+f(n-2)
\end{aligned}
$$

### $\min-\max$ 容斥改为 $\gcd$ 形式。

由于 $\text{lcm}$ 特别不顺眼，把它化成 $\gcd$ 的形式，并且注意到一件事：$\gcd$ 是 $\min$，而 $\text{lcm}$ 正是 $\max$，这其实我们可以进行 $\min-\max$ 容斥，此时一般令全集为 $T$，子集 $S$。

$$
\begin{aligned}
\text{lcm}(f(1),f(2),f(3),\cdots,f(n))&=\prod_{p}p^{max_{i=1}^{n}q_{f_i}}
\\
&=\prod_{p}p^{\sum_{S\subseteq T}(-1)^{\mid U\mid-1}\min(S)}(\because min-max)
\\
&=\prod_{S\subseteq T}(\prod_{p}p^{\min(S)})^{(-1)^{\mid U\mid-1}}
\\
&=\prod_{S\subseteq T} \gcd(S)^{(-1)^{\mid U\mid-1}}
\end{aligned}

$$

### 对于关于该数列的结论辅助计算

为了计算 $f$ 提出一个结论：

$$\gcd(f(a),f(b))=f(\gcd(a,b))$$

证明：

$$
\because f(m)=f(m-n-1)f(n)+f(m-n)f(n+1)\\
\therefore \gcd(f(n),f(m))=\gcd(f(n),f(m-n-1)f(n)+f(m-n)f(n+1))\\
$$

第一个式子对所以广义斐波拉契数列使用，可以通过归纳得，这里就不列举。

这个时候用欧几里得定理。

$$
\gcd(f(n),f(m-n-1)f(n)+f(m-n)f(n+1)=\gcd(f(n),f(m-n)f(n+1))
$$

（相当于减了若干个 $f(n)$）

先证一个引理：

$$
\gcd(f(n),f(n+1))=1\\
\begin{aligned}
\gcd(f(n),f(n+1))&=\gcd(f(n),f(n+1)-f(n))
\\
&=\cdots
\\
&=\gcd(f(1),f(2))
\\
&=1
\end{aligned}
$$

那么我们还可以借此消掉 $f(n+1)$，那么：

$$
\gcd(f(n),f(m))=\gcd(f(n),f(m-n))
$$

一眼望去，那就是在自变量上的 $\gcd$。太棒了！

我们就可证得 $\gcd(f(n),f(m))=f(\gcd(n,m))$

那么我们定义集合 $P=\{1,2,\cdots,n\}$

那么就有：

$$
\prod_{i=1} ^n f(i)^{\sum_{U\subseteq P}[\gcd(U)=i](-1)^{\mid U\mid-1}}
$$

那么我们很容易就可以归纳得：

$$
\prod_{d=1}^n f(d)^{\sum_{i\mid n}\mu(i)}
$$
然后代入要求的式子，就可以推得。

$$
\prod_{d=1}^n\prod_{i\mid d}f(i)^{\mu(\frac d i)}
$$

然后就可以暴力的跑起来了。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long cnt,prim[1000001],mu[1000001],f[1000001];
long long g[1000001];
bool v[1000001];
void init(long long n) {
	mu[1]=1;
	for(int i=2;i<=n;i++) {
		if(!v[i]) prim[++cnt]=i,mu[i]=-1;
		for(int j=1;j<=cnt&&prim[j]*i<=n;j++) {
			v[i*prim[j]]=1;
			if(i%prim[j]==0) {
				mu[i*prim[j]]=0;
				break;
			}
			mu[i*prim[j]]=-mu[i];
		}
	}
}
long long qpow(long long a,long long b,long long p) {
	b=b+p-1;
	b%=(p-1);
	long long res=1;
	while(b) { 
		if(b&1) res*=a,res%=p;
		a=a*a%p;
		b>>=1;
	}
	return res;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	init(1000000); 
	long long t;
	cin>>t;
	while(t--) {
		long long n,p;
		cin>>n>>p;
		f[0]=0,f[1]=1;
		for(int i=2;i<=n;i++)
			f[i]=f[i-1]*2+f[i-2],f[i]%=p;
		for(int i=1;i<=n;i++)
			g[i]=1;
		for(int i=1;i<=n;i++) {
			long long x=qpow(f[i],p-2,p);
			for(int j=i;j<=n;j+=i) {
				if(mu[j/i]==1) g[j]=g[j]*f[i]%p;
				else if(mu[j/i]==-1) g[j]=g[j]*x%p;
			}
		}
		long long ans=0;
		long long op=1;
		for(int i=1;i<=n;i++) {
			op=op*g[i]%p;
			ans+=op*i%p;
			ans%=p;
		}
		cout<<ans<<endl;
	}
	return 0;
}

```
