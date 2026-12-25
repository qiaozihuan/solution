首先需要确保你会 [NTT](https://www.luogu.com.cn/problem/P3803)。

## 算法介绍

其实就是推式子，首先，我们知道一件事。

$(A(x))^{\frac{1}{2}}=\exp(\dfrac{1}{2}\ln(A(x)))$。

非常显然对吧。

先考虑 $\ln(A(x))$ 怎么求。

可以尝试求导，$\ln(A(x))'=\ln'(A(x))A'(x)$。

而 $\ln' x=\dfrac{1}{x}$，所以 $\ln(A(x))'=\dfrac{A'(x)}{A(x)}$。

那我们可以用[多项式求逆](https://www.luogu.com.cn/problem/P4238)来算，然后积分回去就行。

多项式求导的公式：$(x^t)'=tx^{t-1}$，积分相当于就是求导反着来。

求 `exp` 可以到[这里](https://www.luogu.com.cn/article/02kg81xg)看。

于是用一个多项式 exp 和多项式 ln 的板子就可以切了。

## 正确性证明

$\ln$ 是 $\exp$ 的逆运算，并且 $\sqrt{x}=x^{\frac{1}{2}}$。

时间复杂度，因为只用求一次 $\ln$ 一次 $\exp$，所以时间复杂度 $O(n\log n)$，其中 $n$ 为多项式长度。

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
inline void INV(vector<int>a,vector<int>&b,int M){
	if(M==1){
		b.clear();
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
	for(int i=0;i<=len;i++) b[i]=(b[i]*inv)%Pmod;
	for(int i=M;i<=len;i++) b[i]=0;
}
inline void get_cut(vector<int>a,vector<int>&b){
	b.clear();
	for(int i=1;i<a.size();i++) b.push_back(i*a[i]%Pmod);
	b.push_back(0);
}
inline void get_int(vector<int>a,vector<int>&b){
	b.clear();
	b.push_back(0);
	for(int i=1;i<a.size();i++) b.push_back(a[i-1]*power(i,Pmod-2)%Pmod);
}
inline void getln(vector<int>&a,int n){
	get_cut(a,b);
	INV(a,c,n+1);
	int len=1;while(len<=2*n) len*=2;
	len--;
	while(b.size()<=len) b.push_back(0);
	while(b.size()>len+1) b.pop_back();
	while(c.size()<=len) c.push_back(0);
	while(c.size()>len+1) c.pop_back();
	NTT(b,1),NTT(c,1);
	for(int i=0;i<b.size();i++) b[i]=(b[i]*c[i])%Pmod;
	NTT(b,-1);
	int inv=power(len+1,Pmod-2);
	for(int i=0;i<b.size();i++) b[i]=(b[i]*inv)%Pmod;
	get_int(b,a);
}
inline void getexp(vector<int>a,vector<int>&b,int n){
	if(n==1){
		b.clear();
		b.push_back(1);
		return;
	}
	getexp(a,b,(n+1)>>1);
//	for(int i=0;i<b.size();i++) cout<<b[i]<<" ";cout<<"\n";
	vector<int>p=b;
	getln(p,n);
	int len=1;while(len<=n*2) len*=2;
	len--;
	while(a.size()<=len) a.push_back(0);
	while(a.size()>len+1) a.pop_back();
	while(b.size()<=len) b.push_back(0);
	while(b.size()>len+1) b.pop_back();
	while(p.size()<=len) p.push_back(0);
	while(p.size()>len+1) p.pop_back();
	p[0]=(a[0]-p[0]+1+Pmod)%Pmod;
//	cout<<p[0]<<" "<<b[0]<<" "<<(p[0]*b[0])%Pmod<<"\n";
	for(int i=1;i<=len;i++) p[i]=(a[i]-p[i]+Pmod)%Pmod;
	for(int i=n;i<=len;i++) b[i]=p[i]=0;
	NTT(b,1),NTT(p,1);
	for(int i=0;i<=len;i++) b[i]=(b[i]*p[i])%Pmod;
	NTT(b,-1);
	int inv=power(len+1,Pmod-2);
	for(int i=0;i<=len;i++) b[i]=(b[i]*inv)%Pmod;
	for(int i=n;i<=len;i++) b[i]=p[i]=0;
//	for(int i=0;i<=len;i++) cout<<b[i]<<" ";cout<<"\n";
//	b[0]=1;
}
signed main() {
	cin>>n;n--;
	for(int i=0;i<=n;i++){
		int x;
		cin>>x;
		a.push_back(x);
	}
	getln(a,n+1);
	for(int i=0;i<=n;i++) a[i]=a[i]*499122177%Pmod;
	getexp(a,d,n+1);
	for(int i=0;i<=n;i++) cout<<d[i]<<" ";
	return 0;
}
//10
//0 768328356 596943817 634917190 817747234 790978349 102351869 908758836 774594612 708188871
```
