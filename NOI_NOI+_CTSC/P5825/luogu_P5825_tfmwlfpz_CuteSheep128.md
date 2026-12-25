代码很简单，但是推式子真的长，而且 Karry 的推的过程~~难懂~~太强了，上面其他的都是用生成函数大法搞的。

决定写一篇关于卡巨佬的题解的人话翻译。

## $\texttt{Worpitzky}$ 恒等式

我们称长度为 $n$ 且有 $k$ 个上升的排列的个数为欧拉数（$\texttt{Eulerian Number}$）$\left\langle\begin{matrix}n\\k\end{matrix}\right\rangle$。

~~也就说本题我们可以取个新名字：欧拉数·行。~~

我们考虑如何做这玩意。

考虑 DP，我们假设前 $n-1$ 个已经排好了，我们要是插一个 $n$ 进去会发生什么呢，假设插入后有 $k$ 个升高。

1. 插在最后面不产生升高，这种情况有 $\left\langle\begin{matrix}n-1\\k\end{matrix}\right\rangle$ 种。

1. 插在最前面产生了一个升高，即为 $\left\langle\begin{matrix}n-1\\k-1\end{matrix}\right\rangle$。

1. 插在中间第 $i$ 位后面且 $P_i<P_{i+1}$ 那么他阻断了一个升高，有多出了一个，这种位置共有 $k$ 个，贡献为 $k\left\langle\begin{matrix}n-1\\k\end{matrix}\right\rangle$。

1. 插在中间第 $i$ 位后面且 $P_i>P_{i+1}$ 那么多出了一个，这种位置共有 $n-k-1$ 个，贡献为 $(n-k-1)\left\langle\begin{matrix}n-1\\k-1\end{matrix}\right\rangle$。

我们就得到了一个递推式：

$$\left\langle\begin{matrix}n\\k\end{matrix}\right\rangle=(k+1)\left\langle\begin{matrix}n-1\\k\end{matrix}\right\rangle+(n-k)\left\langle\begin{matrix}n-1\\k-1\end{matrix}\right\rangle$$

~~洛谷的 $\KaTeX$ 什么时候可以修修了，一个欧拉数要拿矩阵格式表示！~~

这样我们就有了一个 $n^2$ 的做法，~~获得了整整 $0$ 分！~~

我们现在来证一个恒等式，叫 $\texttt{Worpitzky}$ 恒等式。

$$x^n=\sum_{i}\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i}n$$

先做点小体操来证这个小等式：

$$x\binom {x+k}n=(k+1)\binom{x+k}{n+1}+(n-k)\binom{x+k+1}{n+1}$$

非常显然，展开就是答案。

那我们就开始证明吧！数学归纳法，启动！

显然 $n=0$ 时显然成立。

$$\begin{aligned}
 x^{n+1}&=\sum_i \left\langle\begin{matrix}n\\i\end{matrix}\right\rangle x\binom{x+i}n\\
&=\sum_i \left\langle\begin{matrix}n\\i\end{matrix}\right\rangle ((i+1)\binom{x+i}{n+1}+(n-i)\binom{x+k+1}{n+1})\\
\end{aligned}$$

我们还是写上上下界比较好，同时拆开：

$$x^{n+1}=\sum_{i=0}^{n}\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle (i+1)\binom{x+i}{n+1}+\sum_{i=0}^n\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle(n-i)\binom{x+i+1}{n+1}$$

好像不行了，我们要有双向搜索的思想看看我们的目标：

$$\begin{aligned}\sum^{n+1}_{i=0}\left\langle\begin{matrix}n+1\\i\end{matrix}\right\rangle\binom{x+i}{n+1}&=\sum^{n+1}_{i=0}((i+1)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle+(n-i-1)\left\langle\begin{matrix}n\\i-1\end{matrix}\right\rangle)\binom{x+i}{n+1}\\
&=\sum^{n+1}_{i=0}(i+1)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i}{n+1}+\sum^{n+1}_{i=0}(n-i-1)\left\langle\begin{matrix}n\\i-1\end{matrix}\right\rangle\binom{x+i}{n+1}\\
&=\sum^{n+1}_{i=0}(i+1)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i}{n+1}+\sum^{n}_{i=-1}(n-i)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i+1}{n+1}\\
&=\sum^{n}_{i=0}(i+1)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i}{n+1}+\sum^{n}_{i=0}(n-i)\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i+1}{n+1}
\end{aligned}$$

就证完了。

## 继续推式子

学过有限微积分的都知道，有：

$$\Delta(\binom{x+k}n)=\binom{x+k}{n-1}$$

多做几次差分得到：

$$\Delta^m(\binom{x+k}n)=\binom{x+k}{n-m}$$

我们得到了：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{x+i}{n-m}=\Delta^m(x^n)=\sum_{i=0}^n\binom{m}i(x+i)^n(-1)^{m-i}$$

我们又知道：

$$m!\begin{Bmatrix}n\\m\end{Bmatrix}=\sum_i\binom mii^n(-1)^{n-i}$$

设 $x=0$ 有：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{i}{n-m}=m!\begin{Bmatrix}n\\m\end{Bmatrix}$$

接下来非常关键，也是我百思不得其解，思考了很久的一步：

