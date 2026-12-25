随机跳到的小清新数论题。
### 题意
$T$ 次询问，每次给定 $l$ 和 $r$，求：
$$\prod_{i=l}^r\prod_{j=1}^i(\frac{i}{j})^{\lfloor \frac{i}{j} \rfloor}$$
对 $19260817$ 取模。
### 分析
我们考虑求出每一个
$$\prod_{j=1}^i(\frac{i}{j})^{\lfloor \frac{i}{j} \rfloor}$$
然后对它求前缀积。

现在看这个柿子，拆一下分子分母，对于分子：
$$\prod_{j=1}^ii^{\lfloor \frac{i}{j} \rfloor}=i^{\sum_{j=1}^i{\lfloor \frac{i}{j} \rfloor}}$$
求这个指数一般用整除分块，但这里对于每个 $i$ 做一遍整除分块无法接受，所以我们要充分利用前面的计算结果，考虑 $i-1$ 到 $i$ 的指数变化，相当于：
$$\sum_{j=1}^{i}{\lfloor \frac{i}{j} \rfloor-\lfloor \frac{i-1}{j} \rfloor}$$
这个某一项有贡献的充要条件是 $j|i$ 且贡献为 $1$，所以我们预处理每个数的因数个数，这里复杂度调和级数 $O(n\ln n)$。

然后看分母：
$$\prod_{j=1}^i j^{\lfloor \frac{i}{j} \rfloor}$$

一样的思路，考虑从 $i-1$ 到 $i$ 的增量，还是当 $j|i$ 时会乘上 $j$ 的贡献。我们发现把 $i$ 的因数两两配对，大多数都能配成 $i$，完全平方特判即可。所以我们预处理的应该是 $i$ 小于 $\lceil \sqrt i \rceil$ 的因数个数。

这样就可以 $O(n\ln n)$ 预处理，然后快速幂 $O(n\log n)$ 求出答案了，分子分母除一下，维护一个前缀积和逆元，最后每次 $O(1)$ 询问即可。

总复杂度 $O(n\log n+T)$，值得注意的是输出换行建议用```"\n"```，```endl```是龟速换行。
### 代码
```cpp
//From: ifffer_2137
#include <bits/stdc++.h>
using namespace std;
#define inf 0x7fffffff
#define eb emplace_back
#define pii pair<int,int>
#define mkpr make_pair
#define fir first
#define sec second
inline int read(){
    char ch=getchar();int x=0,w=1;
    while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+ch-48,ch=getchar();return w==1?x:-x;
}
const int N=1e6;
const int maxn=1e6+5;
const int mod=19260817;
int qpow(int a,int x){
	int s=1;
	while(x){
		if(x&1) s=1ll*s*a%mod;
		a=1ll*a*a%mod;
		x>>=1;
	}
	return s;
}
int T,l,r;
int cnt[maxn];
int den[maxn],pw[maxn],mul[maxn],inv[maxn];
signed main(){
	cin.tie(0),cout.tie(0);
	for(int i=1;1ll*i*(i+1)<=N;i++){
		for(int j=1ll*i*(i+1);j<=N;j+=i){
			cnt[j]++;
		}
	}
	mul[0]=1,inv[0]=1;
	den[1]=1,pw[1]=1,mul[1]=1,inv[1]=1;
	for(int i=2;i<=N;i++){
		pw[i]=pw[i-1]+cnt[i]*2;
		int sq=sqrt(i);
		den[i]=1ll*den[i-1]*qpow(i,cnt[i])%mod;
		if(sq*sq==i) den[i]=1ll*den[i]*sq%mod,pw[i]++;
		mul[i]=1ll*mul[i-1]*qpow(i,pw[i])%mod*qpow(den[i],mod-2)%mod;
		inv[i]=qpow(mul[i],mod-2);
	}
	T=read();
	while(T--){
		l=read(),r=read();
		cout<<1ll*mul[r]*inv[l-1]%mod<<"\n";
	}
	return 0;
}
```
