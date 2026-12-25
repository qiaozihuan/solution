# Sol
硬拆柿子没有前途。考虑转化为格路计数问题。相当于是向右走贡献乘上 $a$，向下走贡献乘上 $b$，每个点额外产生 $c$ 的贡献。

首先忽略加的 $c$，每个起点的贡献是好做的，路径方案直接组合数易求，然后向下走和向右走的步数一定所以 $a,b$ 次数一定，可以直接算。

然后考虑加的 $c$，它们的贡献显然为：
$$
\begin{aligned}
&c\sum_{x=2}^n\sum_{y=2}^n\binom{n-x+n-y}{n-x}a^{n-x}b^{n-y}\\
=&c\sum_{i=0}^{n-2}\sum_{j=0}^{n-2}\binom{i+j}{i}a^ib^j\\
=&c\sum_{k=0}^{2n-4}\sum_{i=\max(k-n+2,0)}^{\min(k,n-2)}\binom{k}{i}a^ib^{k-i}
\end{aligned}
$$

考虑拆成 $i\le n-2$ 和 $i>n-2$ 两部分计算。对于第一部分，是标准二项式定理形式，即为：
$$
c\sum_{k=0}^{n-2}(a+b)^k
$$
对于第二部分，我们记 $f(k)=\sum_{i=k-n+2}^{n-2}\binom{k}{i}a^ib^{k-i}$，则答案为 $c\sum_{k=n-1}^{2n-4}f(k)$。$f(k)$ 是可以递推的，我们利用组合数递推公式拆开组合数就可以得到：
$$
\begin{aligned}
f(k)&=\sum_{i=k-n+2}^{n-2}(\binom{k-1}{i}+\binom{k-1}{i-1})a^ib^{k-i}\\
&=b\sum_{i=k-n+2}^{n-2}\binom{k-1}{i}a^ib^{k-1-i}+a\sum_{i=k-n+2}^{n-2}\binom{k-1}{i-1}a^{i-1}b^{k-1-(i-1)}\\
&=bf(k-1)-\binom{k-1}{k-n+1}a^{k-n+1}b^{n-1}+af(k-1)-\binom{k-1}{n-2}a^{n-1}b^{k-n+1}\\
&=(a+b)f(k-1)-\binom{k-1}{n-2}(a^{n-1}b^{k-n+1}+a^{k-n+1}b^{n-1})
\end{aligned}
$$

然后就 $O(n)$ 做完了。代码实现不精良带了 $\log$。

# Code
```cpp
const int N=2e5+5;

int n;
mint a,b,c,l[N],t[N],ans,fc[N<<1],iv[N<<1],f[N<<1];
inline mint C(int n,int m){
	if(m<0||m>n)return 0;
	return fc[n]*iv[m]*iv[n-m];
}

inline void Main(){
	cin>>n>>a>>b>>c;
	fc[0]=1;rep(i,1,n<<1)fc[i]=fc[i-1]*i;
	iv[n<<1]=1/fc[n<<1];per(i,n<<1,1)iv[i-1]=iv[i]*i;
	rep(i,1,n)cin>>l[i];
	rep(i,1,n)cin>>t[i];
	rep(i,2,n)ans+=l[i]*C(n-i+n-2,n-i)*(a^n-1)*(b^n-i);
	rep(i,2,n)ans+=t[i]*C(n-i+n-2,n-i)*(b^n-1)*(a^n-i);
	rep(k,0,n-2)ans+=c*(a+b^k);
	f[n-2]=a+b^n-2;
	rep(k,n-1,n*2-4)f[k]=(a+b)*f[k-1]-C(k-1,n-2)*((a^n-1)*(b^k-n+1)+(a^k-n+1)*(b^n-1)),ans+=c*f[k];
	put(ans);
}
```
