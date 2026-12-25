首先需要确保你会 [NTT](https://www.luogu.com.cn/problem/P3803)。

## 算法介绍

求 $\ln(A(x))$。

可以尝试求导，$\ln(A(x))'=\ln'(A(x))A'(x)$。

而 $\ln' x=\dfrac{1}{x}$，所以 $\ln(A(x))'=\dfrac{A'(x)}{A(x)}$。

那我们可以用[多项式求逆](https://www.luogu.com.cn/problem/P4238)来算，然后积分回去就行。

多项式求导的公式：$(x^t)'=tx^{t-1}$，积分相当于就是求导反着来。

## 正确性证明

在算法介绍里讲清楚了的。

因为只用一次求逆，所以时间复杂度 $O(n\log n)$，其中 $n$ 为多项式长度。

## 代码实现

NTT 有点丑。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define Pmod 998244353ll
#define Gmod 3ll
#define Gimod 332748118ll
const int y=((__int128)1<<64)/Pmod;
int n,m;
vector<int>a,b,c,d;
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
		b.clear();
		b.push_back(power(a[0],Pmod-2));
		return;
	}
	INV(a,b,M+1>>1);
	int len=1;while(len<M*2) len*=2;
	len--;
	a.resize(len+1),b.resize(len+1);
// 	while(a.size()<=len) a.push_back(0);
// 	while(a.size()>len+1) a.pop_back();
// 	while(b.size()<a.size()) b.push_back(0);
	for(int i=M;i<=len;i++) a[i]=0;
	NTT(a,1),NTT(b,1);
	for(int i=0;i<=len;i++) b[i]=(2-a[i]*b[i]%Pmod+Pmod)%Pmod*b[i]%Pmod;
	NTT(b,-1);
	int inv=power(len+1,Pmod-2);
	for(int i=0;i<=len;i++) b[i]=(b[i]*inv)%Pmod;
	for(int i=M;i<=len;i++) b[i]=0;
}
void get_cut(vector<int>a,vector<int>&b){
	b.clear();
	for(int i=1;i<a.size();i++) b.push_back(i*a[i]%Pmod);
	b.push_back(0);
}
void get_int(vector<int>a,vector<int>&b){
	b.clear();
	b.push_back(0);
	for(int i=1;i<a.size();i++) b.push_back(a[i-1]*power(i,Pmod-2)%Pmod);
}
void getln(vector<int>&a,int n){
	get_cut(a,b);
	INV(a,c,n+1);
	int len=1;while(len<=2*n) len*=2;
	len--;
	b.resize(len+1),c.resize(len+1);
	NTT(b,1),NTT(c,1);
	for(int i=0;i<b.size();i++) b[i]=(b[i]*c[i])%Pmod;
	NTT(b,-1);
	int inv=power(len+1,Pmod-2);
	for(int i=0;i<b.size();i++) b[i]=(b[i]*inv)%Pmod;
	get_int(b,a);
}
signed main() {
	cin>>n;n--;
	for(int i=0;i<=n;i++){
		int x;
		cin>>x;
		a.push_back(x);
	}
	getln(a,n);
	for(int i=0;i<=n;i++) cout<<a[i]<<" ";
	return 0;
}
```
