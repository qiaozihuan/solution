无脑推式子题。

考虑如何计算 $[l,r]$ 构成的连通块对答案的贡献。把一个连通块的出现并被抽查的概率和其平均高度相乘，就得到了这个连通块对答案的贡献。

如果连通块为 $[1,r]$ 或者 $[l,n]$，这跟 $[l,r]$（$1<l\le r<n$）计算概率的方式就有一个本质的区别，就是前者不要求 $1$ 前面的阀门关闭或者 $n$ 后面的阀门关闭（本来就没有了），但后者要求 $l$ 前面的阀门和 $r$ 后面的阀门都得要关闭。

还有个很麻烦的问题，就是你要等概率地从连通块中选一个来抽查。也就是说设连通块个数为 $c$，每个连通块你都有 $\frac1c$ 的概率选中。这使得我们就算知道了 $[l,r]$ 这个区间的左端点 $l$ 和右端点 $r$，也需要知道连通块个数 $c$ 才能计算概率。

我们首先先算中间的区间 $[l,r]$（$1<l\le r<n$）对答案的贡献。

先不考虑等概率选连通块的问题，出现这个连通块就要求 $[l,r]$ 之间的阀门全部打开，$l$ 前面和 $r$ 后面的阀门全部关闭，就有 $r-l+2$ 个阀门的状态被确定了，所以出现概率为 $\frac1{2^{r-l+2}}$。

现在考虑出现 $[l,r]$ 连通块的前提下存在 $c$ 个连通块的概率。

我们知道连通块的个数其实是等于关掉的阀门的个数再加一的。现在已经有了 $2$ 个关掉的阀门。在剩下的 $(n-1)-(r-l+2)=n-(r-l+1)-2$ 未确定的阀门中选 $j$ 个打开的概率为 $\frac{C_{n-(r-l+1)-2}^j}{2^{n-(r-l+1)-2}}$，此时 $c=(j+2)+1=j+3$，连通块 $[l,r]$ 被抽查的概率为 $\frac1c=\frac1{j+3}$。

设 $s_i=\sum\limits_{j=1}^ia_j$，$[l,r]$ 的平均高度就可以表示为 $\frac{s_r-s_{l-1}}{r-l+1}$。

整理一下，把平均高度和出现并选中的概率乘起来，就得到对答案的贡献为 $\frac{s_r-s_{l-1}}{r-l+1}\times\frac{1}{2^{r-l+2}}\sum\limits_{j=0}^{n-(r-l+1)-2}\frac{C_{n-(r-l+1)-2}^j}{2^{n-(r-l+1)-2}}\times\frac{1}{j+3}=\frac{s_r-s_{l-1}}{r-l+1}\times\frac{1}{2^{n-1}}\sum\limits_{j=0}^{n-(r-l+1)-2}C_{n-(r-l+1)-2}^j\times\frac{1}{j+3}$。设 $f_i=\sum\limits_{j=0}^iC_i^j\times\frac1{j+3}$，贡献可简写为 $\frac{s_r-s_{l-1}}{r-l+1}\times\frac{1}{2^{n-1}}\times f_{n-(r-l+1)-2}$。

只要处理出 $f_i$（$0\le i\le n-3$），就可以枚举连通块长度 $len=r-l+1$ 得出长度为 $len$ 的中间的连通块对答案的贡献。至于 $\sum\limits_{1<l\le r<n,r-l+1=len}s_r-s_{l-1}$，拆成 $\sum\limits_{r=len+1}^{n-1}s_r-\sum\limits_{l=2}^{n-len}s_l$，再求一下 $s_i$ 的前缀和就可以了。

$[1,r]$（$r<n$）的连通块的贡献会好算很多，出现概率是 $\frac1{2^r}$，在出现这个连通块的情况下的被选中的概率为 $\sum\limits_{j=0}^{n-1-r}\frac{C_{n-1-r}^j}{2^{n-1-r}}\times\frac1{j+2}$，对答案的贡献为 $\frac{s_r}r\times\frac1{2^r}\sum\limits_{j=0}^{n-1-r}\frac{C_{n-1-r}^j}{2^{n-1-r}}\times\frac1{j+2}=\frac{s_r}r\times\frac1{2^{n-1}}\sum\limits_{j=0}^{n-1-r}C_{n-1-r}^j\times\frac1{j+2}$。记 $g_i=\sum\limits_{j=0}^iC_i^j\times\frac1{j+2}$，则对答案的贡献可以简记为 $\frac{s_r}r\times\frac1{2^{n-1}}\times g_{n-1-r}$，在处理出 $g_i$（$0\le i\le n-2$）后枚举一下 $r$ 就可以求出答案了。

$[l,n]$（$l>1$）的情况同理，对答案的贡献为 $\frac{s_n-s_{l-1}}{n-l+1}\times\frac1{2^{n-1}}\times g_{l-2}$，读者可自行推导。

$[1,n]$ 对答案的贡献为 $\frac1{2^{n-1}}\times\frac{s_n}n$。

