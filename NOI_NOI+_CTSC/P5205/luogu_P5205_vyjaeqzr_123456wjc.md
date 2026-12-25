### 题意简述

多项式开根。

### 做法简析

设原式为 $G(x)$，当前根为 $B_0(x)$，其中 $B_0$ 的有效项数为 $m$。我们需要将多项式精度翻一倍得到 $B(x)$。根据牛顿迭代公式有：

$$
B(x) = \frac{B_0(x) + \frac{G(x)}{B_0(x)}}{2} \pmod {x^{2m}}
$$

因此，按照这个公式递推即可。每次迭代需要若干次卷积和一次多项式求逆，时间复杂度为 $T(N)=T(N/2) + O(N \log N)=O(N \log N)$。

当然，还有一种不需要反复调用多项式求逆的方式。直接在求根的过程中同步递推逆元即可，注意需要小心求逆时原多项式的有效精度。

### code

:::info[F1]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=4e5+10;
const int P=998244353;
const int inv2=(P+1)/2;
const int G=3;
int a[N],b[N],t1[N],t2[N];
int r[N];
inline int qpw(int a,int b){
	int c=1;
	while(b){
		if(b&1) c=c*a%P;
		a=a*a%P;
		b>>=1;
	}
	return c;
}
inline void gen(int *r,int k){
	for(int i=0;i<(1<<k);i++){
		r[i]=(r[i>>1]>>1) | ((i&1) << (k-1));
	}
}
inline void ntt(int *a,int n,bool inv){
	for(int i=0;i<n;i++){
		if(r[i]<i) swap(a[r[i]],a[i]);
	}
	for(int m=2;m<=n;m<<=1){
		int g=qpw(G,(P-1)/m);
		int k=m>>1;
		for(int i=0;i<n;i+=m){
			int x=1;
			for(int j=0;j<k;j++,x=x*g%P){
				int fct=a[i+j+k]*x%P;
				a[i+j+k] = (a[i+j]+P-fct);
				a[i+j] = (a[i+j]+fct);
                a[i+j+k]=a[i+j+k] - (P & -(a[i+j+k]>=P));
                a[i+j]=a[i+j] - (P & -(a[i+j]>=P));
			}
		}
	}
	if(inv){
		reverse(a+1,a+n);
		int k=qpw(n,P-2);
		for(int i=0;i<n;i++) a[i]=a[i]*k%P;
	}
	return;
}
inline void inverse(int *a,int *b,int *c,int n){
    int k=0;
	while((1<<k) < n) k++;
    for(int i=0;i<(2<<k);i++) b[i]=0;
 	b[0]=qpw(a[0],P-2);
	for(int i=1;i<=k;i++){
		int l=2<<i;
		gen(r,i+1);
		memcpy(c,a,sizeof(int)<<i);
        for(int j=1<<i;j<l;j++) c[j]=0;
		ntt(c,l,0);
		ntt(b,l,0);
		for(int j=0;j<l;j++) b[j]=b[j]*(2+P-b[j]*c[j]%P)%P;
		ntt(b,l,1);
		for(int j=1<<i;j<l;j++) b[j]=0;
	}
}
inline void root(int *a,int *b,int *c,int *d,int n){
    int k=0;
	while((1<<k) < n) k++;
	b[0]=1;
	for(int i=1;i<=k;i++){
		int l=2<<i;
        inverse(b,d,c,1<<i);
		gen(r,i+1);
		memcpy(c,a,sizeof(int)<<i);
        for(int j=1<<i;j<l;j++) c[j]=0;
		ntt(c,l,0);
		ntt(b,l,0);
        ntt(d,l,0);
		for(int j=0;j<l;j++) b[j]=(b[j]*b[j]%P+c[j])*(d[j]*inv2%P)%P;
		ntt(b,l,1);
		for(int j=1<<i;j<l;j++) b[j]=0;
	}
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
	int n;
	cin>>n;
	int l=0;
	for(int i=0;i<n;i++) cin>>a[i];
	root(a,b,t1,t2,n);
    for(int i=0;i<n;i++) cout<<b[i]<<' ';
}
```
:::

:::info[F2]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+10;
const int P=998244353;
const int inv2=(P+1)/2;
const int G=3;
int a[N],b[N],t1[N],t2[N];
int r[N];
inline int qpw(int a,int b){
	int c=1;
	while(b){
		if(b&1) c=c*a%P;
		a=a*a%P;
		b>>=1;
	}
	return c;
}
inline void gen(int *r,int k){
	for(int i=0;i<(1<<k);i++){
		r[i]=(r[i>>1]>>1) | ((i&1) << (k-1));
	}
}
inline void ntt(int *a,int n,bool inv){//NTT实现应该是正确的或是不用考虑、毋庸置疑的、
	for(int i=0;i<n;i++){
		if(r[i]<i) swap(a[r[i]],a[i]);
	}
	for(int m=2;m<=n;m<<=1){
		int g=qpw(G,(P-1)/m);
		int k=m>>1;
		for(int i=0;i<n;i+=m){
			int x=1;
			for(int j=0;j<k;j++,x=x*g%P){
				int fct=a[i+j+k]*x%P;
				a[i+j+k] = (a[i+j]+P-fct);
				a[i+j] = (a[i+j]+fct);
                a[i+j+k]=a[i+j+k] - (P & -(a[i+j+k]>=P));
                a[i+j]=a[i+j] - (P & -(a[i+j]>=P));
			}
		}
	}
	if(inv){
		reverse(a+1,a+n);
		int k=qpw(n,P-2);
		for(int i=0;i<n;i++) a[i]=a[i]*k%P;
	}
	return;
}
inline void root(int *f,int *rt,int *inv,int *tmp,int n){
    int k=0;
	while((1<<k) < n) k++;//全局目标精度
	rt[0]=inv[0]=1;
	for(int i=1;i<=k;i++){
		int l=2<<i;//NTT宽度，为目标精度2^i的2倍。目标精度设为2m。
		gen(r,i+1);
        memcpy(tmp,f,sizeof(int)<<i);
        for(int j=1<<i;j<l;j++) tmp[j]=0;
		ntt(tmp,l,0);//计算输入f的点值表示
        
        //inverse，目标是求出 (root mod x^m)^{-1} mod 2m。
        ntt(inv,l,0);
        ntt(rt,l,0);
		for(int j=0;j<l;j++) inv[j]=inv[j]*(2+P-inv[j]*rt[j]%P)%P;
		ntt(inv,l,1);
		for(int j=1<<i;j<l;j++) inv[j]=0;
        
        //root，目标是迭代得到（root mod x^{2m}）。
        ntt(inv,l,0);
		for(int j=0;j<l;j++) rt[j]=(rt[j]+tmp[j]*inv[j]%P)*inv2%P;
		ntt(rt,l,1);
        ntt(inv,l,1);
		for(int j=1<<i;j<l;j++) rt[j]=0;
        for(int j=1<<(i-1);j<1<<i;j++) inv[j]=0;
        
        //inverse，目标是求出 (root mod x^{2m})^{-1} mod 2m。
        ntt(inv,l,0);
        ntt(rt,l,0);
		for(int j=0;j<l;j++) inv[j]=inv[j]*(2+P-inv[j]*rt[j]%P)%P;
		ntt(inv,l,1);
        ntt(rt,l,1);
		for(int j=1<<i;j<l;j++) inv[j]=0;
	}
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
	int n;
	cin>>n;
	for(int i=0;i<n;i++) cin>>a[i];
	root(a,b,t1,t2,n);
    for(int i=0;i<n;i++) cout<<b[i]<<' ';
}
```
:::
