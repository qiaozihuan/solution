容易发现答案等于：$\sum\limits_{i=2}^n \dbinom{2n-i-2}{n-i}\times (a^{n-1}b^{n-i}l_i+a^{n-i}b^{n-1}t_i)+c\sum\limits_{i=2}^n\sum\limits_{j=2}^n \dbinom{2n-i-j}{n-i} \times a^{n-i} b^{n-j}$。

前半部分容易 $O(n)$ 算，看后半部分。我们令 $i\gets n-i,j \gets n-j$，也就是从下标转化为剩余步数。那么原式变成：$\sum\limits_{i=0}^{n-2}\sum\limits_{j=0}^{n-2} \dbinom{i+j}{i} \times a^{i} b^{j}$。令 $k\gets i+j,n\gets n-2$，原式变成：$\sum\limits_{k=0}^{2n}\sum\limits_{j=0}^{k} \dbinom{k}{i} \times a^{i} b^{i-j}=\sum\limits_{k=1}^{2n} (a+b)^k$。

但这样直接用二项式定理转化显然有问题，因为我们再理解一下， $k$ 是走的总步数，那么所有到 $(n,n)$ 所需步数为 $k$ 的点在一个 $y=x+k$ 的直线上，我们不难发现，只有当这条直线在主对角线及其下方的点时才不会多算，也就是 $k\le n$ 时。我们接下来计算 $k>n$ 的时候的答案。发现我们多算是因为从 $k=n+i$ 的格子走会有一些方案走出去（感性理解，路线是可逆的），减掉他们的贡献即可。于是有递推式：$f_i=(a+b)f_{i-1}-\dbinom{i-1}{n-2} a^{n-1} b^{k-n+1}-\dbinom{i-1}{n-2}a^{k-n+1}b^{n-1}$。复杂度 $O(P)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int P=1e6+3,N=2e5+5;
int n,a,b,c,inv[P+5],jc[P+5],A[N],B[N],jinv[P+5],ans,f=1;
void add(int &a,int b){a=(a+b)%P;}
void init(){
	jc[0]=jc[1]=inv[1]=jinv[0]=jinv[1]=A[0]=B[0]=1;
	for(int i=2;i<P;i++) jc[i]=1ll*jc[i-1]*i%P,inv[i]=1ll*inv[P%i]*(P-P/i)%P,jinv[i]=1ll*jinv[i-1]*inv[i]%P;
	for(int i=1;i<N;i++) A[i]=1ll*A[i-1]*a%P,B[i]=1ll*B[i-1]*b%P;
	for(int i=1;i<=n-2;i++) f=1ll*f*(a+b)%P;
}
int C(int n,int m){if(n<0||m<0||n<m) return 0;return 1ll*jc[n]*jinv[m]%P*jinv[n-m]%P;}
int main(){
	cin>>n>>a>>b>>c,init();
	for(int i=1,l;i<=n;i++){cin>>l;if(i^1) add(ans,1ll*C(2*n-i-2,n-i)*A[n-1]%P*B[n-i]%P*l%P);}
	for(int i=1,t;i<=n;i++){cin>>t;if(i^1) add(ans,1ll*C(2*n-i-2,n-i)*B[n-1]%P*A[n-i]%P*t%P);}
	for(int i=0,t;i<=n-2;i++) t=i?1ll*(a+b)*t%P:1,add(ans,1ll*t*c%P);
	for(int i=n-1;i<=n*2-4;i++) 
		f=(1ll*f*(a+b)%P-1ll*C(i-1,n-2)*A[n-1]%P*B[i-n+1]%P-1ll*C(i-1,n-2)*B[n-1]%P*A[i-n+1]%P+P+P)%P,
		add(ans,1ll*f*c%P);
	return cout<<ans,0;
}
```
