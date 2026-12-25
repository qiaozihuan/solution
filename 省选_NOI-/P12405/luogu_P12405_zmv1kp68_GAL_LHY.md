#### 一些闲话

这道题我已经考了两次试了！开（nan）心（ping）！写个题解纪念一下。

## 考试思路

看了看题面，~~不懂~~。再看看样例解析，看着像……杨辉三角！发现答案似乎是
$$\sum_{i=1}^{n}C^{i-1}_{m-1+(i-1)}\times k^{n-(i-1)}$$
。想到了二项式定理，但写不出来。遗憾打表暴力计算，40 pts。
```cpp
#include<bits/stdc++.h>//赛时代码 
#define ll long long
using namespace std;
const ll mod=998244353;
void read(ll &x) {
	x=0;
	char y=getchar();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar();
	}
	while((y>='0' && y<='9')) {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar();
	}
	if(flag)x=-x;
}
void write(ll x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x<10)putchar(x+'0');
	else {
		write(x/10);
		putchar(x%10+'0');
	}
}
ll n,m,k,kk,ans,fact[20000005],inv[20000005];
ll num;
ll sqr(ll a,ll b){
	num=1;
	a%=mod;
	while(b){
		if(b&1)num=num*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return num;
}//快速幂 
ll C(ll a,ll b){
	if(a<b)return 0;
	return fact[a]*inv[a-b]%mod*inv[b]%mod;
}//阶乘求组合数 
ll la;
signed main() {
	fact[0]=inv[0]=fact[1]=inv[1]=1;
	la=2;
	ll t;
	read(t);
	while(t--){
		read(n);
		read(m);
		read(k);
		if(k==0)puts("0");
		else{
			for(int i=la;i<=n+m;i++){
				fact[i]=fact[i-1]*i%mod;
				inv[i]=sqr(fact[i],mod-2);
			}
			la=max(n+m+1,la);//预处理阶乘 
			ans=0;
			k%=mod;
			kk=k;
			for(int i=n;i>=1;i--,kk=k*kk%mod)ans=(ans+C(m+i-2,i-1)*kk)%mod;//暴力计算 
			write(ans);
			puts("");
		}
	}
	return 0;
}
```
# 思路

我们发现数据范围十分奇怪，有一个 $\sum m\le 2\times 10^7$。我们尝试将 $O(\sum n)$ 转化为 $O(\sum m)$ 的复杂度。于是，~~我们查看了一下[题解](https://www.luogu.com.cn/article/zmv1kp68)~~，发现答案同样可以化为
$$\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_m=1}^{x_{m-1}}k^{x_m}$$
。接下来就很考验推柿子了，由[等比数列求和公式](https://baike.baidu.com/item/%E7%AD%89%E6%AF%94%E6%95%B0%E5%88%97%E6%B1%82%E5%92%8C%E5%85%AC%E5%BC%8F/7527367)（$\sum_{i=1}^{n}k^i = (k^{n+1}-k)\times\frac{1}{k-1}$）可知：
$$\begin{aligned}\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_m=1}^{x_{m-1}}k^{x_m} &=\frac{1}{k-1}\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{m-1}=1}^{x_{m-2}}(k^{x_{m-1}+1}-k)\\&=(\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{m-1}=1}^{x_{m-2}}k^{x_{m-1}+1}-\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{m-1}=1}^{x_{m-2}}k)\times\frac{1}{k-1}\\&=(k\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{m-1}=1}^{x_{m-2}}k^{x_{m-1}}-k\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{m-1}=1}^{x_{m-2}}1)\times\frac{1}{k-1}\end{aligned}$$
我们设 $f(i)=\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_i=1}^{x_i-1}k^{x_i}$，变形式子为：
$$f(i) = \frac{k\times f(i-1)}{k-1}-(\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{i-1}=1}^{x_{i-2}}1)\times\frac{k}{k-1}$$
。答案就是 $f(m)$。目前最大的难题就是如何计算 $\sum_{x_1=1}^n\sum_{x_2=1}^{x_1}\sum_{x_3=1}^{x_2}\dots\sum_{x_{i-1}=1}^{x_{i-2}}1$。
这时候我们很容易想到[隔板法](https://www.cnblogs.com/dx123/p/16782224.html)求方案，即上式等价于在 $n$ 个球中插入 $(i-1)$ 个板子且每个板子可在相同的位置的方案数，比较难求。我们可以将球数增多，将原问题变为在 $(n+i-1)$ 个球中插入 $(i-1)$ 个板子且每个板子在不同的位置的方案数，由于 $(n+i-1)$ 个球中有 $(n+i-2)$ 个空，所以方案数即为 $C_{n+i-2}^{i-1}$。变形最后的式子得：
$$\begin{aligned}f(i)&=\frac{k\times f(i-1)}{k-1}-C_{n+i-2}^{i-1}\times\frac{k}{k-1}\\&=(f(i-1)-C_{n+i-2}^{i-1})\times\frac{k}{k-1}\end{aligned}$$
递推得到 $f(m)$ 即可。加上预处理的 $O(\max n+m)$，时间总复杂度为：$O(\max n+\sum m)$。$n\le m$ 时用我考试时的式子更快！
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll mod=998244353;
void read(ll &x) {
	x=0;
	char y=getchar();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar();
	}
	while((y>='0' && y<='9')) {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar();
	}
	if(flag)x=-x;
}
void write(ll x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x<10)putchar(x+'0');
	else {
		write(x/10);
		putchar(x%10+'0');
	}
}
ll n,m,k,kk,invk1,invk2,ans,fact[4000005],inv[4000005],a[4000005];
ll num,la;
ll sqr(ll a,ll b){
	num=1;
	a%=mod;
	while(b){
		if(b&1)num=num*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return num;
}
ll C(ll a,ll b){
	if(a<b)return 0;
	return fact[a]*inv[a-b]%mod*inv[b]%mod;
}
signed main() {
	a[1]=fact[0]=inv[0]=fact[1]=inv[1]=1;
    a[0]=0;
    la=2;
	ll t;
	read(t);
	while(t--){
		read(n);
		read(m);
		read(k);
		for(int i=la;i<=n+m;i++){
            a[i]=mod-(mod/i)*a[mod%i]%mod;
			inv[i]=inv[i-1]*a[i]%mod;
			fact[i]=fact[i-1]*i%mod;
		}
		la=max(n+m+1,la);
		if(k==0)puts("0");
        else if(k==1){
            write(C(n+m-1,m));
            puts("");
        }
		else{
			k%=mod;/*
            if(n<m){
                kk=k;
                ans=0;
                for(int i=n;i>=1;i--,kk=k*kk%mod)ans=(ans+C(m+i-2,i-1)*kk)%mod;
    			write(ans);
    			puts("");
                continue;
            }*/
            kk=sqr(k,m);
            invk1=sqr(k,mod-2);
            invk2=sqr(k-1,mod-2);
            ans=sqr(k,m+n);
            for(int i=1;i<=m;i++){
                ans=(ans-C(n+i-2,i-1)*kk%mod+mod)%mod*invk2%mod;
                kk=invk1*kk%mod;
            }
            ans=(ans%mod+mod)%mod;
			write(ans);
			puts("");
		}
	}
	return 0;
}
```
去掉注释快了 100ms：[去掉前](https://www.luogu.com.cn/record/227708474)、[去掉后](https://www.luogu.com.cn/record/227708775)。完结撒花！
