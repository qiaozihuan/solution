### 简要题意

给定三个正整数 $n,l,r$，对于每个整数 $m\in[l,r]$，求有多少个满足以下条件的正整数序列 $a=[a_1,a_2,\cdots,a_n]$：

1. 对所有 $2\le i\le n$，有 $a_{i-1} < a_i$，即 $a$ 严格递增；
2. 对所有 $1\le i\le n$，有 $a_{i} \in [1,m]$，即 $a$ 中每一项都在 $[1,m]$ 中；
3. 对所有 $1\le i\le \lfloor n/2\rfloor$，有 $a_i\notin(i,n]$；
4. 对于任意整数 $1\le i,j\le n$，若 $i+j\in\{a_1,a_2,\cdots,a_n\}$，则 $a_i+a_j\in\{a_1,a_2,\cdots,a_n\}$。注意允许 $i=j$。

答案对 $998244353$ 取模。

对于所有数据，$1\le n\le 10^{18}$，$1\le l\le r\le 4\times 10^7$。

（其实原题面已经很简要了）

### 思路

首先 $i + j \le 2n$，所以取 $a_i > 2n$ 一定不会添加规则 4 的限制。

若 $n < a_i \le 2n$，由规则 4，取 $i = n,j = a_i - n$，则 $a_n + a_{a_i-n} \in \{a_1, a_2, \cdots, a_n\}$，但 $a_n + a_{a_i-n} > a_n \ge a_1, a_2, \cdots, a_n$，矛盾。故 $a_i \not \in (n, 2n]$。

若 $\{a_1, a_2, \cdots, a_n\}$ 中有一段极长前缀 $\{a_1, a_2, \cdots, a_x\}$ 满足 $\forall i \le x,a_i = i$。则对于规则 4，若 $i + j \in \{a_1, a_2, \cdots, a_x\}$，则 $i + j \le x$，$a_i + a_j = i + j \le x$，对于规则 4 添加的所有限制均可满足。

对于 $x$ 分讨：

1. 若 $x < \lfloor \frac{n}{2} \rfloor$，则 $a_{x + 1} > x + 1$。由规则 3 的 $a_{x + 1} \not \in (x + 1, n]$ 和上面得到的 $a_{x + 1} \not \in (n, 2n]$，知 $a_{x + 1} > 2n$。则 $\{a_{x + 1}, a_{x + 2}, \cdots, a_n\}$ 内的元素在 $(2n, m]$ 之间任选一个子集均不违反条件。

2. 若 $\lfloor \frac{n}{2} \rfloor \le x < n$，则 $a_{x + 1} > x + 1$。显然要么 $a_{x + 1} \le n$，要么 $a_{x + 1} > 2n$。后者同上可任选子集，前者由规则 4 取 $i = x + 1,j = a_{x + 1} - (x + 1)$，而 $a_{x + 1} - (x + 1) \le n - (\lfloor \frac{n}{2} \rfloor + 1) \le \lfloor \frac{n}{2} \rfloor$，则 $a_{x + 1} + a_{a_{x + 1} - (x + 1)} = a_{x + 1} + a_{x + 1} - (x + 1) = 2a_{x + 1} - (x + 1) \in \{a_1, a_2, \cdots, a_n\}$。而 $a_{x+1} < 2a_{x + 1} - (x + 1) \le 2a_{x + 1} \le 2n$，但 $2a_{x + 1} - (x + 1) \not \in (n,2n]$，故 $a_{x + 1} < 2a_{x + 1} - (x + 1) \le n$。记 $a_y = 2a_{x + 1} - (x + 1)$。注意到 $y$ 是 $x + 1$ 后一个同样满足 $i < a_i \le n$ 的数，可以仿照由 $a_{x + 1}$ 推出 $a_y$ 的过程一直往后找这样的数。但序列是有限的，故可推出矛盾，只有 $a_{x + 1} > 2n$ 的情况。

3. 若 $x = n$，则 $\{a_1, a_2, \cdots, a_n\} = \{1, 2, \cdots, n\}$，显然合法。

由上述分类讨论，$a$ 由一段 $a_i = i$ 的前缀和一段 $a_i > 2n$ 的后缀拼接组成。设后缀长为 $i$，则相当于从 $(2n, m]$ 的 $m - 2n$ 个数中选出 $i$ 个数，方案数为 $\binom{m - 2n}{i}$。

故答案为 $\sum \limits _ {i = 0} ^ n \binom{m - 2n}{i}$。注意即使 $m - 2n < 0$，但只需 $m \ge n$，上述分讨的情况 3 就存在，答案为 $1$。

我们要求一段区间 $m$ 的答案，对于每个直接分开计算显然很困难，但我们可以利用 $m$ 取值的连续性，对于连续两个 $O(1)$ 转移答案。

当 $m - 2n \le n$ 即 $m \le 3n$ 时，答案为 $\sum \limits _ {i = 0} ^ {m - 2n} \binom{m - 2n}{i} = 2 ^ {m - 2n}$。

当 $m - 2n > n$ 即 $m > 3n$ 时，答案为 $\sum \limits _ {i = 0} ^ n \binom{m - 2n}{i} = \sum \limits _ {i = 0} ^ n (\binom{m - 2n - 1}{i - 1} + \binom{m - 2n -1}{i}) = -\binom{m - 2n - 1}{n} + 2\sum \limits _ {i = 0} ^ n \binom{m - 2n - 1}{i}$。这个 $\sum \limits _ {i = 0} ^ n \binom{m - 2n - 1}{i}$ 就是上一个的答案，而 $\binom{m - 2n - 1}{n}$ 可通过预处理阶乘和阶乘的逆 $O(1)$ 计算。

故时间复杂度为 $O(r)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define il inline
#define ll long long
using namespace std;
const int P1=998244353;
const int P2=1e9+7;
const int N=40000000;
il int mul(int x,int y){
	return (ll)x*y%P1;
}
il int add(int x,int y){
	return x+y<P1?x+y:x+y-P1;
}
il int sub(int x,int y){
	return x<y?x-y+P1:x-y;
}
int fac[N+5],finv[N+5],f1,f2;
il int qp(int x,int y=P1-2){
	int res=1;
	while(y){
		if(y&1) res=mul(res,x);
		y>>=1;x=mul(x,x);
	}
	return res;
}
ll n;int l,r;
void init(){
	fac[0]=1;
	for(int i=1;i<=r;i++) fac[i]=mul(fac[i-1],i);
	finv[r]=qp(fac[r]);
	for(int i=r;i;i--) finv[i-1]=mul(finv[i],i);
}
il int cb(int x,int y){
	if(x<y||x<0||y<0) return 0;
	return mul(fac[x],mul(finv[y],finv[x-y]));
}
int cn,cur,ans;
int main(){
	scanf("%lld%d%d",&n,&l,&r);
	if(r<n){
		printf("0\n");
		return 0;
	}
	init();
	for(int m=n;m<=r;m++){
		if(m==2*n) cn=1;
		if(m>=l){
			if(m<2*n) ans^=m;
			else ans^=(ll)m*cn%P2;
		}
		if(m>=2*n) cn=sub(add(cn,cn),cb(m-2*n,n));
	}
	printf("%d",ans);
	return 0;
}
```
