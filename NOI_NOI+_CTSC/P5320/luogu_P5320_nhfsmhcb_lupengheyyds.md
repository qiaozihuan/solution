# P5320 勘破神机

> 推式子。

不难发现：

$$
ans2=\dfrac1{r-l+1}\sum_{n=l}^r{fib_n\choose k}\\
ans3=\dfrac1{r-l+1}\sum_{n=l}^r{g_n\choose k}\\
其中g_n=\left\{\begin{aligned}
&0&&2\!\!\!\not|n\\
&3g_{n-2}+2\sum_{i=1}^{\frac n2-2}g_i=4g_{n-2}-g_{n-4}&&2|n
\end{aligned}\right.
$$

发现对于 $ans2,ans3$ 的计算都是因为 $[l,r] $ 的范围太大了，于是考虑推式子，改变循环变量。

### 前置知识：

$$
m^n=\sum_{i=0}^n\begin{Bmatrix}n\\i\end{Bmatrix}m^{\underline i}
$$

根据斯特林反演，有：

$$
m^{\underline n}=\sum_{i=0}^n(-1)^{n-i}\begin{bmatrix}n\\i\end{bmatrix}m^i
$$

这是在普通幂与下降幂之间转换的好手。

### 考虑 $ans2$

$$
\def\s#1#2{\begin{bmatrix}#1\\#2\end{bmatrix}}
\begin{aligned}
ans2&=\dfrac1{r-l+1}\sum_{n=l}^r{fib_n\choose k}\\
&=\dfrac1{(r-l+1)k!}\sum_{n=l}^rfib_n^{\underline k}\\
&=\dfrac1{(r-l+1)k!}\sum_{n=l}^r\sum_{i=0}^k(-1)^{k-i}\s kifib_n^i\\
记res2&=(r-l+1)k!,A=\frac{1+\sqrt 5}2,B=\frac{1-\sqrt 5}2\\
\because fib_n&=\frac1{\sqrt 5}(A^{n+1}-B^{n+1})\\
\therefore res2&=\sum_{n=l}^r\sum_{i=0}^k(-1)^{k-i}\s ki5^{-\frac i2}(A^{n+1}-B^{n+1})^i\\
&=\sum_{i=0}^k(-1)^{k-i}\s ki5^{-\frac i2}\sum_{j=0}^i{i\choose j}(-1)^j\sum_{n=l}^r(A^{i-j}B^j)^{n+1}\\
令 t&=A^{i-j}B^j\\
res2&=\sum_{i=0}^k(-1)^{k-i}\s ki5^{-\frac i2}\sum_{j=0}^i{i\choose j}(-1)^j\frac{t^{r+2}-t^{l+1}}{t-1}\\
\end{aligned}
$$

注意最后特判 $t=1$。于是 $\mathcal O(k^2\log r)$ 可做，但这里出现了 $\sqrt5$，在模 $998244353$ 的意义下不存在。不过我们知道最终结果是一个整数。于是可以新定义复数，使用 $a+bi,i=\sqrt 5$ 的形式表示，其运算与复数运算类似。

### 考虑 $ans3$

如果要使用与上述类似的方法，首先肯定要找到 $g_n$ 的通项。这里我使用了生成函数的方法。这里令 $g_i$ 表示原先的 $g_{2i}$ 方便表示。

令 $G(x)=\sum_{i}g_ix^i$，有：

$$
\begin{aligned}
G(x)&=\sum_{i=2}^{\infin}(4g_{i-1}-g_{i-2})x^i+1+3x\\
&=4x\sum_ig_ix^i-x^2\sum_ig_ix^i+1-x\\
&=4xG(x)-x^2G(x)+1-x\\
\therefore G(x)&=\frac{1-x}{x^2-4x+1}\\
&=\frac{\frac{\sqrt3-1}{2\sqrt3}}{1-(2-\sqrt3)x}+\frac{\frac{\sqrt3+1}{2\sqrt3}}{1-(2+\sqrt3)x}\\
&=\sum_i(\frac{\sqrt3-1}{2\sqrt3}(2-\sqrt3)^i+\frac{\sqrt3+1}{2\sqrt3}(2+\sqrt3)^i)x^i
\end{aligned}

$$

所以 $g_n=\frac{\sqrt3-1}{2\sqrt3}(2-\sqrt3)^n+\frac{\sqrt3+1}{2\sqrt3}(2+\sqrt3)^n$。

令 $x=\frac{\sqrt3-1}{2\sqrt3},y=\frac{\sqrt3+1}{2\sqrt3},A=(2-\sqrt3),B=(2+\sqrt3)$。

$g_n=xA^n+yB^n$，于是可以使用类似的方法做出这道题。

总复杂度：$\mathcal O(k^2\log r)$。

## 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD=998244353,KK=505;
int s[KK][KK],c[KK][KK],fac[KK];
template<typename T>T QP(T a,int b);
inline int Sign(int x){
	if(x&1)return -1;
	return 1;
}
inline int Mod(int x){
	return (x%MOD+MOD)%MOD;
}
template<int I>
struct Complex{
	int a,b;
	Complex operator+(const Complex &tmp)const{
		return {(a+tmp.a)%MOD,(b+tmp.b)%MOD};
	}
	Complex operator-(const Complex &tmp)const{
		return {Mod(a-tmp.a),Mod(b-tmp.b)};
	}
	Complex operator-(const int &tmp)const{
		return {(a-tmp)%MOD,b};
	}
	Complex operator*(const Complex &tmp)const{
		int c=tmp.a,d=tmp.b;
		return {(a*c%MOD+I*b*d%MOD)%MOD,(a*d%MOD+b*c%MOD)%MOD};
	}
	Complex operator*(const int&tmp)const{
		return {a*tmp%MOD,b*tmp%MOD};
	}
	Complex operator%(const int&p){
		return {a%p,b%p};
	}
	Complex operator/(const Complex &tmp)const{
		int c=tmp.a,d=tmp.b;
		int inv=QP(Mod(c*c%MOD-I*d*d%MOD),MOD-2);
		assert(inv);
		return {Mod(a*c%MOD-I*b*d%MOD)*inv%MOD,Mod(b*c%MOD-a*d%MOD)*inv%MOD};
	} 
};
void Eps(long long&x){x=1;}
template<int I>void Eps(Complex<I> &x){x={1,0};}
template<typename T>
T QP(T a,int b){
	T c;Eps(c);a=a%MOD;
	for(;b;b>>=1){
		if(b&1)c=c*a%MOD;
		a=a*a%MOD;
	}
	return c;
}
namespace Work1{
	typedef Complex<5ll> Comp;
	int main(){
		int inv5=QP(5ll,MOD-2),inv2=QP(2ll,MOD-2);
		Comp A={inv2,inv2},B={inv2,-inv2};
		int l,r,k;cin>>l>>r>>k;
		int tmp=QP(fac[k],MOD-2)%MOD*QP(r-l+1,MOD-2)%MOD;
		Comp ans={0,0};
		for(int i=0;i<=k;i++){
			Comp tmp,rek={0,0};
			if(i%2==0)tmp={Sign(k+i)*s[k][i]*QP(inv5,i/2)%MOD,0};
			else tmp={0,Sign(k+i)*s[k][i]*QP(inv5,i/2+1)%MOD};
			for(int j=0;j<=i;j++){
				Comp res={Sign(j)*c[i][j]%MOD,0};
				Comp t=QP(A,i-j)*QP(B,j);t.a=Mod(t.a),t.b=Mod(t.b);
				Comp u;
				if(t.a!=1||t.b!=0)u=(QP(t,r+2)-QP(t,l+1))/(t-1);//注意t=1时等比数列求和公式不适用 
				else u=(Comp){(r-l+1)%MOD,0};//注意取模 
				rek=rek+res*u;
			}
			ans=ans+tmp*rek;
		}
		return Mod(ans.a*tmp%MOD);
	}
}
namespace Work2{
	typedef Complex<3ll> Comp;
	int main(){
		int inv3=QP(3ll,MOD-2),inv2=QP(2ll,MOD-2),inv6=QP(6ll,MOD-2);
		Comp x={inv2,-inv6},y={inv2,inv6},A={2,-1},B={2,1};
		int l,r,k;cin>>l>>r>>k;
		int tmp=QP(fac[k],MOD-2)%MOD*QP(r-l+1,MOD-2)%MOD;
		r=r/2,l=(l+1)/2;
		if(l>r)return 0;
		Comp ans={0,0};
		for(int i=0;i<=k;i++){
			Comp tmp={Sign(k+i)*s[k][i],0},rek={0,0};
			for(int j=0;j<=i;j++){
				Comp res=QP(x,i-j)*QP(y,j)*c[i][j];
				Comp t=QP(A,i-j)*QP(B,j);t.a=Mod(t.a),t.b=Mod(t.b);
				Comp u;
				if(t.a!=1||t.b!=0)u=(QP(t,r+1)-QP(t,l))/(t-1);
				else u=(Comp){(r-l+1)%MOD,0};
				rek=rek+res*u;
			}
			ans=ans+tmp*rek;
		}
		return Mod(ans.a*tmp%MOD);
	}
}
signed main(){
	int T,m;cin>>T>>m;
	fac[0]=1;for(int i=1;i<=501;i++)fac[i]=1ll*fac[i-1]*i%MOD;
	s[0][0]=1;
	for(int i=1;i<=501;i++)
		for(int j=1;j<=i;j++)
			s[i][j]=(s[i-1][j-1]+1ll*s[i-1][j]*(i-1)%MOD)%MOD;
	c[0][0]=1;
	for(int i=1;i<=501;i++){
		c[i][0]=1;
		for(int j=1;j<=i;j++)c[i][j]=(c[i-1][j-1]+c[i-1][j])%MOD;
	}
	while(T--){
		if(m==2)cout<<Work1::main()<<"\n";
		else cout<<Work2::main()<<"\n";
	}
	return 0;
}
```
