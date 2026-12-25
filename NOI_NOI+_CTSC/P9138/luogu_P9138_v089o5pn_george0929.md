### 题意

原题面不是很清楚，给一个形式化题面。

给定长为 $n$ 的序列 $a$ 和常数 $L$。

我们称，对整数 $S$ 进行一次【变换】为如下过程：

- 随机选取一个 $1\sim n$ 的整数 $i$，令 $S\leftarrow S+a_i$。

初始 $S=0$，小 A 可以对 $S$ 进行若干次变换（可为 $0$ 次），小 A 可以通过第 $i$ 轮变换后得到的 $S$ 决策是否继续进行第 $i+1$ 次变换。

记 $X$ 为最终得到的 $S$，小 A 的得分用如下方式计算：

- 若 $X>L$，得分为 $0$。
- 若 $X=L$，得分为 $1$。
- 否则，记 $T=0$，对 $T$ 不断进行变换直到 $T>L$，记存在一个时刻使 $T\in (X,L]$ 的概率为 $P$，小 A 的得分为 $1-P$。

小 A 采取最优策略，求小 A 得分的期望值。

$1\leq n,a_i\leq 2\times 10^3$，$1\leq L\leq 10^9$。

### 题解

考虑 $L\leq 2\times 10^3$ 怎么做，令 $f_i$ 表示对 $0$ 一直做变换，经过 $i$ 的概率，容易 $O(nL)$ 递推求出。

对每个 $X$ 计算其得分，对于一个经过 $(X,L]$ 的方案，我们取经过 $(X,L]$ 的第一步作为代表元。

记 $W(X)$ 为 $X$ 的得分，则 $W(X)=1-\sum\limits_{y=0}^{X}f_y\sum\limits_{X+1\leq y+a_i\leq L}\frac{1}{n}$，容易通过前缀和 $O(1)$ 求单个 $W(X)$。

考虑通过 DP 求出小 A 在什么时候停止，记 $dp_x$ 表示已经满足 $S=x$，（一直到停止）小 A 得分的期望，$dp_L=1$。

则 $dp_{x}=\max(W(x),\frac{1}{n}\sum\limits_{i=1}^{n} dp_{x+a_i})$，容易 $O(nL)$ 求出 DP。

容易发现，记 $t=\max a_i$，当 $X\leq L-t$ 时 $W(X)=0$。

因此只计算 $(L-t,L]$ 之间的 $dp,W$ 可以做到 $O(nt)$，将 $W(X)$ 的式子写为 $W(X)=1-\sum\limits_{y=X-t+1}^{X}f_y\sum\limits_{X+1\leq y+a_i\leq L}\frac{1}{n}$。

我们需要：

- 对于每个 $i\in (L-t,L]$ 的 $i$，求出 $f_i$。
- 求出 $dp_0$。

发现当 $x\leq L-t$ 时 $dp_x$ 就是 $f$ 的倒推形式，所以两个问题是本质相同的。

其实我们可以通过组合意义绕开求 $dp_0$。具体地，记 $S$ 第一次进入 $(L-t,L]$ 时 $S=x$ 的概率为 $q_x$，$q$ 可以通过求 $W$ 的类似方法求出，答案可以表示为 $\sum dp_xq_x$，从而只用计算 $(L-t,L]$ 的 $dp$ 值，此时我们需要 $f_{L-2t\sim L}$。

遗留的问题是，$f_0=1$，$f_i=\frac{1}{n}\sum\limits_{a_j\leq i} f_{i-a_j}$，我们需要求出 $f_{L-2t\sim L}$。

这是一个常系数齐次线性递推的问题，可以使用 kitamasa 算法做到 $O(t^2\log L)$。

可能有点卡常，qoj 需要加火车头才能过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ld long double
const int V=2000;
int n,L;
int a[4005];
ld s[4005],coef;
ld f[4005],dp[4005],w[4005],q[4005];

