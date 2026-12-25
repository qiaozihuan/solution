## 题解
我们对 $\ln A(x)$ 求导，得到 $\ln B(x)\equiv \frac{A'(x)}{A(x)}$。两边再同时积分，就有 $B(x)\equiv \int\frac{A'(x)}{A(x)}dx$。于是我们求一下 $A(x)$ 的多项式乘法逆，与 $A'(x)$ 相乘，再积分即可。

那怎么求导与积分呢？

根据求导法则，我们可以得到 $f'(x)$ 的第 $m$ 项系数应为 $mf_m$。

积分同理可得到 $g(x)$ 积分的第 $m$ 项为 $\frac{1}{m+1}g_{m+1}$。

我们终于解决了所有问题！

时间复杂度 $O(n\log n)$。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=5e5+5,mod=998244353,g=3;
int n,A[N],B[N],dA[N],c[N],r[N];

int qpow(int a,int b,int res=1){
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}

void NTT(int *a,int lim,bool type){
	for(int i=0;i<lim;i++)
		if(r[i]>i) swap(a[i],a[r[i]]);
	for(int k=1;k<lim;k<<=1){
		int gn=qpow(g,(mod-1)/(k<<1));
		if(!type) gn=qpow(gn,mod-2);
		for(int i=0;i<lim;i+=(k<<1))
			for(int j=0,G=1;j<k;j++,G=G*gn%mod){
				int x=a[i+j+k]*G%mod,y=a[i+j];
				a[i+j+k]=(y-x+mod)%mod;
				a[i+j]=(x+y)%mod;
			}
	}
	return;
}

void Inv(int *a,int *b,int nn){
	if(nn==1) return b[0]=qpow(a[0],mod-2),void();
	Inv(a,b,(nn+1)>>1);int lim=1,inv;
	while(lim<(nn<<1)) lim<<=1;inv=qpow(lim,mod-2);
	for(int i=0;i<lim;i++) r[i]=(r[i>>1]>>1)|((i&1)*(lim>>1));
	copy(a,a+nn,c),fill(c+nn,c+lim,0),NTT(b,lim,1),NTT(c,lim,1);
	for(int i=0;i<lim;i++) b[i]=(2-b[i]*c[i]%mod+mod)%mod*b[i]%mod;
	NTT(b,lim,0),fill(b+nn,b+lim,0);
	for(int i=0;i<lim;i++) b[i]=b[i]*inv%mod;
	return;
}//多项式求逆

void Mul(int *a,int *b,int nn){
	int lim=1,inv;
	while(lim<(nn<<1)) lim<<=1;inv=qpow(lim,mod-2);
	for(int i=0;i<lim;i++) r[i]=(r[i>>1]>>1)|((i&1)*(lim>>1));
	NTT(a,lim,1),NTT(b,lim,1);
	for(int i=0;i<lim;i++) a[i]=a[i]*b[i]%mod;
	NTT(a,lim,0),fill(a+nn,a+lim,0);
	for(int i=0;i<lim;i++) a[i]=a[i]*inv%mod;
	return;
}//多项式乘法

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i=0;i<n;i++) cin >> A[i];
	for(int i=0;i<n-1;i++) dA[i]=A[i+1]*(i+1)%mod;//求导
	Inv(A,B,n),Mul(dA,B,n),cout <<"0 ";
	for(int i=1;i<n;i++) cout << dA[i-1]*qpow(i,mod-2)%mod <<" ";
	return 0;
}
