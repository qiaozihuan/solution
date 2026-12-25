# LGV 引理

## 定义

Lindström–Gessel–Viennot lemma 适用范围：有向无环图。

首先设 $w(P)$ 表示 $P$ 这条路径上的边权的乘积，如果是计数类问题我们可以把所有边权设为 $1$。

我们设 $e(u,v)$ 表示 $u$ 到 $v$ 的每一条路径的 $w(P)$ 之和，$A$ 为长度为 $n$ 的起点集合，$B$ 为长度为 $n$ 的终点集合。

设一组 $A$ 到 $B$ 的不相交集合 $S$ 为 $S_i$ 与 $S_j$ 没有公共端点，并且每一条路径恰好连接了 $A$ 中的一个数和 $B$ 中的一个数，而每个顶点也恰好只有一条路径连接它，由此可见 $S$ 的长度一定为 $n$，也即第 $i$ 条路径 $S_i$ 的起点是 $A_i$，终点是 $B_{p_i}$，$p$ 是长度为 $n$ 的排列，设 $\pi(p)$ 表示 $p$ 中逆序对的个数。

则有：
 
$$ M = \begin{bmatrix}e(A_1,B_1)&e(A_1,B_2)&\cdots&e(A_1,B_n)\\
e(A_2,B_1)&e(A_2,B_2)&\cdots&e(A_2,B_n)\\
\vdots&\vdots&\ddots&\vdots\\
e(A_n,B_1)&e(A_n,B_2)&\cdots&e(A_n,B_n)\end{bmatrix}$$
 
 

$$\det(M)=\sum\limits_{S:A\rightarrow B}(-1)^{\pi(p)}\prod\limits_{i=1}^n w(S_i)$$
其中 $\sum\limits_{S:A\rightarrow B}$ 表示满足上文要求的 $A\rightarrow B$ 的每一组不相交路径 $S$。

意思是什么呢？就是上面这个矩阵的行列式的值，等于所有可能的 $w(S)$ 的带符号和，如果 $w$ 恒为 $1$，那么就是所有合法的 $S$ 集合的带符号和。

## 证明

首先，由定义得：

$$
\begin{aligned}
\det(M)&=\sum\limits_{P:A\rightarrow B}(-1)^{\pi(p)}\prod\limits_{i=1}^n w(S_i) \\
&=\sum\limits_{P:A\rightarrow B}(-1)^{\pi(p)}\prod\limits_{i=1}^n \sum_{P:a_i \to b_{p_i}}w(P) \\
\end{aligned}
$$

我们可以发现通过乘法分配律展开之后，因为 $w(P)$ 中的 $P$ 可以是多条路径组合，所以就是 $\prod\limits_{i=1}^n \sum_{P:a_i \to b_{p_i}}w(P)=\sum_{P:p}w(P)$，表示所有起点集合和终点集合与 $p$ 相同的 $P$ 的和，$P$ 是任意路径组，不要求不相交。

所以：

$$
\begin{aligned}
\det(M)
&=\sum\limits_{p:A\rightarrow B}(-1)^{\pi(p)}\prod\limits_{i=1}^n \sum_{P:a_i \to b_{p_i}}w(P) \\
&=\sum\limits_{p:A\rightarrow B}(-1)^{\pi(p)}\sum_{P:p}w(P) \\
&=\sum\limits_{P:A\rightarrow B}(-1)^{\pi(p)}\prod_{i=1}^n w(P_i)\\
\end{aligned}
$$

到此时 $P$ 也是任意路径组合。

我们设 $U$ 是要求的集合，而 $V$ 是有相交的路径集合，那么有：

$$
\begin{aligned}
&\sum\limits_{P:A\rightarrow B}(-1)^{\pi(p)}\prod_{i=1}^n w(P_i)\\
=&\sum\limits_{U:A\rightarrow B}(-1)^{\pi(u)}\prod_{i=1}^n w(U_i)+\sum\limits_{V:A\rightarrow B}(-1)^{\pi(v)}\prod_{i=1}^n w(V_i)\\\\
\end{aligned}
$$

我们又可以发现：若 $P$ 存在两条相交的路径 $a_i \to u \to a_j,b_i \to u \to b_j$，那么一定有 $a_i \to u \to b_j,b_i \to u \to a_j$，这两个项符号相反，绝对值相同。（按照之前行列式交换两行的方式证明即可）

所以 $\sum\limits_{V:A\rightarrow B}(-1)^{\pi(v)}\prod_{i=1}^n w(V_i)=0$，那么 $\sum\limits_{P:A\rightarrow B}(-1)^{\pi(p)}\prod_{i=1}^n w(P_i)
=\sum\limits_{U:A\rightarrow B}(-1)^{\pi(u)}\prod_{i=1}^n w(U_i)$，由此，结论得证。

## 运用

如果是一张普通的有向无环图，是不可以直接运用 LGV 引理的，因为带符号会让问题变得不好处理。

当然，有一些特殊的图满足以下性质的话我们就可以使用 LGV 引理直接求：

- 需要求出对于每个 $i$ 找到 $a_i \to b_i$ 的路径，并且路径两两没有公共点。

- 如果排列 $p$ 中有逆序对，那么这些路径一定有交点。

根据 $S$ 的定义，这些情况不会被统计到答案中，因此我们可以直接计算。

例题参见 [LGV 引理](https://www.luogu.com.cn/problem/P6657)，这个图就满足上述两种情况，可以直接利用行列式求解。

方案数可以直接用组合数计算。

代码如下：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mod 998244353
#define N 605
#define M 5000005
using namespace std;
ll T,n,m,a[N],b[N],i,j,jc[M],inv[M],maps[N][N];
inline ll qmi(ll a,ll b,ll p){
	ll res = 1%p,t=a;
	while(b){
		if(b&1) res=res*t%p;
		t=t*t%p;
		b>>=1;
	}
	return res;
}
inline ll C(ll n,ll m){
	if(n<m) return 0;
	return jc[n]*inv[m]%mod*inv[n-m]%mod;
}
inline ll solve(ll n){
	ll i,j,k,has=0,ans=1,res;
	for(i=1;i<=n;i++){
		for(j=i+1;j<=n;j++){
			if(maps[j][i]>maps[i][i]) swap(maps[i],maps[j]),has^=1;
			res = maps[j][i]*qmi(maps[i][i],mod-2,mod)%mod;
			for(k=i;k<=n;k++) maps[j][k]=maps[j][k]-maps[i][k]*res,maps[j][k]=(maps[j][k]%mod+mod)%mod;
		}
	}
	if(i<=n) return 0;
	for(i=1;i<=n;i++) ans=ans*maps[i][i]%mod;
	if(has) ans=(mod-ans)%mod;
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	jc[0] = 1;
	for(i=1;i<=5e6;i++) jc[i]=jc[i-1]*i%mod;
	inv[5000000] = qmi(jc[5000000],mod-2,mod);
	for(i=5e6;i>=1;i--) inv[i-1]=inv[i]*i%mod;
	cin>>T;
	while(T--){
		cin>>n>>m;
		for(i=1;i<=m;i++) cin>>a[i]>>b[i];
		for(i=1;i<=m;i++) for(j=1;j<=m;j++) maps[i][j]=C(b[j]-a[i]+n-1,n-1);
		cout<<solve(m)<<endl;
	}
	return 0;
}
/*
Input:
3
3 2
1 2
2 3
5 2
1 3
3 5
10 5
3 5
4 7
5 8
7 9
9 10

Output:
3
155
2047320
*/
```
