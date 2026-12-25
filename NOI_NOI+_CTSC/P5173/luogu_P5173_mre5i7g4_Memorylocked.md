~~（这种做法还是太高级了，窝学了好长时间，建议还是用分治fft或MTT吧）~~

## 思路

设 $f(t)$ 表示球从 pG（1 号同学）手里出发，恰好传了 $t$ 次后回到 pG 手里的方案数。题目要求的答案就是 $f(m) \bmod 10^9+7$。

先考虑环上的 DP。令 $dp_t(i)$ 表示传了 $t$ 次后球停在位置 $i$ 的方案数，则每个位置只能把球传给左右两个同学：
$$
dp_t(i) = dp_{t-1}\big((i-1)\bmod n\big) + dp_{t-1}\big((i+1)\bmod n\big)
$$

注意到直接递推是 $O(nm)$，而 $m \le 10^9$，显然不行。关键观察：$\{f(t)\}$ 是一个线性递推序列。

圆环 $C_n$ 的邻接矩阵特征值为
$$
\lambda_k = 2\cos\frac{2\pi k}{n}\quad (k=0,1,\dots,n-1)
$$
闭合游走数满足
$$
f(t) = \frac{1}{n}\sum_{k=0}^{n-1}\lambda_k^{\,t}
$$
即 $f(t)$ 是至多 $n$ 个指数序列 $\lambda_k^t$ 的线性组合，所以 $\{f(t)\}$ 必然满足某个阶数 $L \le n$ 的线性递推（不同的特征值合并后，$L$ 甚至不超过 $\lfloor n/2\rfloor + 1$）。~~（这里好难啊~）~~

于是窝们这么做：

用上面的 DP 在 $O(n^2)$ 内算出 $f(0), f(1), \dots, f(2n-1)$。强势的 BM 定理保证：满足 $L$ 阶线性递推的序列，只需前 $2L$ 项即可恢复该递推；因为 $L \le n$，取 $2n$ 项绰绰有余。

对前 $2n$ 项跑 BM，得到最短递推系数 $c_1\dots c_L$，满足
$$
f(t) = \sum_{i=1}^{L} c_i f(t-i)
$$
这里复杂度为 $O(n^2)$。

接着窝们令
$$
g(x) \equiv x^m \pmod{x^L - c_1 x^{L-1} - \cdots - c_L}
$$
则
$$
f(m) = \sum_{i=0}^{L-1} g_i\, f(i)
$$
用二进制快速幂在模特征多项式下做多项式乘法（每次 $O(L^2)$），共 $O(L^2 \log m)$ 次运算即可求出 $g$。

总时间复杂度 $O(n^2 + L^2 \log m)$，$n \le 3500$、$L \le n$、$m \le 10^9$，~~水~~过这道题问题不大。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1000000007,MX=10002;
int sg[MX],cl[MX],bl[MX],tl[MX],rc[MX],ca[MX],ga[MX],tt[MX],d0[MX],d1[MX];
int qpow(int a,int b){
	int r=1;
	for(;b;b>>=1,a=1ll*a*a%mod)if(b&1)r=1ll*r*a%mod;
	return r;
}
int BA(int *s,int n,int *rc){
	int L=0,cnt=0,b=1;
	for(int i=0;i<MX;i++)cl[i]=bl[i]=0;
	cl[0]=bl[0]=1;
	for(int i=0;i<n;i++){
		cnt++;
		long long d=s[i];
		for(int j=1;j<=L;j++)d=(d+1ll*cl[j]*s[i-j])%mod;
		if(d==0)continue;
		for(int j=0;j<MX;j++)tl[j]=cl[j];
		long long cf=d*qpow(b,mod-2)%mod;
		for(int j=cnt;j<n;j++)
			cl[j]=((cl[j]-cf*bl[j-cnt])%mod+mod)%mod;
		if(2*L<=i){
			L=i+1-L;
			for(int j=0;j<MX;j++)bl[j]=tl[j];
			b=d;cnt=0;
		}
	}
	rc[0]=1;
	for(int i=1;i<=L;i++)rc[i]=(mod-cl[i])%mod;
	return L;
}
void arcaea(int *a,int *b,int *r,int *c,int L){
	for(int i=0;i<2*L;i++)tt[i]=0;
	for(int i=0;i<L;i++)if(a[i])
		for(int j=0;j<L;j++)if(b[j])
			tt[i+j]=(tt[i+j]+1ll*a[i]*b[j])%mod;
	for(int i=2*L-2;i>=L;i--){
		int v=tt[i];
		for(int j=1;j<=L;j++)
			tt[i-j]=(tt[i-j]+1ll*v*r[j])%mod;
	}
	for(int i=0;i<L;i++)c[i]=tt[i];
	return;
}
void adofai(long long k,int *r,int *g,int L){
	for(int i=0;i<MX;i++)g[i]=ca[i]=0;
	g[0]=1,ca[1]=1;
	if(L==1)ca[0]=r[1];
	while(k){
		if(k&1)arcaea(g,ca,r,g,L);
		arcaea(ca,ca,r,ca,L),k>>=1;
	}
	return;
}
long long musedash(long long m,int *s,int *r,int L){
	adofai(m,r,ga,L);
	long long ans=0;
	for(int i=0;i<L;i++)ans=(ans+1ll*ga[i]*s[i])%mod;
	return ans;
}
int main(){
	int n;
    long long m;
	cin>>n>>m;
	int nd=2*n,*A=d0,*B=d1;
	A[0]=1;
	for(int t=0;t<nd;t++){
		sg[t]=A[0];
		for(int i=0;i<n;i++)B[i]=0;
		for(int j=0;j<n;j++)if(A[j]){
			int l=(j-1+n)%n,r=(j+1)%n;
			B[l]=(B[l]+A[j])%mod,B[r]=(B[r]+A[j])%mod;
		}
		int *ttt=A;
        A=B,B=ttt;
	}
	cout<<musedash(m,sg,rc,BA(sg,nd,rc));
	return ( 0 - 0 );
}
//看到骗分导论里也建议写个const int表示数组范围，瞬间释怀了
```
