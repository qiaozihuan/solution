[Link](https://www.luogu.com.cn/problem/P9108)

 _~~NOIP 模拟赛 T1，场切的第一道紫，纪念一下~~_ 。

（upd on 9.15）感谢@鱼跃于渊的提醒，时间复杂度已修改正确。

简要题意：

> 给出正整数 $N,M$，求出满足条件的长度为 $N$ 的区间序列 $\{[L_1,R_1],[L_2,R_2],\cdots,[L_N,R_N]\}$ 的个数：
> - $L,R$ 的值域为 $[1,M]$ 中的正整数，且 $\forall i \in [1,N],L_i\le R_i$。
> - $\forall i \in [1,N-1]$，$[L_i,R_i]$ 和 $ [L_{i+1},R_{i+1}]$ 有交。

计数题，这里不好直接算答案，考虑 dp。容易想到状态 $f(n,l,r)$ 表示前 $n$ 个区间的答案，且第 $n$ 个区间为 $[l,r]$。从 $i'\le j,j'\ge i$ 的 $f(n-1,i',j')$ 转移到 $f(n,i,j)$，时间复杂度 $O(NM^4)$。

考虑优化这个做法，状态数太多了，我们直接考虑干掉 $i,j$ 中的一维，不妨只保留 $i$。记 $f(n,i)$ 为前 $n$ 个区间的答案，且当前区间的右端点为 $i$。对称的可以设 $g(n,i)$ 为当前区间左端点为 $i$。直接考虑 $f(n,i)$ 从哪里转移来是复杂的，简单容斥一下，用所有 $n-1$ 的方案数之和减去不交区间的方案数：

$$f(n,i)=i\sum_{j=1}^{M}f(n-1,j)-\sum_{r=1}^{i-1}(i-r)f(n-1,r)-i\sum_{l=i+1}^M g(n-1,l)$$

$$g(n,i)=(m-i+1)\sum_{j=1}^{M}f(n-1,j)-\sum_{l=i+1}^{M}(l-i)g(n-1,l)-\sum_{r=1}^{i-1} f(n-1,r)$$

以 $f(n,i)$ 为例具体解释上述转移：右端点为 $i$ 的 $i$ 区间有 $i$ 种。除掉左边区间（右端点为 $r$）与 $i-r$ 个区间不交、右边区间（左端点为 $l$）与 $i$ 个区间不交；$g(n,i)$ 同理，有 $\sum_{i=1}^M f(n,i)=\sum_{i=1}^M g(n,i)$。

初始状态 $f(1,i)=i,g(1,i)=m-i+1$。最终答案为 $\sum_{i=1}^M f(N,i)$。

显然可以对 $f,g$ 分别做前缀和、后缀和来优化，时间复杂度 $O(NM)$。

```cpp
#include<bits/stdc++.h>
#define FIO(file) freopen(file".in","r",stdin),freopen(file".out","w",stdout)
using namespace std;

static char buf[1000000],*p1=buf,*p2=buf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
inline int wrd(){int x=0,f=1;char c=getchar();while(c<'0' || c>'9'){if(c=='-') f=-1;c=getchar();}while(c>='0' && c<='9') {x=(x<<3)+(x<<1)+c-48;c=getchar();}return x*f;}
inline void write(int x){static char buf[20];static int len=-1;if(x<0)putchar('-'),x=-x;do buf[++len]=x%10,x/=10;while(x);while(len>=0)putchar(buf[len--]+48);}

int n,m,mod,as;
vector<int> f,g,pr[2],sf[2];
void ad(int &a,int b){(a+=b)>=mod&&(a-=mod);}

void init(){
	for(int i=1;i<=m;++i){
		pr[0][i]=(pr[0][i-1]+f[i])%mod;
		pr[1][i]=(pr[1][i-1]+1ll*f[i]*i%mod)%mod;
	}
	for(int i=m;i;--i){
		sf[0][i]=(sf[0][i+1]+g[i])%mod;
		sf[1][i]=(sf[1][i+1]+1ll*g[i]*i%mod)%mod;
	}
}

signed main(){
	n=wrd(),m=wrd(),mod=wrd();
	for(int i=1;i<=n;++i) f.resize(m+2);
	for(int i=1;i<=n;++i) g.resize(m+2);
	for(int o=0;o<2;++o) pr[o].resize(m+2);
	for(int o=0;o<2;++o) sf[o].resize(m+2);

	for(int i=1;i<=m;++i) f[i]=i,g[i]=m-i+1;
	init();
	
	for(int k=2;k<=n;++k){
		int sum=pr[0][m];
		
		for(int i=1;i<=m;++i){
			f[i]=1ll*i*sum%mod;
			ad(f[i],mod-1ll*i*pr[0][i-1]%mod);
			ad(f[i],pr[1][i-1]);
			ad(f[i],mod-1ll*i*sf[0][i+1]%mod);
		}
		for(int i=1;i<=m;++i){
			g[i]=1ll*sum*(m-i+1)%mod;
			ad(g[i],mod-sf[1][i+1]);
			ad(g[i],1ll*i*sf[0][i+1]%mod);
			ad(g[i],mod-1ll*(m-i+1)*pr[0][i-1]%mod);
		}
		init();
	}
	write(pr[0][m]); 
}
```