至于 $f_i,g_i$ 怎么求。我不会裂项怎么办，观察一下式子，$f_i=\sum\limits_{j=0}^iC_i^j\times\frac1{j+3}=\sum\limits_{j=0}^i\frac{i!}{j!(i-j)!}\times\frac1{j+3}=i!\sum\limits_{j=0}^i\frac{1}{j!(j+3)}\times\frac1{(i-j)!}$。右边那个式子就是个加法卷积，`ntt` 求多项式 $\sum\limits_{i=0}^{n-3}\frac1{i!(i+3)}$ 和多项式 $\sum\limits_{i=0}^{n-3}\frac1{i!}$ 的卷积即可。最后卷积结果的第 $i$ 项乘上一个 $i!$ 就可以了。时间复杂度 $O(n\log n)$。 $g_i$ 同理。

最后我们观察到前面的贡献中都有 $\frac1{2^{n-1}}$ 这个东西，我们把这个放到最后一起乘是没有问题的。

code:
```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;
const int siz=(1<<21);
const int mod=998244353;
const int inv2=499122177;
const int inv3=332748118;
int n,a[siz+5];
int fac[siz+5],finv[siz+5],inv[siz+5];
il int add(int x,int y){
	return x+y>=mod?x+y-mod:x+y;
}
il int sub(int x,int y){
	return x-y<0?x-y+mod:x-y;
}
il int mul(int x,int y){
	return 1ll*x*y%mod;
}
il void init(){
	inv[1]=1;
	for(int i=2;i<siz;i++) inv[i]=mul(mod-mod/i,inv[mod%i]);
	fac[0]=finv[0]=1;
	for(int i=1;i<=siz;i++){
		fac[i]=mul(fac[i-1],i);
		finv[i]=mul(finv[i-1],inv[i]);
	}
} 
il int qpow(int x,int y=mod-2){
	int res=1;
	while(y){
		if(y&1) res=mul(res,x);
		y>>=1;x=mul(x,x);
	}
	return res;
}
int ninv,stp,now,tmp1,tmp2,rev[siz+5];
void ntt(int *f,int n,bool r){
	for(int i=0;i<n;i++){
		rev[i]=rev[i>>1]>>1;
		if(i&1) rev[i]|=(n>>1);
	}
	for(int i=0;i<n;i++)
		if(i<rev[i])
			swap(f[i],f[rev[i]]);
	for(int i=2;i<=n;i<<=1){
		stp=qpow(r?3:inv3,(mod-1)/i);
		for(int j=0;j<n;j+=i){
			now=1;
			for(int k=j;k<j+(i>>1);k++){
				tmp1=f[k],tmp2=mul(f[k+(i>>1)],now);
				f[k]=add(tmp1,tmp2);
				f[k+(i>>1)]=sub(tmp1,tmp2);
				now=mul(now,stp);
			}
		}
	}
	if(r==0){
		ninv=qpow(n);
		for(int i=0;i<n;i++)	
			f[i]=mul(f[i],ninv);
	}
}
int tmp;
int glim(int x){
	tmp=1;
	while(tmp<x) tmp<<=1;
	return tmp;
}
int F[siz+5],G[siz+5],s[siz+5],sum,ans;
#define mst(x) memset(x,0,sizeof x)
int mian(){
	init();
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		a[i]=add(a[i],a[i-1]);
	}
	for(int i=0;i<=n;i++) F[i]=mul(inv[i+3],finv[i]);
	for(int i=0;i<=n;i++) G[i]=finv[i];
	int lim=glim(n+n+1);
	ntt(F,lim,1);ntt(G,lim,1);
	for(int i=0;i<lim;i++) F[i]=mul(F[i],G[i]);
	ntt(F,lim,0);
	for(int i=0;i<=n;i++) F[i]=mul(F[i],fac[i]);
	for(int i=1;i<=n;i++) s[i]=add(s[i-1],a[i]);
	for(int i=1;i<=n-2;i++){
		sum=sub(s[n-1],s[i]);
		sum=sub(sum,s[n-1-i]);
		ans=add(ans,mul(mul(sum,inv[i]),F[n-i-2]));
	}
	mst(F);mst(G);
	for(int i=0;i<=n;i++) F[i]=mul(inv[i+2],finv[i]);
	for(int i=0;i<=n;i++) G[i]=finv[i];
	ntt(F,lim,1);ntt(G,lim,1);
	for(int i=0;i<lim;i++) F[i]=mul(F[i],G[i]);
	ntt(F,lim,0);
	for(int i=0;i<=n;i++) F[i]=mul(F[i],fac[i]); 
	for(int i=1;i<n;i++)
		ans=add(ans,mul(F[n-i-1],mul(a[i],inv[i])));
	for(int i=2;i<=n;i++)
		ans=add(ans,mul(F[i-2],mul(sub(a[n],a[i-1]),inv[n-i+1])));
	ans=add(ans,mul(a[n],inv[n]));
	printf("%d",mul(ans,qpow(inv2,n-1)));
	return 0;
}
```
