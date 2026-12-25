真就纯数论题。

拿到题的第一眼我们可以发现它在求 $n-\sum_{i=1}^n\mu^2(i)$，但是显然推完式子后你需要大量卡常在加入一点选择性眼瞎寄巧。

我们返璞归真一下，对于每一个数 $p$，它的贡献是 $\frac 1{p^2}$。

那么你现在要求总概率 $1-\prod_{p\in P} (1-\frac 1 {p^2})$。

我们有欧拉乘积公式 $\sum_{n\in N^+} n^{-s}=\prod_{p\in P} (1-p^{-s})^{-1}$。

$$
\begin{aligned}
\sum_{n\in N^+} n^{-s}=\prod_{p\in P} (1-p^{-s})^{-1}\\
\implies\sum_{n\in N^+} n^{-2}=\prod_{p\in P} (1-p^{-2})^{-1}\\
\implies\frac 1 {\sum_{n\in N^+} \frac 1 {n^2}}=\prod_{p\in P} (1-\frac 1 {p^2})
\end{aligned}
$$

右边这一坨是我们要求的，左边这一坨的分母是我们熟悉的巴塞尔问题，它等于 $\frac {\pi^2}6 $。

所以最终概率是 $1-\frac 6{\pi^2}$。

再把它乘上一个 $n$，你就有一个 $O(T)$ 的做法了。

```cpp
#include<bits/stdc++.h>
using namespace std;
// #pragma GCC optimize(1)
// #pragma GCC optimize(2)
// #pragma GCC optimize(3,"Ofast")
#define int long long
#define y0 Y0
#define y1 Y1
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define min(a,b) (a<b?a:b) 
#define max(a,b) (a>b?a:b)
#define P pair<int,int>
#define x first
#define y second
#define modd(x) (((x)%mod+mod)%mod) 
#define rd read()
#define lowbit(x) ((x)&(-x))
#define abs(x) ((x)<0?-(x):(x))
#define submod(x,y,mod) (((x-=y)<0)&&(x+=mod))
#define addmod(x,y,mod) (((x+=y)>=mod)&&(x-=mod))
mt19937 rnd(time(0));
char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline int read(int u=0, char c=getchar(), bool f=false){
	for(;!isdigit(c);c=getchar()) f|=c=='-';
	for(;isdigit(c);c=getchar()) u=(u<<1)+(u<<3)+(c^'0');
	return f?-u:u;
}
inline void wt(int x){
	if(x<0) x=-x,putchar('-');
	if(x>9) wt(x/10);
	putchar((x%10)^'0');
}
inline void wt(int x,char k){wt(x),putchar(k);}
const int inf=~0U>>1,linf=~0ULL>>1;
const int mod=998244353,g=3,gi=332748118;
const int N=2e5+10;
const double pi=acos(-1),x=1-6/(pi*pi);
int T,n;
main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	T=rd;
	while(T--){
		n=rd;
		wt(n*x,'\n');
	}
	return 0;
}
```
