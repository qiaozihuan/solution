蓝桥杯是套路大赛吗？

不难找到合法 $a$ 的充要条件：

$a_0=0,a_1=1$，对于剩下的 $a_i$ 需要 $a_i\geq 1,a_i\leq a_{i-1}+1$。

我们有一个显然的 dp，但它没法优化。

套路地考虑其差分数组，并对 $-1$ 段分别求解最后相乘。

记 $a_l,a_r\neq -1$ 并且夹着一段 $-1$。记 $a_{l+1}-a_l,\ldots,a_r-a_{r-1}$ 为 $s_0,\ldots,s_{r-l-1}$。

计数 $s$ 的数目，$s$ 满足：

- $s_i\leq 1$。
- 对于任意 $0\leq i\leq r-l-1$，$a_l+\sum_{j=0}^is_j+i+1\geq 1$。

套路地（比如 AGC023C），转化为计数 $c$，其中 $c_i=s_i-1$。

接着就是格路计数反射容斥。特殊地，当末尾一段 $-1$ 时枚举 $a_n$ 即可。

时间复杂度 $O(n)$。

参考代码：

```c++
#include<bits/stdc++.h>
#define ll long long
#define rg register
#define pb push_back
#define ppb pop_back
#define ld long double
#define fo(i,l,r) for(rg int i=(l);i<=(r);++i)
#define rp(i,r,l) for(rg int i=(r);i>=(l);--i)

using namespace std;

const int N=2e6+5;
const int mod=1e9+7;

int fac[N],inv[N];
inline int qp(rg int a,rg int b=mod-2) {
	rg int s=1;while(b) {
		if(b&1) s=1ll*s*a%mod;
		a=1ll*a*a%mod;b>>=1;
	} return s;
}
inline int add(rg int x,rg int y) { return x+y<mod?x+y:x+y-mod; }
inline int dec(rg int x,rg int y) { return x-y<0?x-y+mod:x-y; }
inline void ADD(rg int&x,rg int y) { x=x+y<mod?x+y:x+y-mod; }
inline void DEC(rg int&x,rg int y) { x=x-y<0?x-y+mod:x-y; }
inline int C(rg int m,rg int n) { return (m<n||m<0||n<0)?0:1ll*fac[m]*inv[n]%mod*inv[m-n]%mod; }
int sf[N],isf[N];
inline void init(rg int n) {
	inv[0]=fac[0]=sf[0]=1;
	fo(i,1,n) fac[i]=1ll*fac[i-1]*i%mod,sf[i]=1ll*sf[i-1]*fac[i]%mod;
	isf[n]=qp(sf[n]);inv[n]=1ll*isf[n]*sf[n-1]%mod;
	rp(i,n-1,1) isf[i]=1ll*isf[i+1]*fac[i+1]%mod,inv[i]=1ll*isf[i]*sf[i-1]%mod;
}

int n,a[N],ans=1;
int check() {
	if(a[1]>0||abs(a[2])!=1) return 1;
	fo(i,2,n) if(a[i]==0) return 1;
	return 0;
}
int qwq(int m,int n) {
	return C(m+n,n);
}
int calc(int m,int n,int x) {
	if(n>=x+m||n<0) return 0;
	if(n<x) return qwq(m,n);
	return dec(qwq(m,n),qwq(n-x,m+x));
}

int main() {
//	freopen("in.txt","r",stdin);
//	freopen("out.txt","w",stdout);
	init(2e6);
	scanf("%d",&n);
	fo(i,1,n) scanf("%d",&a[i]);
	if(check()) return puts("0"),0;
	a[1]=0;a[2]=1;
	
	fo(i,1,n) {
		if(a[i]==-1) {
			int j=i;
			while(j<n&&a[j+1]==-1) j++;
			int l=i-1,r=j+1,nw=0;
			if(r==n+1) {
				r=n;
				fo(x,1,n-1) {
					ADD(nw,calc(r-l-1,-(x-r-a[l]+l),a[l]+1));
				}
			} else {
				nw=calc(r-l-1,-(a[r]-r-a[l]+l),a[l]+1);
			}
			ans=1ll*ans*nw%mod;
			i=j;
		}
	}
	printf("%d",ans);
}
```
