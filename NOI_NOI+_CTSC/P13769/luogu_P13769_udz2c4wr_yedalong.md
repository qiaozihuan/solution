[![](https://img.shields.io/badge/Luogu-P13769-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P13769)

此文章可能跟[这篇文章](https://www.luogu.com.cn/article/477kv1vh)的内容有一些重复，但是由于[这篇文章](https://www.luogu.com.cn/article/477kv1vh)有一些笔误，且我想写篇文章以防我忘记这道题，于是就有了此文章。

## Solution

题目要我们求的就是在一个 $n\times n$ 的点阵图内，穿过至少 $2$ 个点的直线数量。

很容易想到枚举斜率。斜率我们可以用一个既约向量 $(u,v)$ 表示，其中 $\gcd(u,v)=1$，即一条直线的 $\Delta x$ 和 $\Delta y$，就是一条直线横纵坐标的变化量。我们来思考一下长度为单位 $1$ 的且斜率为 $(u,v)$ 的线段有多少条。显然确定一个端点就可以了。由于变化量分别为 $u$ 和 $v$，所以其中一端点可以出现的地方为一个长和宽分别为 $n-u$ 和 $n-v$ 的一个矩形，所以数量也就是 $(n-u)(n-v)$。但是还会出现重合在一条直线上的，假如一条直线上有 $k$ 条同样的 $(u,v)$ 线段，那么我们就要废掉 $k-1$ 条，仔细思考就发现这其实是单位长度为 $2$ 的线段在这条直线上的数量，仿照上面，我们就可以得到单位长度为 $2$ 的线段数量 $(n-2u)(n-2v)$。所以当斜率为 $(u,v)$ 时直线数量就为 $(n-u)(n-v)-(n-2u)(n-2v)$。把它完整地表示出来，如下：
$$
\begin{align*}
    \mathrm{ans} &= \sum_{i=1}^{n-1} \sum_{j=1}^i \left( (n-i)(n-j) - (n-2i)(n-2j)[\gcd(i,j)=1 \land n>2i] \right) \\
    &= \sum_{i=1}^{n-1} \sum_{j=1}^i (n-i)(n-j)[\gcd(i,j)=1] - \sum_{i=1}^{\left\lfloor\frac{n-1}{2}\right\rfloor} \sum_{j=1}^i (n-2i)(n-2j)[\gcd(i,j)=1]
\end{align*}
$$
发现左右两边很像，也就是只要我会了左边，右边也会了，因此只分析左边。
$$
\begin{align*}
    & \sum_{i=1}^{n-1}\sum_{j=1}^i (n-i)(n-j)[\gcd(i,j)=1] \\
    =& \sum_{i=1}^{n-1}\sum_{j=1}^i (n^2-ni-nj+ij)[\gcd(i,j)=1] \\
    =& n^2\sum_{i=1}^{n-1}\varphi(i) - n\sum_{i=1}^{n-1}i\varphi(i) - n\sum_{i=1}^{n-1}\sum_{j=1}^i j[\gcd(i,j)=1] + \sum_{i=1}^{n-1}i\sum_{j=1}^i j[\gcd(i,j)=1]
\end{align*}
$$
前两个我们都会，后两个怎么算？  
可以参考一下这一题：[P1891 疯狂 LCM](https://www.luogu.com.cn/problem/P1891)。

我们会发现与 $n$ 互质的数会以加和为 $n$ 的形式成对出现，原因是欧几里得算法 $\gcd(a,b)=\gcd(a,a-b)$，当 $a$ 和 $b$ 互质时，$a$ 和 $a-b$ 也互质，所以这个我会做！答案就是 $\frac{\varphi(n)n}{2}$，由于要处理 $n=1$ 的情况，所以修正一下就是 $\frac{\varphi(n)n+1}{2}$。

然后就可以维护四个前缀和，虽然这些柿子挺复杂的，但代码其实也很复杂（？）。
:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e6+3,N=1e7+5;
int Q,n,phi[N],a,b,c,d,e,f,g,h,qz1[N],qz2[N],qz3[N],qz4[N],t[N];
vector<int> prime;
inline int read(){
	int res=0;
	char ch=getchar_unlocked();
	while(ch<'0'||ch>'9') ch=getchar_unlocked();
	while(ch>='0'&&ch<='9') res=(res<<1)+(res<<3)+(ch^48),ch=getchar_unlocked();
	return res;
}
void print(int num){
	if(num>9) print(num/10);
	putchar(num%10+'0');
}
void solve(){
	n=read();
	a=n*n%mod*qz1[n-1]%mod;
	b=n*qz2[n-1]%mod;
	c=n*qz3[n-1]%mod;
	d=qz4[n-1];
	e=n*n%mod*qz1[(n-1)/2]%mod;
	f=2*n%mod*qz2[(n-1)/2]%mod;
	g=2*n%mod*qz3[(n-1)/2]%mod;
	h=4*qz4[(n-1)/2]%mod;
	if(n==1) putchar('0'),putchar('\n');
	else print(((4*(a-b-c+d-e+f+g-h)%mod-2*n%mod+6)%mod+mod)%mod),putchar('\n');
}
signed main(){
	phi[1]=1;
	for(int i = 2;i<=N-5;i++){
		if(!phi[i])
			phi[i]=i-1,
			prime.push_back(i);
		for(auto p:prime){
			if(i*p>1e7) break;
			if(i%p==0){
				phi[i*p]=p*phi[i];
				break;
			}
			phi[i*p]=phi[i]*phi[p];
		}
	}
	for(int i = 1;i<=N-5;i++)
		t[i]=(phi[i]*i+1)/2%mod,
		qz1[i]=(qz1[i-1]+phi[i])%mod,
		qz2[i]=(qz2[i-1]+i*phi[i])%mod,
		qz3[i]=(qz3[i-1]+t[i])%mod,
		qz4[i]=(qz4[i-1]+t[i]*i)%mod;
	Q=read();
	while(Q--) solve();
	return 0;
}
