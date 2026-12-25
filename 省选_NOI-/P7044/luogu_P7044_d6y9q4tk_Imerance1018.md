为了讲解方便，约定：若 $y <0$，则 $\dbinom{x}{y}=0$。


### Description

[传送门](https://www.luogu.com.cn/problem/P7044)

### Solution

定义 $pos_i$ 使得 $s_i$ 刚好与 $s_{pos_i}$ 匹配上。可以使用一个栈求出 $pos_i$。

当然，如果 $s_i$ 是左括号，且没有右括号匹配，那么 $pos_i=n+1$。反之，如果 $s_i$ 是右括号，且没有左括号匹配，那么 $pos_i=0$。

然后我们来看 $k=1$ 的情况。考虑拆贡献，发现如果 $s_i$ 是左括号，那么 $s_i$ 会对所有满足 $1 \le l \le s_i \le r < pos_i$ 的二元组 $(l,r)$ 产生 1 的贡献。

反之，如果 $s_i$ 是右括号，那么 $s_i$ 会对所有满足 $pos_i < l \le i \le r \le n$ 的二元组 $(l,r)$ 产生 1 的贡献。

我们可以推广一下：当 $k \ge 1$ 时，如果 $s_i$ 是左括号，那么 $s_i$ 会对所有满足 $1 \le l_1 \le l_2 \le \ldots \le l_k \le i \le r_1 \le r_2 \le \ldots \le r_k \le n$ 且 $r_1 < pos_i$ 的两个序列 $l_k$ 和 $r_k$ 产生 1 的贡献。（事实上这个 1 是被加到左端点为 $l_1$，右端点为 $r_k$ 的字串的答案里去的）

反之，如果 $s_i$ 是右括号，那么 $s_i$ 会对所有满足 $1 \le l_1 \le l_2 \le \ldots \le l_k \le i \le r_1 \le r_2 \le \ldots \le r_k \le n$ 且 $l_k > pos_i$ 的两个序列 $l_k$ 和 $r_k$ 产生 1 的贡献。

所以我们就将问题转化成了：对于每个 $s_i$ 求出满足上述条件的两个序列的个数。

那么如果 $s_i$ 是左括号，序列 $l_k$ 的个数就相当于从 $i$ 个数中取 $k$ 个且可相同的方案数，即把 $k$ 个相同的球放进 $i$ 个不同的盒子且允许空盒的方案数，由插板法可得答案为 $\dbinom{k+i-1}{i-1}$。

如果 $pos_i \neq n+1$，序列 $r_k$ 由于要满足 $r_1 < pos_i$，可以使用“正难则反”的思想。不考虑这个限制的方案数相当于 $k$ 个球放进 $n-i+1$ 个盒子且允许空盒，为 $\dbinom{k+n-i}{n-i}$，满足 $r_1 \ge pos_i$ 的方案数相当于 $k$ 个球放进 $n-pos_i+1$ 个盒子且允许空盒，为 $\dbinom{k+n-pos_i}{n-pos_i}$。所以序列 $r_k$ 的个数为 $\dbinom{k+n-i}{n-i}-\dbinom{k+n-pos_i}{n-pos_i}$。

当然，如果 $pos_i =n+1$，那么限制条件不存在，$r_k$
的个数即为 $\dbinom{k+n-i}{n-i}$，由于开头的约定，依然成立。

由乘法原理，$s_i$ 的总贡献为 $\dbinom{k+i-1}{i-1} \times (\dbinom{k+n-i}{n-i}-\dbinom{k+n-pos_i}{n-pos_i})$。

同样，如果 $s_i$ 为右括号，贡献就是 $\dbinom{k+n-i}{n-i} \times (\dbinom{k+i-1}{i-1}-\dbinom{k+pos_i-1}{pos_i-1})$。

预处理组合数，时间复杂度 $O(n)$。

### Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10,mod=998244353;
int n,k,pos[N],st[N],top,ans;
string s;
int fac[N*2],inv[N*2];//小心RE
void init()
{
	fac[0]=fac[1]=inv[1]=1;
	for(int i=2;i<=2e6;i++)
	{
		fac[i]=fac[i-1]*i%mod;
		inv[i]=(mod-inv[mod%i]*(mod/i)%mod)%mod;
	}
	inv[0]=1;
	for(int i=1;i<=2e6;i++)inv[i]=inv[i]*inv[i-1]%mod; 
}
int C(int n,int m)
{
	if(n<0||m<0||m>n)return 0;//约定
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main()
{
	init();
	cin>>n>>k>>s;
	s='*'+s;
	for(int i=1;i<=n;i++)
	{
		if(s[i]=='(')pos[i]=n+1;
		else pos[i]=0;
		if(s[i]=='(')
			st[++top]=i;
		else if(top)
		{
			pos[st[top]]=i;
			pos[i]=st[top];
			top--;
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(s[i]=='(')ans=(ans+C(k+i-1,i-1)*(C(k+n-i,n-i)-C(k+n-pos[i],n-pos[i])+mod)%mod)%mod;
		else ans=(ans+C(k+n-i,n-i)*(C(k+i-1,i-1)-C(k+pos[i]-1,pos[i]-1)+mod)%mod)%mod;
	}
	cout<<ans;
	return 0;
}
``````
