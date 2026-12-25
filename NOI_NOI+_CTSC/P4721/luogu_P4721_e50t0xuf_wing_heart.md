[博客原文](https://www.cnblogs.com/wingheart/p/18412826)

如果你不会 FFT、NTT 可以看上面链接。

# 分治 FFT

[Luogu 模板](https://www.luogu.com.cn/problem/P4721)

形如 $f_i=\sum_{j=1}^i f_{i-j}g_j$ 的卷积（$f_0$ 需要初值）。

一般的卷积我们是知道卷起来的两个多项式的系数的，但是这个卷积显然我们只知道 $g$ 的系数，却不知道 $f$ 的系数，那么如何卷呢？可以分治 FFT 解决。

它的思想类于 CDQ 分治。

要求 $f_{1 \sim n}$，先求 $f_{1 \sim mid}$，然后计算左边对右边的贡献，然后再递归计算右边。

左边对右边的贡献，即算 $\forall i \in [1,n],\sum_{j=1}^{mid} f_{j}g_{i-j}$，只需要对 $f,g$ 做一次 $O(n\log n)$ 的 FTT。

因为这个卷积不是标准卷积（指 $j$ 不是枚举到 $i$），因此我们可以给 $j>mid$ 的 $f_j$ 当做 $0$ 来做卷积。变成求 $\sum_{j=1}^i f_j g_{i-j}$。

然后我们再求 $f_{mid+1\sim r}$，因为左边已经对右边贡献过了，所以我们递归右边的时候，计算贡献不需要再带上左边。

整理一下，现在我们要计算 $f_{[l,r]}$：

1. 先递归算好 $f_{[l,mid]}$。
2. 算 $f_{[l,mid]}$ 对 $f_{[mid+1,r]}$ 的贡献。$f_i \gets \sum_{j=l}^{mid} f_j g_{i-j}$。
3. 递归计算 $f_{[mid+1,r]}$。

$f_i \gets \sum_{j=l}^{mid} f_j g_{i-j}$，这是一个标准卷积，FFT 时间复杂度是 $O(len \log len)$。

像这样分治下去，直到长度为 $1$ 时，不用卷积了，直接返回值。分治一共 $\log$ 层，每一层每个区间都要做 $O(len\log len)$ 的 FFT，总时间复杂度为 $O(n\log^2 n)$。

分治 NTT 同理。

```cpp
#include<bits/stdc++.h>
//#define LOCAL
#define sf scanf
#define pf printf
#define rep(x,y,z) for(int x=y;x<=z;x++)
#define per(x,y,z) for(int x=y;x>=z;x--)
using namespace std;
typedef long long ll;
const int N=2e5+7,mod=998244353,G=3,invG=332748118;
ll f[N],g[N],a[N],b[N];
int len;
int re[N];
ll ksm(ll a,ll b=mod-2) {
	ll s=1;
	while(b) {
		if(b&1) s=s*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return s;
}
void getrev(int len) {
	rep(i,1,(1<<len)-1) {
		re[i]=(re[i>>1]>>1)|((i&1)<<(len-1));
	}
}
void NTT(ll *c,int len,int type) {
	rep(i,0,(1<<len)-1) {
		if(i<re[i]) swap(c[i],c[re[i]]);
	}
	for(int k=1;k<(1<<len);k<<=1) {
		ll wn=ksm(type==1?G:invG,(mod-1)/(k<<1));
		for(int r=k<<1,j=0;j<(1<<len);j+=r) {
			ll w=1;
			for(int i=0;i<k;i++,w=w*wn%mod) {
				ll x=c[j+i],y=w*c[j+k+i]%mod;
				c[j+i]=(x+y)%mod;
				c[j+k+i]=(x-y+mod)%mod;
			}
		}
	}
}
int n;
void solve(int l,int r,int len) {
	if(len==0) return;
	if(l>=n) return;
	int mid=(l+r)>>1;
	ll inv=ksm(r-l);
	solve(l,mid,len-1);
	getrev(len);
	memset(a+(r-l)/2,0,sizeof(ll)*(r-l)/2);
	memcpy(a,f+l,sizeof(ll)*(r-l)/2);
	memcpy(b,g,sizeof(ll)*(r-l));
	NTT(a,len,1),NTT(b,len,1);
	rep(i,0,r-l-1) a[i]=a[i]*b[i]%mod;
	NTT(a,len,-1);
	rep(i,0,r-l-1) a[i]=a[i]*inv%mod;
	rep(i,(r-l)/2,r-l-1) f[l+i]=(f[l+i]+a[i])%mod;
	solve(mid,r,len-1);
} 
int main(){
	#ifdef LOCAL
	freopen("in.txt","r",stdin);
	freopen("my.out","w",stdout);
	#endif
	sf("%d",&n);
	rep(i,1,n-1) sf("%lld",&g[i]);
	while((1<<len)<n) len++;
	f[0]=1;
	solve(0,1<<len,len);
	rep(i,0,n-1) pf("%lld ",f[i]);
}
```
