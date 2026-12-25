这个递归好妙啊。

## 算法介绍

现在要求 $F(x)$ 的逆 $G(x) \bmod x^n$，先考虑求 $G(x)\bmod x^{\lceil\frac{n}{2}\rceil}$ 的值，然后一次递归求解。

设 $B(x)=G(x) \bmod x^n,A(x)=G(x)\bmod x^{\lceil\frac{n}{2}\rceil}$。

首先，我们可以知道 $F(x)\times B(x)\equiv 1\pmod {x^{\lceil\frac{n}{2}\rceil}}$ 且 $F(x)\times A(x)\equiv 1\pmod {x^{\lceil\frac{n}{2}\rceil}}$。

所以得出 $B(x)-A(x)\equiv 0 \pmod {x^{\lceil\frac{n}{2}\rceil}}$，然后平方得 $(B(x)-A(x))^2 \equiv B(x)^2-2A(x)\times B(x)+A(x)^2\equiv 0\pmod {x^n}$。

可以乘 $F(x)$ 尝试消掉尽量多的 $B(x)$，得到，$B(x)-2A(x)+A(x)^2F(x) \equiv 0 \pmod {x^n}$。

最后移项，我们发现这是一个递推的形式了，可以由 $A$ 推 $B$ 了。

$B(x)\equiv 2A(x)-A(x)^2F(x) \pmod {x^n}$。

## 正确性证明

多项式乘法是 $O(n\log n)$ 的，算上每次递归的时间复杂度 $O(\sum_{k=1}^{\log n}2^kk)=O((\sum_{k=1}^{\log n}2^k)\times \log n)=O(n\log n)$。

## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int Pmod=998244353,Gmod=3,Gimod=332748118;
const int y=((__int128)1<<64)/Pmod;
int n,m;
vector<int>a,b;
inline int PMOD(int a){
	__int128 Q=((__int128)(a)*y)>>64;
	return a-Q*Pmod;
}
inline int power(int x,int y){
	if(y==0) return 1;
	int tot=power(x,y>>1);
	if(y&1) return PMOD(PMOD(tot*tot)*x);
	else return PMOD(tot*tot);
}
int R[4000010];
void NTT(vector<int>&a,int val){
    int L=log2(a.size())-1;
    for(int i=0;i<a.size();i++) R[i]=(R[i>>1]>>1)|((i&1)<<L);
	int n=a.size()-1;
	for(int i=0;i<=n;i++) if(i<R[i]) swap(a[i],a[R[i]]);
	for(int mid=1;mid<=n;mid*=2){
		int Wn=power(((val==1) ? Gmod : Gimod),(Pmod-1)/(mid*2));
		for(int j=0;j<=n;j+=mid*2){
			int w=1;
			for(int k=0;k<mid;k++,w=PMOD(w*Wn)){
				int x=a[j+k],y=PMOD(w*a[j+k+mid]);
				a[j+k]=PMOD(x+y),a[j+k+mid]=PMOD(x-y+Pmod);
			}
		}
	}
}
void INV(vector<int>a,vector<int>&b,int M){
	if(M==1){
		b.push_back(power(a[0],Pmod-2));
		return;
	}
	INV(a,b,M+1>>1);
	int len=1;while(len<M*2) len*=2;
	len--;
	while(a.size()<=len) a.push_back(0);
	while(a.size()>len+1) a.pop_back();
	while(b.size()<a.size()) b.push_back(0);
	for(int i=M;i<=len;i++) a[i]=0;
	NTT(a,1),NTT(b,1);
	for(int i=0;i<=len;i++) b[i]=(2-a[i]*b[i]%Pmod+Pmod)%Pmod*b[i]%Pmod;
	NTT(b,-1);
	int inv=power(len+1,Pmod-2);
	b.resize(M);
	for(int i=0;i<M;i++) b[i]=(b[i]*inv)%Pmod;
}
signed main() {
    ios::sync_with_stdio(0);
	cin>>n;n--;
	for(int i=0;i<=n;i++){
		int x;
		cin>>x;
		a.push_back(x);
	}
	INV(a,b,n+1);
//	NTT(b,-1);
//	int len=1;while(len<=(n+1)*2) len*=2;
//	const int inv=power(len,Pmod-2);
	for(int i=0;i<=n;i++) cout<<b[i]<<" ";
	return 0;
}
```
