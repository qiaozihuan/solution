看到恰好 $k$ 人被碾压，直接上二项式反演，转化到钦定 $k$ 人被碾压。

设 $f_i$ 表示钦定 $i$ 个人被碾压的方案数，$g_i$ 表示恰好 $i$ 个人被碾压的方案数。写一下式子，$f_k=\dbinom{n-1}{k}\prod\limits_{0\le i<m}\dbinom{n-k-1}{n-R_i-k}$。那么 $g_k=\sum\limits_{i=k}^n (-1)^{i-k} \dbinom{i}{k} \dbinom{n-1}{i}\prod\limits_{0\le j<m}\dbinom{n-i-1}{n-R_j-i}$。

现在还要算给每个人分配分数的方案数。可以枚举中间那个人的分数 $x$，然后方案数就是 $\prod\limits_{0\le j<m}\sum\limits_{1\le x\le U_j} x^{n-R_j}(U_i-x)^{R_j-1}$。把这个东西乘到 $g_k$ 的后面就得到了答案：

$$\sum\limits_{i=k}^n (-1)^{i-k} \dbinom{i}{k} \dbinom{n-1}{i}\prod\limits_{0\le j<m}\dbinom{n-i-1}{n-R_j-i}\sum\limits_{1\le x\le U_j} x^{n-R_j}(U_i-x)^{R_j-1}$$

但是这样你发现时间复杂度好像有点问题，$O(n^2V\log n)$ 过不了。继续化简式子，用二项式定理拆最后那一个求和号后面的式子：

$$
\begin{aligned}
\sum\limits_{1\le x\le U_j} x^{n-R_j}(U_i-x)^{R_j-1}&=\sum\limits_{1\le x\le U_j} x^{n-R_j}\sum\limits_{0\le t\le R_j-1}\dbinom{R_j-1}{t}(-1)^tx^tU_j^{R_j-1-t}\\
&=\sum\limits_{0\le t\le R_j-1}(-1)^tU_j^{R_j-1-t}\dbinom{R_j-1}{t}\sum\limits_{1\le x\le U_j} x^{n-R_j+t}
\end{aligned}
$$

最后的一坨是连续自然数幂和，可以拉插 $O(n)$ 算一次。

视 $n,m$ 同阶，分析一下复杂度。那一坨连续自然数幂和只有 $O(n^2)$ 种不同的值，可以 $O(n^3)$ 预处理。然后整个式子 $O(n^3)$ 算即可。

所以是 $O(n^3)$ 的。


```cpp
#include<bits/stdc++.h>

using namespace std;

using i64=long long;

constexpr int maxn=110,mo=1000000007;

int n,m,k,Lim,U[maxn],R[maxn],fac[maxn],ifac[maxn],pr[maxn],sf[maxn],Y[maxn],S[maxn][maxn],mi[maxn][maxn];

int ksm(int a,int b){
	int rs=1;for(;b;b>>=1,a=(i64)a*a%mo) if(b&1) rs=(i64)rs*a%mo;return rs;
}

inline int add(int x,int y){
	return x+y<mo?x+y:x-mo+y;
}

int Lag(int x,int c){
	if(x<=c) return Y[x];
	pr[0]=1;for(int i=1;i<=c;++i) pr[i]=(i64)pr[i-1]*(x-i)%mo;
	sf[c+1]=1;for(int i=c;i;--i) sf[i]=(i64)sf[i+1]*(x-i)%mo;
	int ans=0;
	for(int i=1;i<=c;++i) ans=add(ans,(i64)Y[i]*pr[i-1]%mo*sf[i+1]%mo*ifac[c-i]%mo*((c-i)&1?mo-1:1)%mo*ifac[i-1]%mo);
	return ans;
}

void prework(){
	Lim=maxn;for(int i=1;i<=m;++i) Lim=min(Lim,n-R[i]);
	
	fac[0]=1;for(int i=1;i<=n;++i) fac[i]=(i64)fac[i-1]*i%mo;
	
	ifac[n]=ksm(fac[n],mo-2);for(int i=n;i;--i) ifac[i-1]=(i64)ifac[i]*i%mo;

	for(int i=0;i<=n;++i){
		for(int j=1;j<=i+2;++j) Y[j]=(Y[j-1]+ksm(j,i))%mo;
		for(int j=1;j<=m;++j) S[j][i]=Lag(U[j],i+2);
	}
	for(int i=1;i<=m;++i){
		for(int j=0;j<R[i];++j) mi[i][j]=ksm(U[i],j);
	}
}

inline int C(int x,int y){
	if(y<0||y>x) return 0;
	return (i64)fac[x]*ifac[y]%mo*ifac[x-y]%mo;
}

int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=m;++i) cin>>U[i];
	for(int i=1;i<=m;++i) cin>>R[i];
	
	prework();
	
	int ans=0;
	for(int i=k;i<=Lim;++i){
		int prod=1;
		for(int j=1;j<=m;++j){
			int s=0;
			for(int t=0;t<R[j];++t) s=add(s,(i64)C(R[j]-1,t)*mi[j][t]%mo*((R[j]-1-t)&1?mo-1:1)%mo*S[j][n-t-1]%mo);
			prod=(i64)prod*C(n-i-1,R[j]-1)%mo*s%mo;
		}
		ans=add(ans,(i64)((i-k)&1?mo-1:1)*C(i,k)%mo*C(n-1,i)%mo*prod%mo);
	}
	
	cout<<ans<<'\n';
	return 0;
}
```
