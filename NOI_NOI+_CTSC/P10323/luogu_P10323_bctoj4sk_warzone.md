题意较长，就不放了。

-----------------------------------------------------------------

首先考虑在 $v_1,v_2,\cdots,v_n$ 确定时 $\operatorname{RSS}$ 的最小值。将

$$\mathrm{RSS}=\sum_{k=1}^n(ad_k+b-v_k)^2$$

分别对 $a,b$ 求偏导，得到其取最小值的条件

$$
\begin{cases}
	\dfrac{\partial\mathrm{RSS}}{\partial a}=\displaystyle\sum_{k=1}^n2(ad_k+b-v_k)d_k=0\\
	\dfrac{\partial\mathrm{RSS}}{\partial b}=\displaystyle\sum_{k=1}^n2(ad_k+b-v_k)=0
\end{cases}
$$

也即

$$
\begin{bmatrix}
	\displaystyle\sum_{k=1}^nd_k^2&\displaystyle\sum_{k=1}^nd_k\\
	\displaystyle\sum_{k=1}^nd_k&n\\
\end{bmatrix}{a\brack b}=
\begin{bmatrix}
\displaystyle\sum_{k=1}^nd_kv_k\\
\displaystyle\sum_{k=1}^nv_k
\end{bmatrix}
$$

该式两边同除以 $n$，得

$$
\begin{bmatrix}
	^{}\overline{d^2}&\overline{d}^{^{}}\\
	\overline{d}&1
\end{bmatrix}{a\brack b}=
\begin{bmatrix}
\overline{dv}\\\overline{v}
\end{bmatrix}
$$

解得

$$
a=\dfrac{\overline{dv}-\overline{d}\overline{v}}{\overline{d^2}-\overline{d}^2},
b=\dfrac{\overline{d^2}\overline{v}-\overline{d}^{}\overline{dv}}{\overline{d^2}-\overline{d}^2}\qquad(1)
$$

而

$$
\mathrm{RSS}=\sum_{k=1}^n(a^2d_k^2+b^2+v_k^2-2abd_k-2ad_kv_k-2bv_k)\\
=a^2\sum_{k=1}^nd_k^2+nb^2+\sum_{k=1}^nv_k^2-2ab\sum_{k=1}^nd_k-2a\sum_{k=1}^nd_kv_k-2b\sum_{k=1}^nv_k\\
=n\left(a^2\overline{d^2}+b^2+\overline{v^2}-2ab\overline{d}-2a\overline{dv}-2b\overline{v}\right)
$$

代入 $(1)$，化简得

$$
\min\mathrm{RSS}=n\left(\overline{v^2}-\overline{v}^2-\dfrac{(\overline{dv}-\overline{d}\overline{v})^2}{\overline{d^2}-\overline{d}^2}\right)
$$

----------------------------------------------------

接下来计算 $\min\mathrm{RSS}$ 的期望。由于

$$
\min\mathrm{RSS}=n\left(\dfrac{1}{n}\sum_kv_k^2-\dfrac{1}{n^2}\sum_{i,j}v_kv_j-\dfrac{\left(\displaystyle\dfrac{1}{n}\sum_{k}d_kv_k-\dfrac{1}{n}\sum_k\overline{d}v_k\right)^2}{\overline{d^2}-\overline{d}^2}\right)\\
=\sum_k v_k^2-\dfrac{1}{n}\sum_{i,j}v_iv_j-n\dfrac{\dfrac{1}{n^2}\left(\displaystyle\sum_k(d_k-\overline{d})v_k\right)^2}{\overline{d^2}-\overline{d}^2}\\
=\sum_{k}\left(1-\dfrac{1}{n}\right)v_k^2-\dfrac{1}{n}\sum_{i\not=j}v_iv_j-\dfrac{\displaystyle\sum_{i,j}(d_i-\overline{d})(d_j-\overline{d})v_iv_j}{n(\overline{d^2}-\overline{d}^2)}\\
=\sum_{k}\left(1-\dfrac{1}{n}\right)v_k^2-\dfrac{1}{n}\sum_{i\not=j}v_iv_j-\dfrac{\displaystyle\sum_{i\not=j}(d_i-\overline{d})(d_j-\overline{d})v_iv_j+\sum_k(d_k-\overline{d})^2v_k^2}{\displaystyle\sum_k(d_k-\overline{d})^2}
$$

故

