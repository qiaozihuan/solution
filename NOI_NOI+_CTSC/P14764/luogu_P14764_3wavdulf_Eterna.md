[前置](https://www.luogu.com.cn/article/kku8g1t1)。

考虑预处理出 $f_{p,x}$ 表示在前缀 $[1,p]$ 中 $x$ 的出现次数。

那么询问就是找到最大的 $f_{r,x}-f_{l-1,x}=k$ 的位置。

这是两个数列 $f_{l-1},f_r$ 相减的形式，考虑对值域一维压位，相减与相加基本一样，取出 $=k$ 的位置同样也是简单的。

这样我们就轻松地做到了时空复杂度 $\mathcal{O}\left(\dfrac{nm \log n}{w}\right)$。

这个空间复杂度是不可接受的，但我们发现相邻的 $f_i$ 差别不大。可以在 $\mathcal{O}(\log n)$ 的时间复杂度从 $f_{x}$ 变为 $f_{x+1}$。

考虑设置阈值，只存下所有 $x$ 是 $B$ 的倍数的 $f_x$，然后询问时从上一个 $B$ 的倍数分别递推到 $l-1$ 和 $r$ 的位置即可。

空间复杂度是 $\mathcal{O}\left(\dfrac{n^2 \log n}{wB}\right)$，时间复杂度 $\mathcal{O}\left(\dfrac{nm \log n}{w}+mB \log n\right)$。

不妨将 $B$ 看作 $\mathcal{O}(\log n)$ 得到一个比较优美的复杂度：空间 $\mathcal{O}\left(\dfrac{n^2}{w}\right)$，时间 $\mathcal{O}\left(\dfrac{nm \log n}{w}\right)$。

实际上 $B$ 取一个很小的数就足够了，参考代码中有 $B=8$。将值离散化还可以得到一个更小的常数。

建议加入尽可能多的有用的剪枝。

```cpp
#include<bits/stdc++.h>
#define vc basic_string<ull>
#define ull unsigned long long
#define rd read()
#define gc pa == pb && (pb = (pa = buf) + fread(buf, 1, 100000, stdin), pa == pb) ? EOF : *pa++
using namespace std;
static char buf[100000], * pa(buf), * pb(buf);
inline int read(){
	register int x=0,s=gc;while(!isdigit(s))s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return x;
}
const int N=50105;const ull S=-1;
int n,m,v,a[N],p[N];vc f[N>>3][N>>6],e[N>>6];
inline vc g(int x,int u){
	vc res=f[x>>3][u];
	for(int i=((x>>3)<<3)+1;i<=x;++i){
		ull p=(1ull<<(a[i]&63)),P;int t=a[i]>>6;
		if(t!=u)continue;
		for(int j=0;j<res.size()&&p;p=P,++j)P=(p&res[j]),res[j]^=p;
		if(p)res+=p;
	}
	return res;
}
signed main(){
	n=rd;for(int i=1;i<=n;++i)p[i]=a[i]=rd;m=rd;
	sort(p+1,p+n+1),v=unique(p+1,p+n+1)-p-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(p+1,p+v+1,a[i])-p-1;
	for(int i=1;i<=n;++i){
		ull p=(1ull<<(a[i]&63)),P;int t=a[i]>>6;
		for(int j=0;j<e[t].size()&&p;p=P,++j)P=(p&e[t][j]),e[t][j]^=p;
		if(p)e[t]+=p;if(!(i&7))for(int j=0;j<=(v>>6);++j)f[i>>3][j]=e[j];
	}
	for(int i=1,l,r,k,lst=0;i<=m;++i){
		l=rd^lst,r=rd^lst,k=rd^lst,lst=-1;
		for(int j=(v>>6);~j;--j){
			vc o=g(r,j);if(__lg(k)>=o.size())continue;
			int h=0;vc d=g(l-1,j);ull p=0,P=0,is=-1;
			for(;h<d.size()&&is;p=P,++h)
				P=((p&d[h])|((d[h]|p)&(o[h]^S))),
				o[h]^=d[h]^p,is&=(k>>h&1?o[h]:(o[h]^S));
			for(;h<o.size()&&is;p=P,++h)
				P=p&(o[h]^S),o[h]^=p,is&=(k>>h&1?o[h]:(o[h]^S));
			if(is){lst=(j+1<<6)-__builtin_clzll(is);break;}
		}
		cout<<(lst=lst==-1?0:p[lst])<<'\n';
	}
	return 0;
}
```

最大点只有 350ms。
