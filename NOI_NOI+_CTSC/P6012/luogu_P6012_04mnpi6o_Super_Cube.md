# Solution

考虑 dp，设 $dp_{i,j}$ 表示前 $i$ 个数中选 $j$ 个数的分数和。

第 $i$ 个元素是可选可不选两种，对应 $dp_{i-1,j}$ 和 $a_i\cdot dp_{i-1,j-1}$，加和即可。最后的答案对应 $dp_{n,k}$。

其实是一个很典也很板的 0/1 背包。

时间复杂度 $O(nk)$，很明显不能通过。

考虑生成函数，设 $F_i(x)=\displaystyle\sum_{j=0}^{i}dp_{i,j}\cdot x^j$。

根据前面的 dp 转移式，可以得到：$F_i(x)=F_{i-1}(x)+a_i\cdot x\cdot F_{i-1}(x)$。

所以 $F_n(x)=\displaystyle\prod_{i=1}^{n}(1+a_i\cdot x)$，最后的答案对应 $[x^k]F_n(x)$。

问题来了：怎么算这 $n$ 个多项式相乘的结果？

直接暴力多项式乘起来大概算了一下复杂度是 $O(n^2\log n)$，这远远不如之前。

~~难道说这道题就要开摆了吗？~~

这里就有一个很典的 trick 了：分治。

具体来说，对于 $l\sim r$ 这一段所有多项式的乘法，先算 $l\sim mid$，再算 $mid+1 \sim r$，最后把两边结果合并。

感觉没什么用？来分析下，设时间复杂度函数为 $T(n)$，根据上面这个 trick 可以得到 $T(n)=2T(\frac{n}{2})+O(n\log n)$，所以 $T(n)=O(n\log^2 n)$。

嗯，很好，现在的复杂度就可以接受了。

当然这道题还有个令人头疼的地方：模数不是 $998244353$。这意味着你不能使用普通的 NTT 去做，而 FFT 会炸精度。明显是出题人故意恶心你。

那该怎么办呢？~~建议左转至 [P4245 【模板】任意模数多项式乘法](/prob1em/P4245) 进行学习。~~

我用的是拆位 FFT，是不加任何优化的 4 次 DFT 与 3 次 IDFT 版本。跑下来一点不卡常，每个点稳定在 1.38s 左右。

# Code

```cpp
#define _USE_MATH_DEFINES
#include<bits/stdc++.h>
const int mod=1e9+7;
inline void FFT(std::vector<std::complex<long double> >&a,int tp){
	static int rev[262144];
	static int n;n=a.size()-1;
	for(int i=0;i<n;++i)
		rev[i]=(rev[i>>1]>>1)|(i&1?n>>1:0);
	for(int i=0;i<n;++i)
		if(i<rev[i])std::swap(a[i],a[rev[i]]);
	for(int i=1;i<n;i<<=1){
		std::complex<long double>wn(cosl(M_PI/i),tp*sinl(M_PI/i));
		for(int j=0;j<n;j+=i<<1){
			std::complex<long double>w(1,0),x,y;
			for(int k=0;k<i;++k,w*=wn)
				x=a[j+k],y=w*a[j+i+k],
				a[j+k]=x+y,a[j+i+k]=x-y;
		}
	}
	if(tp==-1)
		for(int i=0;i<n;++i)
			a[i]/=n;
}
inline std::vector<int>polymul(std::vector<int>a,std::vector<int>b){
	static int n,m,lim;
	n=a.size()-1;m=b.size()-1;
	lim=1<<std::__lg(n+m)+1;
	std::vector<std::complex<long double> >a1(lim+1),a2(lim+1),b1(lim+1),b2(lim+1);
	for(int i=0;i<=n;++i)
		a1[i]=a[i]>>15,a2[i]=a[i]&32767;
	for(int i=0;i<=m;++i)
		b1[i]=b[i]>>15,b2[i]=b[i]&32767;
	FFT(a1,1);FFT(a2,1);FFT(b1,1);FFT(b2,1);
	std::vector<std::complex<long double> >ac(lim+1),adbc(lim+1),bd(lim+1);
	for(int i=0;i<=lim;++i)
		ac[i]=a1[i]*b1[i],adbc[i]=a1[i]*b2[i]+a2[i]*b1[i],bd[i]=a2[i]*b2[i];
	FFT(ac,-1);FFT(adbc,-1);FFT(bd,-1);
	std::vector<int>ans(n+m+1);
	for(int i=0;i<=n+m;++i)
		ans[i]=(((long long)(ac[i].real()+0.5)%mod<<30)+((long long)(adbc[i].real()+0.5)<<15)+(long long)(bd[i].real()+0.5))%mod;
	return ans;
}
int a[120005];
std::vector<int>cdq(int l,int r){
	if(l==r)return std::vector<int>{1,a[l]};
	return polymul(cdq(l,l+r>>1),cdq((l+r>>1)+1,r));
}
int n,m;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i)
		scanf("%d",&a[i]);
	printf("%d",cdq(1,n)[m]);
	return 0;
}
```
