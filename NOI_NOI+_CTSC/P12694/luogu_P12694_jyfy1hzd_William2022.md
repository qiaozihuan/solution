# 题解
您可以先思考蓝色下拉框标题，实在想不出来再打开。  
## 原根
这道题题意很简洁，我看完之后第一想法就是离散对数。  
要求离散对数，就要求模数有原根，但 $2K+1$ 不一定符合。  
> 只有形如 $1,2,4,p^k,2p^k$ 的数有原根。（$p$ 为奇质数且 $k\in\mathbb{N^*}$）
::::info[考虑到模数最好有原根，如何把问题转化？🤔]
注意到质数幂有原根，我们可以把 $2K+1$ 分解为多个质数幂的积，对每个模数以及原来的 $A,B$ 求解，因为有 CRT，方案数乘起来就是答案。  
::::

## 质数幂模数的子问题
下文记 $P=p^k$，假设 $P$ 的原根为 $g$。  
:::info[情况1. $\gcd(B,P)=1$，即 $B$ 可求对数。 ] 
这就是比较简单的离散对数问题了。  

设 $x=\operatorname{Ind}_g X$，$b=\operatorname{Ind}_g B$，原问题转化为计数 $g^{Ax}\equiv g^b\pmod{P}$ 解的个数。

$$g^{Ax}\equiv g^b\pmod{P}$$
$$Ax\equiv b\pmod{\varphi(P)}$$

该方程应当先用**裴蜀定理判断是否有解**：$\gcd(A,\varphi(P))\mid b$，有解时解数恰好为 $d=\gcd(A,\varphi(P))$。

但如何判断 $d\mid b$ 而不求出 $b$？注意到根据原根性质有：

$$d\mid b \iff B\equiv (g^d)^j\pmod{P} \iff B^{\frac{\varphi(P)}{d}}\equiv 1\pmod{P}$$
（$j\in\mathbb{N}$）

快速幂判断即可，**无需 BSGS**。
::::
::::::info[情况2. $\gcd(B,P)\neq 1$，不存在 $B$ 的对数。]
特殊情况较多的部分。  

::::success[可以先看这个简单例子]
> $X^2\equiv 9\pmod{27}$

$B=9$ 含有因子 $3$，所以 $X$ 也必须含有因子 $3$，令 $X=3m$，代入：
$$9m^2\equiv 9\pmod{27}$$
两边及模数同除以 $9$：
$$m^2\equiv 1\pmod{3}$$
这就回到了情况1！设解数为 $d$。
> 但是 $m$ 的范围是 $[1,9)$（因为 $X=3m\in[0,27)$），而方程是模 $3$ 的。每个模 $3$ 的解在 $[1,9)$ 中出现了 $3$ 次。  
  
故最终解数为 $d\cdot 3$。
::::
设 $t=v_p(B)$，令 $X=p^s\cdot m$（$p\nmid m$）。  

则 $v_p(X^A)=sA$，要与 $v_p(B)=t$ 相等，必须 $s=\frac{t}{A}$。  

若 $A\nmid t$，直接无解。  
$A\mid t$ 时，$s$ 唯一确定，两边除以 $p^t$，方程化为：
$$m^A\equiv \frac{B}{p^t}\pmod{p^{k-t}}$$
这就是情况1，设解数为 $d$。由于 $m\in[1,p^{k-s})$ 而方程模数为 $p^{k-t}$，每个解重复 $p^{t-s}$ 次，最终解数为 $d\cdot p^{t-s}$。

### 特殊情况
$B\equiv 0\pmod{p^k}$，即 $t\geq k$。

此时需要 $sA\geq k$，即 $s\geq\lceil \frac{k}{A}\rceil$，满足条件的 $X$ 在 $[0,p^k)$ 中共有 $p^{k-\lceil \frac{k}{A}\rceil}$ 个。
::::::

# 程序实现
由于没有 BSGS，瓶颈在于分解质数幂，时间复杂度 $O(T\sqrt{K})$，如果数据更大，还可以换上更快的分解算法（如 Pollard's Rho）。  

::::success[AC 代码]
```cpp
#include<iostream>
#include<vector>
#include<algorithm>
using namespace std;

vector<pair<int,int>> divpk(int n){
	/*
	 把n分解为质数幂相乘的形式
	 对于 pair<int,int>
	 first 为质数幂，second 为该质数幂的质数。  
	*/
	vector<pair<int,int>> ans;
	for(int i=3;i*i<=n;i+=2)if(n%i==0){
		ans.emplace_back(1,i);
		while(n%i==0){
			n/=i;
			ans.back().first*=i;
		}
	}
	if(n>1)ans.emplace_back(n,n);
	return ans;
}

int count(int a,int b,int pk,int p){
	auto qpow=[&](int x,int y){ int ans=1; for(;y;y>>=1,x=1LL*x*x%pk)if(y&1)ans=1LL*ans*x%pk; return ans; };

	b%=pk;

	int f=1;
	if(b%p==0){
		if(!b){
			int s=0;
			for(int tmp=pk;tmp>1;tmp/=p)s++;
			s=(s+a-1)/a;
			while(s--)pk/=p;
			return pk;
		}
        int t=0;
        while(b%p==0)b/=p,t++;
        if(t%a)return 0;
        int s=t/a;
        for(int i=0;i<t;i++)pk/=p;
    	for(int i=0;i<t-s;i++)f*=p;
	};

	int phi=pk-pk/p, d=__gcd(a,phi);
	if(qpow(b,phi/d)!=1)return 0;
	return d*f;
}

int solve(){
	int a,b,k; 
	cin>>a>>b>>k;

	int ans=1;
	for(const auto &x:divpk(2*k+1)){
		ans*=count(a,b,x.first,x.second);
		if(!ans)break;
	}
	return ans;
}

signed main(){
	int T; cin>>T;
	while(T--)cout<<solve()<<"\n";
}
```
::::
