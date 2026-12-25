## 一.题意简述

题面非常清楚，不再过多赘述。

## 二.思路简析

为方便叙述，以下设 $k$ 为 $2^n$，$p$ 为 $998244353$。

首先，我们把原序列 $a$ 看成一个向量

$$
\vec{a}=
\begin{pmatrix}
a_0\\
a_1\\
\vdots\\
a_{k-1}
\end{pmatrix}
$$

这样，我们就可以把对原序列 DFT 的过程看成一个矩阵和向量相乘。那么根据矩阵乘法的定义，得到的新向量的第 $i$ 个元素就是矩阵的第 $i$ 行表示的向量与向量 $\vec{a}$ 的点积。

若设这个矩阵为 $V$，那么

$$
V=
\begin{bmatrix}
1&1&1&1&\cdots&1\\
1&w&w^2&w^3&\cdots&w^{k-1}\\
1&w^2&w^4&w^6&\cdots&w^{2(k-1)}\\
1&w^3&w^6&w^9&\cdots&w^{3(k-1)}\\
\vdots&\vdots&\vdots&\vdots&\ddots&\vdots\\
1&w^{k-1}&w^{2(k-1)}&w^{3(k-1)}&\cdots&w^{(k-1)(k-1)}
\end{bmatrix}
$$

也就是 $V_{i,j}=w^{ij}$。

那么题目所求就是

$$
A=\mathrm{DFT}^k(a)=V^k\times \vec{a}
$$

想要求出 $V^k$，我们先~~猜测~~需要计算 $V^2$。

根据矩阵乘法的定义

$$
V_{i,j}^{2}=\sum_{l=0}^{k-1} V_{i,l}\times V_{l,j}
$$

把$V_{i,j}=w^{ij}$ 带入，得

$$
\begin{aligned}
V_{i,j}^{2}
&=\sum_{l=0}^{k-1} w^{il}\times w^{lj}\\
&=\sum_{l=0}^{k-1} w^{il+lj}\\
\end{aligned}
$$

接下来分类讨论。

当 $k\mid i+j$ 时，因为 $0\le i+j\le 2k-2$，所以这种情况下，$i+j$ 只能等于 $0$ 或 $k$。

当 $i+j=0$ 时

$$
\begin{aligned}
\sum_{l=0}^{k-1} w^{il+lj}&=
\sum_{l=0}^{k-1} w^{0}\\
&=\sum_{l=0}^{k-1}1\\
&=k
\end{aligned}
$$

当 $i+j=k$ 时

$$
\sum_{l=0}^{k-1} w^{il+lj}=\sum_{l=0}^{k-1} w^{lk}
$$

将 $w\equiv 3^{\frac{p-1}{k}}\pmod p$ 带入，得 $w^{lk}=3^{(p-1)l}$。

根据费马小定理，对于任意正整数 $a$ 和质数 $p$，都有 $a^{p-1}\equiv 1\pmod p$。所以 

$$
\begin{aligned}
3^{(p-1)l}&\equiv 1^l\\
&\equiv 1\pmod p
\end{aligned}
$$

则

$$\sum_{l=0}^{k-1} w^{il+lj}=\sum_{l=0}^{k-1}1=k$$

当 $k\nmid i+j$ 时，可以将 $w^{i+j}$ 提出，得

$$
\sum_{l=0}^{k-1} w^{il+lj}=
w^{i+j}\sum_{l=0}^{k-1} w^{l}\\
$$

根据等比序列求和公式

$$
w^{i+j}\sum_{l=0}^{k-1} w^{l}=w^{i+j}\frac{w^k-1}{w-1}
$$

将 $w\equiv 3^{\frac{p-1}{k}}\pmod p$ 带入，得

$$
\begin{aligned}
w^k-1&=3^{p-1}-1\\
&\equiv 1-1\\
&\equiv 0\pmod p
\end{aligned}
$$

所以原式的值恒为 $0$。

将刚才的结论转换回矩阵，得

$$
V^2=
\begin{bmatrix}
k&0&0&0&\cdots&0\\
0&0&0&0&\cdots&k\\
0&0&0&0&\cdots&0\\
\vdots&\vdots&\vdots&\vdots&\ddots&\vdots\\
0&0&0&k&\cdots&0\\
0&0&k&0&\cdots&0\\
0&k&0&0&\cdots&0\\
\end{bmatrix}
$$

经过观察不难发现，一个向量乘 $V^2$ 就相当于把所有数都乘 $k$ 再把后 $k-1$ 位翻转。

所以一个向量乘 $V^4$ 就相当于把所有数都乘 $k^2$。（因为后面的 $k-1$ 位经过了两次翻转，相当于没变。）

所以只需要在数据输入后将所有数乘 $(n^{2})^{\lfloor\frac{k}{4}\rfloor}$ 并将 $k$ 对 $4$ 取模，剩下小于 $3$ 次变换直接用 NTT 模拟即可。

## 三.代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=8e6+10;
const ll mod=998244353,G=3,Gi=332748118;
ll n,k;
ll a[N],b[N];
ll order[N];
inline void get_order(ll n){
	ll p=0,d=n>>1;
	order[p++]=0,order[p++]=d;
	for(int i=2;i<=n;i<<=1){
		d>>=1;
		for(int j=0;j<i;j++) order[p++]=order[j]|d;
	}
	return;
}
inline ll ksm(ll a,ll b,ll p){
	ll res=1;
	while(b){
		if(b&1) res=res*a%p;
		a=a*a%p;
		b>>=1;
	}
	return res;
}
inline void NTT(ll a[],ll n,ll type){
	for(int i=0;i<n;i++) if(i<order[i]) swap(a[i],a[order[i]]);
	for(int mid=1;mid<=(n>>1);mid<<=1){
		ll len=mid<<1;
		ll Wn=ksm(type==1?G:Gi,(mod-1)/len,mod);
		for(int l=0;l<n;l+=len){
			ll w=1;
			for(int p=0;p<mid;p++,w=w*Wn%mod){
				ll le=l+p,ri=l+mid+p;
				ll x=a[le],y=w*a[ri]%mod;
				a[le]=(x+y)%mod,a[ri]=(x-y+mod)%mod;
			}
		}
	}
	if(type==-1){
		ll inv=ksm(n,mod-2,mod);
		for(int i=0;i<n;i++) a[i]=a[i]*inv%mod;
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	n=(1<<n);
	for(int i=0;i<n;i++) cin>>a[i];
	ll m=(k/4)*2;
	k%=4;
	for(int i=0;i<n;i++) a[i]=a[i]*ksm(n,m,mod)%mod;
	get_order(n);
	while(k--) NTT(a,n,1);
	for(int i=0;i<n;i++) cout<<a[i]%mod<<' ';
	return 0;
}
```