$$
\mathbb{E}(\min\mathrm{RSS})=\sum_{k}\left(1-\dfrac{1}{n}\right)\mathbb{E}(v_k^2)-\dfrac{1}{n}\sum_{i\not=j}\mathbb{E}(v_i)\mathbb{E}(v_j)-\dfrac{\displaystyle\sum_{i\not=j}(d_i-\overline{d})(d_j-\overline{d})\mathbb{E}(v_i)\mathbb{E}(v_j)+\sum_k(d_k-\overline{d})^2\mathbb{E}(v_k^2)}{\displaystyle\sum_k(d_k-\overline{d})^2}\\
=\sum_{k}\left(1-\dfrac{1}{n}\right)\mathbb{E}(v_k^2)-\dfrac{1}{n}\left(\sum_{k}\mathbb{E}(v_k)\right)^2+\dfrac{1}{n}\sum_k\mathbb{E}^2(v_k)-\dfrac{\displaystyle\left(\sum_k(d_k-\overline{d})\mathbb{E}(v_k)\right)^2+\sum_k(d_k-\overline{d})^2(\mathbb{E}(v_k^2)-\mathbb{E}^2(v_k))}{\displaystyle\sum_k(d_k-\overline{d})^2}
$$

而由等差数列求和公式和平方和公式可得

$$
\mathbb{E}(v_i)=\dfrac{1}{r_i-l_i+1}\sum_{k=l_i}^{r_i}k=\dfrac{l_i+r_i}{2}\\
\mathbb{E}(v_i^2)=\dfrac{1}{r_i-l_i+1}\sum_{k=l_i}^{r_i}k^2=\dfrac{1}{6}(2r_i^2+2l_ir_i+2l_i^2+r_i-l_i)
$$

$\forall k\in[1,n]\cap\N$，计算出 $\mathbb{E}(v_i),\mathbb{E(v_i^2)}$ 后，即可计算出 $\mathbb{E}(\min\mathrm{RSS})$。

时间复杂度 $\Theta(n)$。

---------------------------

### Code（97ms,6.33MB）

```cpp
/*
this code is made by warzone
2024.4.11 16:42
*/
#include<stdio.h>
typedef unsigned long long ull;
typedef unsigned int word;
struct READ{//快读
	char c;
	inline READ(){c=getchar();}
	template<typename type>
	inline READ& operator >>(type& num){
		for(;'0'>c||c>'9';c=getchar());
		for(num=0;'0'<=c&&c<='9';c=getchar())
			num=num*10+(c-'0');
		return *this;
	}
}cin;
const word mod=998244353;
constexpr word qpow(word a,word b){
	word ans=1;
	for(;b;b>>=1){
		if(b&1) ans=1ull*ans*a%mod;
		a=1ull*a*a%mod;
	}
	return ans;
}
const word ni6=qpow(6,mod-2),ni2=qpow(2,mod-2);
word n,d[1<<19],Ev[1<<19],Ev2[1<<19];
int main(){
	cin>>n;
	const word nin=qpow(n,mod-2);
	ull _d=0;
	for(word i=1,l,r;i<=n;++i){
		cin>>d[i]>>l>>r;
		Ev[i]=1ull*ni2*(l+r)%mod;
		Ev2[i]=(2ull*r*r+2ull*l*r+2ull*l*l+r-l)%mod*ni6%mod;
		_d+=d[i];
	}
	_d=_d%mod*nin%mod;
	ull ans=0;
	for(word i=1;i<=n;++i){
		d[i]+=mod-_d;
		ans+=1ull*d[i]*Ev[i]%mod;
	}
	ans%=mod,ans=ans*ans%mod;
	ull Dd=0;
	for(word i=1;i<=n;++i){
		d[i]=1ull*d[i]*d[i]%mod,Dd+=d[i];
		ans+=(1ull*(mod-Ev[i])*Ev[i]%mod+Ev2[i])%mod*d[i]%mod;
	}
	ans=ans%mod*qpow(mod-(Dd%mod),mod-2);
	ull sumE=0;
	for(word i=1;i<=n;++i){
		ans+=(1ull+mod-nin)*Ev2[i]%mod+1ull*nin*Ev[i]%mod*Ev[i]%mod;
		sumE+=Ev[i];
	}
	sumE%=mod;
	ans=ans%mod+1ull*nin*(mod-sumE)%mod*sumE%mod;
	printf("%llu",ans%mod);
	return 0;
}
```
