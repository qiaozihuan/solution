# [P8058](https://www.luogu.com.cn/problem/P8058) 题解

由于本人遇到这题时是加强版，$n\le 10^7$，因此思路更像是解决加强版的。

这是一个不使用 stern-brocot tree 的 $O(n + \sqrt{n} \times \log^2 n)$ 做法。

首先我们考虑对于一个分数 $\frac{q}{p}$，求出小于他的最简分数数量，是：

$$

 \sum_{i=1}^{n} \sum_{j=1}^{i} [\gcd(i,j)=1][\frac{j}{i} \le \frac{q}{p}]

$$

这个 $\gcd=1$ 有点恶心，考虑基础莫反变成：

$$

 \sum_{d=1}^{n} \mu(d) \sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor\frac{n}{d}\rfloor}[\frac{j}{i} \le \frac{q}{p}]

$$

缩放了一点限制。

我们首先对他整除分块，于是问题就变成了求 $O(\sqrt{n})$ 次 

$$

\sum_{i=1}^{n}\sum_{j=1}^{n}[\frac{j}{i} \le \frac{q}{p}]\\

= \sum_{i=1}^{n} \lfloor i\times \frac{q}{p} \rfloor

$$

这可以直接类欧几里德完成。

现在，我们会求一个分数的排名了，我们显然可以二分。而直接对答案分数二分是困难的，因此我们此时有两种思路，把分数映射成小数二分，或把所有分数映射成同底的分数进行二分。

对于任意两个分数 $\frac{a}{b},\frac{c}{d}$，我们希望找到一个 $x$ 使得 $x \times (\frac{a}{b}-\frac{c}{d})>1$，此时所有分数都能够对应一段 $\frac{i}{x}$ 的区间，然后我们就进行同分母的分数二分了。

式子变成 $x \ge \frac{ac}{bc-ad}$，此时 $bc-ad$ 是可以取到 $O(1)$ 的，$ac$ 是可以取到 $O(n^2)$ 的，因此我们 $x$ 需要取到 $n^2$，此时就可以二分了。

二分出最小的 $\frac{i}{x}$ 的排名是 $k$ 的，然后找出所有位置在 $(\frac{i-1}{x},\frac{i}{x}]$ 之间的分数是容易 $O(n)$ 的。（如果有多个，那这些数一定相等，取最小的即可）

因此总复杂度就变成了 $O(n + \sqrt{n} \times \log^2 n)$。

代码如下：

```cpp

/*
P8058.cpp
File IO
*/
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<cassert>
#define ll long long
#define i128 __int128
#define db double

using namespace std;
const db eps=1e-6;
const int inf=0x3f3f3f3f;
const ll lnf=(ll)1e18+10;
ll read() {
	ll o=0,w=1;char c=getchar();
	while(c<'0'||c>'9') {if(c=='-') w=-1;c=getchar();}
	while(c>='0'&&c<='9') {o=o*10+c-'0';c=getchar();}
	return o*w;
}

namespace dada {

const int N=1e7+10;
int n;
ll k;
int pri[N],cnt;
bool ntp[N];
int mu[N],summu[N];
i128 EL(i128 a,i128 b,i128 c,i128 n) {
	if(!a) return (b/c)*(n+1);
	if(b>=c||a>=c) return (a/c)*n*(n+1)/2+(b/c)*(n+1)+EL(a%c,b%c,c,n);
	else {
		i128 m=(a*n+b)/c;
		return n*m-EL(c,c-b-1,a,m-1);
	}
}
ll Calc(ll p,ll q) {
	ll res=0;
	for(int l=1,r;l<=n;l=r+1) {
		r=n/(n/l);
		res=(res+(summu[r]-summu[l-1])*EL(p,0,q,n/l));
	}
	return res;
}
int Main() {
	n=read(),k=read();
	mu[1]=1;
	for(int i=2;i<=n;i++) {
		if(!ntp[i]) {
			pri[++cnt]=i;
			mu[i]=-1;
		}
		for(int j=1;j<=cnt&&i*pri[j]<=n;j++) {
			ntp[i*pri[j]]=1;
			if(i%pri[j]==0) {
				mu[i*pri[j]]=0;
				break;
			}
			mu[i*pri[j]]=-mu[i];
		}
	}
	for(int i=1;i<=n;i++) summu[i]=summu[i-1]+mu[i];
	ll l=1,r=1ll*n*n,res=-1;
	while(l<=r) {
		ll mid=(l+r)/2;
		if(Calc(mid,1ll*n*n)>=k) res=mid,r=mid-1;
		else l=mid+1;
	}
	assert(res!=-1);
	// cerr<<res<<'\n';
	pair<ll,ll> ans(inf,1),tmp(res-1,1ll*n*n);
	for(int i=1;i<=n;i++) {
		pair<ll,ll> cur((i128)tmp.first*i/tmp.second+1,i);
		if(cur.first*ans.second<ans.first*cur.second) ans=cur;
	}
	printf("%lld %lld\n",ans.first,ans.second);
	return 0;
}






}

int main() {
	int T=1;
	while(T--) {dada::Main();}
	return 0;
}

/*
cd P8058
g++ P8058.cpp -o P8058 -std=c++14 -Wall -O2 -static -lm 
time ./P8058
cp 1.in .in
diff .out 1.ans -w | head -n 10
*/



```
