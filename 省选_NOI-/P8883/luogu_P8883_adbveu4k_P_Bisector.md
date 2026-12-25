这个是正解代码：
```cpp
void solve(){
	cin>>t;
	while(t--){
		int x;cin>>x;
		cout<<(int)(x*1.0*0.39207289814597)<<'\n';
	}
}
```
这个是我的代码：
```cpp
void solve(){
	int n,ans=0;
	long double ans2=-204522553401.7079499661922455;
	cin>>n;
	ans2/=1e18;
	for(int i=2;i*i<=n&&i<=1e4;i++){
		ans+=n/i/i*(mu0[i]?0:(mu[i]?1:-1));
	}
	cout<<(int)(ans2*n)+ans<<endl;
}
```
这里的 `mu[i]` 是 $\mu(i)$，即莫比乌斯函数，可以使用线性筛等计算。

上文的 $0.39207279814597$ 显然是 $1-\frac{6}{\pi^2}$。而这里的 $-0.0000002045225534017079499661922455$ 是：

$$ \sum^{10^9}_{i=10^4}\frac{\mu(i)}{i^2}$$

# 正文

设 $[1,n]$ 中满足条件的整数个数为 $ans$。那么显然有：

$$ans=\sum_{i=2}^{+\infty}\lfloor \frac{n}{i^2}\rfloor\mu(i)$$

~~证明略。~~ 证明如下：

令 $F(i)$ 表示 $[1,n]$ 中能被 $i$ 的因数（不包括 $1$）的平方整除的整数的个数，$f(i)$ 表示 $[1,n]$ 中能被 $i$ 的平方整除的整数的个数，那么显然有

$$ F(i)=\sum_{j|i} f(j)$$

所以

$$ f(i)=\sum_{j|i} F(j)\mu(\frac{i}{j})$$ 

所以


$$ \sum_i f(i)=\sum_i\sum_{j|i} F(j)\mu(\frac{i}{j})$$ 

即

$$ \sum_i f(i)=\sum_i F(i)\sum_{j|i}\mu(j)$$ 

即

$$ ans=\sum F(i)\mu(i)$$

其中 $F(i)=\lfloor \frac{n}{i^2} \rfloor$，故原式得证。

考虑把 $\sum_{i=2}^{+\infty}\lfloor \frac{n}{i^2}\rfloor\mu(i)$ 拆成 $\sum_{i=2}^{10^4}\lfloor \frac{n}{i^2}\rfloor\mu(i)$ 和 $\sum_{i=10^4}^{10^9}\lfloor \frac{n}{i^2}\rfloor\mu(i)$。考虑到右边的东西十分难以计算，变成 $n\cdot \sum_{i=10^4}^{10^9} \frac{\mu(i)}{i^2}$。这样显然会有大量的精度误差。不过我们有 $2\times10^4$ 的误差范围，于是 bitset 线性筛预处理莫比乌斯函数并提前计算出 $ \sum_{i=10^4}^{10^9} \frac{\mu(i)}{i^2}$，然后分两部分计算即可。