对 $m$ 求和得到：

$$\sum_m\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\binom{i}{n-m}=\sum_mm!\begin{Bmatrix}n\\m\end{Bmatrix}$$

乘上 $y^{n-m}$ 得到：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle\sum_my^{n-m}\binom{i}{n-m}=\sum_my^{n-m}m!\begin{Bmatrix}n\\m\end{Bmatrix}$$

套二项式定理：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle(1+y)^i=\sum_my^{n-m}m!\begin{Bmatrix}n\\m\end{Bmatrix}$$

代换 $x=y+1$：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle x^i=\sum_mm!\begin{Bmatrix}n\\m\end{Bmatrix}(x-1)^{n-m}$$

考虑将他看成关于 $x$ 的多项式，对于右边我们对于每个 $m$ 算出 $x^i$ 的系数加一起即可，显然套二项式定理得到：

$$\sum_i\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle x^i=\sum_i\sum_mm!\begin{Bmatrix}n\\m\end{Bmatrix}\binom{n-m}{i}(-1)^{n-m-i}x^i$$

提取出系数得到：

$$\left\langle\begin{matrix}n\\k\end{matrix}\right\rangle=\sum_ii!\begin{Bmatrix}n\\i\end{Bmatrix}\binom{n-i}{k}(-1)^{n-i-k} $$

哇！！！好简洁的形式啊！！

拆开变成一个卷积形式：

$$\left\langle\begin{matrix}n\\k\end{matrix}\right\rangle=\sum_ii!\begin{Bmatrix}n\\i\end{Bmatrix}\frac{(n-i)!}{k!(n-i-k)!}(-1)^{n-i-k} $$

写好看点：

$$k!\left\langle\begin{matrix}n\\k\end{matrix}\right\rangle=\sum_i(i!\begin{Bmatrix}n\\i\end{Bmatrix}(n-i)!)\frac{(-1)^{n-(i+k)}}{(n-(i+k))!} $$

令 $f_i=i!\left\langle\begin{matrix}n\\i\end{matrix}\right\rangle,g_i=i!(n-i)!\begin{Bmatrix}n\\i\end{Bmatrix},h_i=\frac{(-1)^i}{(n-i)!}$

那么有：

$$f_k=\sum_ig_kh_{i+k}$$

令 $h'_i=h_{n-i}$，即翻转一遍：

$$\sum_ig_kh'_{k-i}=\sum_ig_kh_{{n-k+i}}=f_{n-k}$$

思路很明显了，求出 $g_i,h_i$，将 $h$ 翻转后与 $g$ 做卷积，然后再翻转一遍就是答案，对于那个第二类斯特林数，我们套[第二类斯特林数·行](https://www.luogu.com.cn/problem/P5395)就行了。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=998244353,g=3,ing=(mod+1)/3;
ll fpow(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int n;
int lim=1,k=0;
ll a[800005],b[800005],fac[800005],rev[800005];
ll g1[800005],h[800005];
void ntt(ll *a,int n,int f){
	for(int i=0;i<n;i++)if(i<rev[i])swap(a[i],a[rev[i]]);
	for(int h=1;h<n;h<<=1){
		long long wn=fpow((f==1)? g:ing,(mod-1)/(h<<1));
		for(int i=0;i<n;i+=(h<<1)){
			long long w=1;
			for(int j=0;j<h;j++,w=(wn*w)%mod){
				long long x=a[i+j],y=w*a[i+j+h]%mod;
				a[i+j]=(x+y)%mod;
				a[i+j+h]=(x-y+mod)%mod;
			}
		}
	}
	if(f==-1){
		long long inv=fpow(n,mod-2);
		for(int i=0;i<n;i++)a[i]=a[i]*inv%mod;
	}
}
int main(){
	cin>>n;
	while(lim<=(n<<1)){
		lim<<=1;
		k++;
	}
	fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	for(int i=0;i<=n;i++){
		a[i]=fpow(i,n)*fpow(fac[i],mod-2)%mod;
		b[i]=fpow(fac[i],mod-2);
		if(i&1)b[i]=mod-b[i];
	}
	for(int i=1;i<lim;i++)rev[i]=(rev[i>>1]>>1)|((i&1)<<(k-1));
	ntt(a,lim,1);
	ntt(b,lim,1);
	for(int i=0;i<lim;i++)a[i]=a[i]*b[i]%mod;
	ntt(a,lim,-1);
	for(int i=0;i<=n;i++)g1[i]=a[i]*fac[i]%mod*fac[n-i]%mod;
	for(int i=0;i<=n;i++){
		h[i]=fpow(fac[n-i],mod-2);
		if((n-i)&1)h[i]=mod-h[i];
	}
	for(int i=0;i<=(n>>1);i++)swap(h[i],h[n-i]);
	ntt(g1,lim,1);
	ntt(h,lim,1);
	for(int i=0;i<lim;i++)g1[i]=g1[i]*h[i]%mod;
	ntt(g1,lim,-1);
	for(int i=0;i<=(n>>1);i++)swap(g1[i],g1[n-i]);
	for(int i=0;i<=n;i++){
		cout<<fpow(fac[i],mod-2)*g1[i]%mod<<" ";
	}
}
```