//---kitamasa---
//F_i=\sum F_{i-j}C_j
void mul(const ld *A,const ld *B,int t,const ld *C,ld *out){
	static ld tmp[4005];
	int deg=2*t-2;
	for(int i=0;i<=deg;i++) tmp[i]=0;
	for(int i=0;i<t;i++){
		ld ai=A[i];
		for(int j=0;j<t;j++){
			tmp[i+j]+=ai*B[j];
		}
	}
	for(int d=deg;d>=t;d--){
		ld x=tmp[d];
		for(int y=1;y<=t;y++){
			tmp[d-y]+=x*C[y];
		}
	}
	for(int i=0;i<t;i++) out[i]=tmp[i];
}
void mulx(ld *A,int t,const ld *C){
	ld x=A[t-1];
	for(int i=t-1;i>=1;i--) A[i]=A[i-1];
	A[0]=0;
	for(int y=1;y<=t;y++) A[t-y]+=x*C[y];
}
void kitamasa(ld *F,ld *C,int l,int r,ld *out){
	static ld coefv[2005],res[2005],base[2005],tmp[2005];
	for(int i=0;i<V;i++) coefv[i]=res[i]=base[i]=0;
	res[0]=1;base[1]=1;
	int k=l;
	while(k){
		if(k&1){
			mul(res,base,V,C,tmp);
			for(int i=0;i<V;i++) res[i]=tmp[i],tmp[i]=0;
		}
		mul(base,base,V,C,tmp);
		for(int i=0;i<V;i++) base[i]=tmp[i],tmp[i]=0;
		k/=2;
	}
	for(int i=0;i<V;i++) coefv[i]=res[i];
	for(int i=0;i<=r-l;i++){
		ld sum=0;
		for(int j=0;j<V;j++) sum+=F[j]*coefv[j];
		out[i]=sum;
		mulx(coefv,V,C);
	}
}
void getf(int l,int r){
	static ld F[2005],C[2005];
	for(int i=0;i<=V;i++) F[i]=C[i]=0;
	F[0]=1;
	for(int i=1;i<=V-1;i++){
		for(int j=1;j<=n;j++){
			if(a[j]<=i) F[i]+=F[i-a[j]]*coef;
		}
	}
	for(int j=1;j<=n;j++){
		C[a[j]]+=coef;
	}
	kitamasa(F,C,l,r,f);
}
//---
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>L;
	coef=1.0/(ld)n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) s[a[i]]+=coef;
	for(int i=1;i<=2*V;i++) s[i]+=s[i-1];
	if(L<=2*V){
		f[0]=1;
		for(int i=1;i<=L;i++){
			for(int j=1;j<=n;j++){
				if(a[j]<=i) f[i]+=f[i-a[j]]*coef;
			}
		}
		for(int i=0;i<=L;i++){
			w[i]=1;
			for(int y=0;y<=i;y++) w[i]-=f[y]*(s[L-y]-s[i-y]);
		}
		dp[L]=1;
		for(int i=L-1;i>=0;i--){
			ld sum=0;
			for(int j=1;j<=n;j++){
				if(i+a[j]<=L) sum+=dp[i+a[j]];
			}
			dp[i]=max(w[i],sum*coef);
		}
		printf("%.9Lf\n",dp[0]);
	}else{
		getf(L-2*V,L);
		const int offset=L-2*V;
		for(int i=L-V+1;i<=L;i++){
			w[i-offset]=1;
			for(int y=i-V;y<=i;y++) w[i-offset]-=f[y-offset]*(s[L-y]-s[i-y]);
		}
		for(int lst=L-2*V;lst<=L-V;lst++){
			for(int i=1;i<=n;i++){
				if(lst+a[i]>L-V&&lst+a[i]<=L){
					q[lst+a[i]-offset]+=f[lst-offset]*coef;
				}
			}
		}
		dp[L-offset]=1;
		for(int i=L-1;i>L-V;i--){
			ld sum=0;
			for(int j=1;j<=n;j++){
				if(i+a[j]<=L) sum+=dp[i+a[j]-offset];
			}
			dp[i-offset]=max(w[i-offset],sum*coef);
		}
		ld ans=0;
		for(int x=L-V+1;x<=L;x++){
			ans+=dp[x-offset]*q[x-offset];
		}
		printf("%.9Lf\n",ans);
	}
} 
```
