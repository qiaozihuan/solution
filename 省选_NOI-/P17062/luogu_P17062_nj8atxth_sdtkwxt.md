题目大意：给定 $k,n$，构造 $k$ 颗骰子（每颗面数 $\ge 1$），面数总和为 $n$，数字 $1\sim n$ 在所有面上**恰好出现一次**。每颗骰子各面等概率，要求 $k$ 人各掷一颗后，每人获胜（自己点数最大）概率相等（均为 $1/k$）。输出任意构造方案或报告无解（`NO`）。  

$1\le k\le 500,\;1\le n\le 10^6$。

---

此处仅展示具体构造法，不展示思路（毕竟构造题就是玄学）。

注意到 $n<\frac{k(k+1)}{2}$ 时无解，~~证明留做习题~~严格证明较复杂，证明不是本篇题解的重点。

否则，构造法如下：

维护当前剩余数字区间 $[L,R]$，初始 $L=1,R=n$。

对于 $i=1,2,\dots,k-1$：

1. 取出当前区间中最小的 $k-i$ 个数：$L,L+1,\cdots,L+(k-i)-1$；
2. 再取出当前区间中最大的 $1$ 个数：$R$；
3. 将这两部分（共 $k-i+1$ 个数）作为第 $i$ 个骰子的面；
4. 更新 $L \gets L+(k-i)$，$R \gets R-1$。

最后，将剩余区间 $[L,R]$ 中的所有数全部分配给第 $k$ 个骰子。

分配完后大概长这样：
$$
\begin{aligned}
i=1:(1,2,\cdots,k-1&,n) \\
i=2:(k,k+1,\cdots,2k-3&,n-1) \\
i=3:(2k-2,2k-1,\cdots,3k-6&,n-2)\\
\cdots\\
i:((i-1)k-\frac{(i-1)i}{2}+1,\cdots,ik-\frac{i(i+1)}{2}&,n-i+1)\\
\cdots\\
i=k-1:(\frac{(k-1)k}{2}&,n-k+2)\\
i=k:(\frac{(k-1)k}{2}+1,\frac{(k-1)k}{2}+2,\cdots&,n-k+1)
\end{aligned}
$$
这样写可能太抽象了，来个更形象，更便于理解的：设 $k=5,n=20$，则构造法如下：

$$
\begin{aligned}
i=1&:(1,2,3,4,20)\\
i=2&:(6,7,8,19)\\
i=3&:(8,9,18)\\
i=4&:(10,17)\\
i=5&:(11,12,13,14,15,16)
\end{aligned}
$$
下面证明公平性：

* 为了说明更形象，我们假设是从第一个人到最后一个人依次掷，显然这不影响每个人的胜率。
* 因为第一个人有 $k-1$ 个全场最小点（掷到直接寄）和一个全场最大点（掷到直接赢），所以 $\frac{1}{k}$ 的概率赢，$\frac{k-1}{k}$ 的概率寄。
* 在第一个人已经寄掉了的情况下第二个人才有赢的机会，把第一个人直接踢出去，则此时第二个人有 $k-2$ 个全场最小点和一个全场最大点，$\frac{1}{k-1}$ 的概率赢，$\frac{k-2}{k-1}$ 的概率寄。根据乘法原理，总的来看，第二个人取得赢的概率是 $\frac{k-1}{k}\times\frac{1}{k-1}=\frac{1}{k}$。
* 在前两个人都寄掉了的情况下第三个人才有赢的机会，再把第二个人直接踢出去，则此时第三个人有 $k-3$ 个全场最小点和一个全场最大点，$\frac{1}{k-2}$ 的概率赢，$\frac{k-3}{k-2}$ 的概率寄。根据乘法原理，总的来看，第三个人取得赢的概率是 $\frac{k-1}{k}\times\frac{k-2}{k-1}\times\frac{1}{k-2}=\frac{1}{k}$。
* ……
* 在前 $i-1$ 个人都寄掉了的情况下第 $i(2\le i<k)$ 个人才有赢的机会，再把第 $i-1$ 个人直接踢出去，则此时第三个人有 $k-i$ 个全场最小点和一个全场最大点，$\frac{1}{k-i+1}$ 的概率赢，$\frac{k-i}{k-i+1}$ 的概率寄。根据乘法原理，总的来看，第 $i$ 个人取得赢的概率是 $\frac{1}{k-i+1}\times \prod_{j=1}^{i-1}\frac{k-j}{k-j+1}=\frac{1}{k}$。
* 在前 $k-1$ 个人都寄掉了的情况下，最后一个人不用掷都已经赢了。根据加法原理，他的胜率为 $1-(k-1)\frac{1}{k}=\frac{1}{k}$。

这样，我们就证明了构造出的分配满足每个人获胜概率均为 $\frac{1}{k}$，并且总面数恰好为 $n$。

时间复杂度：$O(n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define CSP2026 using
#define RP namespace
#define PLUSPLUS std
CSP2026 RP PLUSPLUS;
#define debug(x) cout<<"clock="<<clock()<<' '<<#x<<'='<<(x)<<'\n'
//#define getchar getchar_unlocked
using ll=long long;
inline int rd(){int x=0,f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
inline ll rdll(){ll x=0;int f=1;char ch=getchar();for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;for(;isdigit(ch);ch=getchar())x=(x<<3)+(x<<1)+(ch^48);return x*f;}
signed main(){
	int k=rd(),n=rd(),l=1,r=n;
	if(n<((k*(k+1))>>1))return cout<<"NO\n",0;
	for(int i=1;i<k;++i){
		cout<<k-i+1<<' ';
		for(int j=1;j<=k-i;++j)cout<<(l++)<<' ';
		cout<<(r--)<<'\n';
	}cout<<r-l+1<<' ';
	for(int i=l;i<=r;++i)cout<<i<<" \n"[i==r];
}
```
