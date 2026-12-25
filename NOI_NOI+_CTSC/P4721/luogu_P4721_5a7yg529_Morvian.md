## 题解：P4721 【模板】分治 FFT
### 前言
刚学 NTT，推完这道题怕后面忘了过程，遂写之，发现还能交题解，遂交之。
### 思路
第一眼看到这个式子，有点像卷积，那试着往上面靠。  
我们先设式子:  
$$
F(x) = f_0 + f_1x + f_2x^2 + ... + f_{n-1}x^{n-1}
$$
以及
$$
G(x) = g_0 + g_1x + g_2x^2 + ... + g_{n-1}x^{n-1} 
$$
并且令 $g_0 = 0$。  
然后将 $F(x)$ 和 $G(x)$ 相乘得到：  
$$
F(x)G(x) = \sum_{i=0}^{n-1} x^i \sum_{j=0}^i f_i g_{i-j}
$$
然后你就会发现，这不就是题干上的式子吗？  
但是有个问题，因为 $g_0=0$，所以当 $i=0$ 的时候
$$
\sum_{j=0}^i f_i g_{i-j} = f_0g_0 = 1 \times 0 = 0
$$
而当 $i \ge 1$ 时，$\sum_{j=0}^i f_j g_{i-j}$ 就等于题干中的式子，得出：  
$$
\sum_{j=0}^i f_j g_{i-j} = f_i
$$
所以
$$
F(x)G(x) = \sum_{i=1}^{n-1} f_ix^i
$$
再仔细观察你就会发现这不就是 $F(x)$ 减去 $0$ 次项 $f_0$ 吗，由此你便能得出最终式子：  
$$
F(x)G(x) = \sum_{i=1}^{n-1} f_ix^i
$$
$$
F(x)G(x) = F(x) - f_0
$$
$$
F(x)G(x) - F(x) = -1
$$
$$
F(x)(1 - G(x)) = 1
$$
所以
$$
F(x) = \frac{1}{1 - G(x)}
$$
之后就是板子了，只需要用 NTT 求出 $1 - G(x)$ 的逆元就行。  
但是要注意：  
$$
\begin{aligned}
    1 - G(x) &= 1 - (g_0 + g_1x + g_2x^2 + g_{n-1}x^{n-1}) \\
    &= 1 + (-g_1x) + (-g_2x^2) + (-g_{n-1}x^{n-1})
\end{aligned}
$$
所以写代码的时候注意一下。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+5,mod=998244353;
const int G=3,inv_G=332748118;

int n;
int g[N],f[N];
int rev[N],tmp[N],inv_tmp[N];

int read(){
	int x=0,f=1;char c=getchar();
	while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
	while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
	return x*f;
}

int quick_pow(int a,int b){
	int res=1;
	while (b){
		if (b&1)
			res=(res*a)%mod;
		a=(a*a)%mod;
		b>>=1;
	}
	return res;
}

void NTT(int *A,int l,int opt){
	for (int i=0;i<l;i++){
		if (i<rev[i])
			swap(A[i],A[rev[i]]);
	}
	for (int i=1;i<l;i<<=1){
		int g1=quick_pow(opt==1?G:inv_G,(mod-1)/(i<<1));
		for (int j=0;j<l;j+=(i<<1)){
			int g2=1;
			for (int k=0;k<i;k++){
				int x=A[j+k];
				int y=A[i+j+k]*g2%mod;
				A[j+k]=(x+y)%mod;
				A[i+j+k]=(x-y+mod)%mod;
				g2=(g2*g1)%mod;
			}
		}
	}
	if (opt==1)
		return ;
	int invv=quick_pow(l,mod-2);
	for (int i=0;i<l;i++)
		A[i]=A[i]*invv%mod;
	return ;
}

void get_inv(int *a,int *b,int l){
	if (l==1){
		b[0]=quick_pow(a[0],mod-2);
		return ;
	}
	get_inv(a,b,(l+1)>>1);
	int limit=1,bit=-1;
	while (limit<(l<<1)){
		limit<<=1;
		bit++;
	}
	for (int i=0;i<limit;i++)
		rev[i]=(rev[i>>1]>>1)|((i&1)<<bit);
	for (int i=0;i<l;i++)
		tmp[i]=a[i];
	for (int i=l;i<limit;i++)
		tmp[i]=0;
	for (int i=0;i<((l+1)>>1);i++)
		inv_tmp[i]=b[i];
	for (int i=((l+1)>>1);i<limit;i++)
		inv_tmp[i]=0;
	NTT(tmp,limit,1);
	NTT(inv_tmp,limit,1);
	for (int i=0;i<limit;i++)
		tmp[i]=tmp[i]*inv_tmp[i]%mod*inv_tmp[i]%mod;
	NTT(tmp,limit,-1);
	for (int i=0;i<l;i++)
		b[i]=(2*b[i]-tmp[i]+mod)%mod;
	for (int i=l;i<limit;i++)
		b[i]=0;
}

signed main(){
	n=read();
	for (int i=1;i<n;i++)
		g[i]=read();
	g[0]=1;
	for (int i=1;i<n;i++)
		g[i]=(-g[i]+mod)%mod;
	get_inv(g,f,n);
	for (int i=0;i<n;i++)
		cout <<f[i]<<" ";
	cout <<endl;
	return 0;
}
```
