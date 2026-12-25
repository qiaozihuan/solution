## 算法介绍

前置知识：[P3803 【模板】多项式乘法（FFT）](/problem/P3803)

题目给定一个了 $F(x)$，你需要求出一个 $G(x)$，满足 $F(x) G(x) \equiv 1 \pmod{x^n}$。

值得注意的是，$\frac{1}{F(x)}$ 是一个无穷项的多项式，是求不出来的。只能求出对 $x^n$ 取模的结果，也就是说 $F(x)G(x)$ 这个多项式只保留前 $n$ 次项是 $1$。

考虑使用牛顿迭代。构造函数 $H(x,y) = \frac{1}{y} - F(x)$，设 $G_n(x)$ 是满足 $F(x)$ 在模 $x^n$ 意义下的逆，套用牛顿迭代公式：

$$G_{2n} (x) = G_n (x) - \frac{H(x, G_n(x))}{\frac{\partial H}{\partial G_n(x)} (x, G_n(x))}$$

$$G_{2n} (x) = G_n (x) - \frac{\frac{1}{G_n(x)} - F(x)}{- \frac{1}{G_n^2(x)}}$$

$$G_{2n} (x) = 2G_n (x) - G^2_n (x) F(x)$$

对于初始条件 $G_0(x)$，此时只需要考虑常数，直接对单个数求逆元即可。

## 正确性证明

由牛顿迭代可知正确性成立。

多项式乘法使用 NTT 实现，$T(n) = T(\frac{n}{2}) + O(n \log n)$，根据主定理可知总时间复杂度 $O(n \log n)$。 

## 代码实现

不建议使用递归写法。初始化令 $G_0(x) = a_0 ^ {-1}$（$a_0$ 为题目中 $F(x)$ 的常数项），一直**倍增**，从 $G_{\frac{i}{2}} (x)$ 计算出 $G_{i} (x)$，直到 $i \ge n$，此时项数够了，输出答案即可。

数组多开一点，防止 NTT 的时候越界了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int R=1000000, M=998244353;
int n,m,a[R],b[R],b2[R],N,lgN,rev[R];
int tmp[R];
int pow(int x, int y) {
	int r=1;
	while(y) {
		if(y&1) r=1ll*r*x%M;
		x=1ll*x*x%M;
		y>>=1;
	}
	return r;
}
void ntt(int *x, int op) {
	for(int i=0; i<N; i++)
		if(rev[i]<i)
			swap(x[rev[i]],x[i]);
	for(int i=2; i<=N; i<<=1) {
		int wn=pow(3,(M-1)/i), h=i>>1;
		for(int j=0; j<N; j+=i) {
			int w=1;
			for(int k=j; k<j+h; k++,w=1ll*w*wn%M) {
				int u=x[k], v=1ll*x[k+h]*w%M;
				x[k]=(u+v)%M, x[k+h]=(u-v+M)%M;
			}
		}
	}
	if(op==-1) {
		int invn=pow(N,M-2);
		for(int i=0; i<N; i++) x[i]=1ll*x[i]*invn%M;
		reverse(x+1,x+N);
	}
}
void ATRI() {
	b[0]=pow(a[0],M-2);
	for(int i=1; i<2*n; i<<=1) {
		// 从 i/2 次推到 i 次
		// b2 = 2 * b - a * b * b
		for(int j=0; j<=i/2; j++) b2[j]=2*b[j]%M;

		N=1, lgN=0;
		while(N<=3*i) N<<=1, lgN++;
		for(int j=1; j<N; j++) rev[j]=(rev[j>>1]>>1)|((j&1)<<lgN-1);
		// 用不到的地方要清空
		for(int j=i/2+1; j<N; j++) b[j]=0;
		for(int j=0; j<=i; j++) tmp[j]=a[j];
		for(int j=i+1; j<N; j++) tmp[j]=0;
		ntt(tmp,1), ntt(b,1);
		for(int j=0; j<N; j++) b[j]=1ll*tmp[j]*b[j]%M*b[j]%M;
		ntt(b,-1);
		for(int j=0; j<N; j++) b[j]=(b2[j]-b[j]+M)%M;
	}
	for(int i=0; i<=n; i++) cout<<b[i]<<' ';
	cout<<'\n';
}
int main() {
//	freopen("P4238_16.in","r",stdin);
	cin>>n, n--;
	for(int i=0; i<=n; i++) cin>>a[i];
	ATRI();
	return 0;
}
```
