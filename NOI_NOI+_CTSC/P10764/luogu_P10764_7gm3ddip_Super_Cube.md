# Solution

由于积水总量为 $\sum H-h_i$，可以将其拆为 $\sum H-\sum h_i$。而 $\sum h_i=2^{n-1}\sum a_i+b_i$，因为把每个位置单独拿出来进行计算，其它位置的情况是任意的，而该位置只有 $a_i$ 与 $b_i$ 两种可能。现在问题主要聚焦在如何求得 $\sum H$。

尝试枚举 $h$，计算每个位置上有多少种方案下 $H\ge h$，加在一起就是答案。

从左往右找到第一个 $a_i\ge h$ 且 $b_i\ge h$ 的位置记为 $l$，从右往左找到第一个 $a_i\ge h$ 且 $b_i\ge h$ 的位置记为 $r$。

如果 $l$ 与 $r$ 存在说明 $l\sim r$ 这一段中的每个位置都能因 $l$ 与 $r$ 产生出 $h$ 的积水，且这时所有位置都可以任意选高度，即 $l\sim r$ 中会产生 $(r-l+1)2^n$ 的贡献。对 $a_i\ge h$ 或 $b_i\ge h$ 做前缀和的结果记为 $c$。那么位于 $[1,l)$ 中的位置，前面有 $c_i$ 个位置有可能和 $l$ 进行匹配后使得 $i$ 能达到 $h$ 的积水，而剩下的 $n-c_i$ 个位置则可以任意填，当然还要减去 $c_i$ 个数里全部都没有选不小于 $h$ 的那一种不合法情况，所以方案为 $(2^{c_i}-1)2^{n-c_i}$。$(r,n]$ 的情况同理，这里就不再详细讲了，为了节省下后缀和数组，就利用刚刚的 $c$ 表示出方案的话即为 $(2^{c_n-c_{i-1}}-1)2^{n-c_n+c_{i-1}}$。

大问题是不存在有位置 $a_i\ge h$ 且 $b_i\ge h$。现在对于每一个位置 $i$，要在前后各挑一个位置出来形成“屏障”使得 $i$ 能够达到 $h$ 的积水。和前面的分析类似，会在前面有 $2^{c_{i-1}}-1$ 种情况，后面有 $2^{c_n-c_i}-1$ 种情况，而剩下的 $n-c_n$ 个位置是可以任意填的，所以位置 $i$ 的总方案为 $(2^{c_{i-1}}-1)(2^{c_n-c_i}-1)2^{n-c_n}$，不过当 $i$ 本身有 $a_i\ge h$ 或 $b_i\ge h$ 时，会多出来 $2^{n-1}$ 种方案，因为它可以选定自己，而剩下的任意。

看完上面这些，你大概可以打出下面这份代码。

```cpp
#include<bits/stdc++.h>
const int mod=1e9+7;
int base[500005];
int c[500005];
int a[500005],b[500005];
int n,m,ans;
int main(){
//	freopen("wall.in","r",stdin);
//	freopen("wall.out","w",stdout);
	scanf("%d",&n);
	base[0]=1;
	for(int i=1;i<=n;++i)
		if((base[i]=base[i-1]<<1)>=mod)base[i]-=mod;
	for(int i=1;i<=n;++i)
		scanf("%d",&a[i]),ans=(ans-1ll*base[n-1]*a[i])%mod;
	for(int i=1;i<=n;++i)
		scanf("%d",&b[i]),ans=(ans-1ll*base[n-1]*b[i])%mod;
	for(int j=1,l,r,res;;++j){
		r=0;l=n+1;
		for(int i=1;i<=n;++i)
			if(a[i]>=j&&b[i]>=j)l=i,i=n;
		for(int i=n;i;--i)
			if(a[i]>=j&&b[i]>=j)r=i,i=1;
		for(int i=1;i<=n;++i)
			c[i]=c[i-1]+(a[i]>=j||b[i]>=j);
		if(!c[n])break;
		res=0;
		if(l<=r){
			res=(res+base[n]*(r-l+1ll))%mod;
			for(int i=1;i<l;++i)
				res=(res+(base[c[i]]-1ll)*base[n-c[i]])%mod;
			for(int i=n;i>r;--i)
				res=(res+(base[c[n]-c[i-1]]-1ll)*base[n-(c[n]-c[i-1])])%mod;
		}else{
			for(int i=1;i<=n;++i)
				res=(res+(base[c[i-1]]-1ll)*(base[c[n]-c[i]]-1)%mod*base[n-c[n]]+(c[i]==c[i-1]?0:base[n-1]))%mod;
		}
		ans=(ans+res)%mod;
	}
	if(ans<0)ans+=mod;
	printf("%d",ans);
	return 0;
}
```

时间复杂度：$O(Vn)$，可获得 48pts。

尝试优化。直接枚举值域感觉很亏啊，注意到一些连续的 $h$ 能够对最终答案带来的影响不变，这启示着我们对 $a_i$ 与 $b_i$ 一起进行离散化。设离散化后 $a_i$ 与 $b_i$ 的值域在 $[1,m]$ 中，枚举 $h\in[0,m)$，$l$ 改为从左往右第一个 $a_i>h$ 且 $b_i>h$ 的位置，$r$ 改为从右往左第一个 $a_i>h$ 且 $b_i>h$ 的位置，$c$ 改为对 $a_i>h$ 或 $b_i>h$ 做前缀和的结果，其余地方不变。最后在 $h$ 上计算出的结果实际对应映射前 $h$ 所代表的值到映射前 $h+1$ 所代表的值这一左闭右开的区间中的每一个值。

看完上面那段话，你大概能写出下面这份带有离散化优化后的代码。

```cpp
#include<bits/stdc++.h>
const int mod=1e9+7;
int base[500005];
int c[500005];
int a[500005],b[500005];
int lsh[1000005];
int n,m,ans;
int main(){
//	freopen("wall.in","r",stdin);
//	freopen("wall.out","w",stdout);
	scanf("%d",&n);
	base[0]=1;
	for(int i=1;i<=n;++i)
		if((base[i]=base[i-1]<<1)>=mod)base[i]-=mod;
	for(int i=1;i<=n;++i)
		scanf("%d",&a[i]),ans=(ans-1ll*base[n-1]*a[i])%mod,lsh[i]=a[i];
	for(int i=1;i<=n;++i)
		scanf("%d",&b[i]),ans=(ans-1ll*base[n-1]*b[i])%mod,lsh[i+n]=b[i];
	std::stable_sort(lsh+1,lsh+(n<<1|1));
	m=std::unique(lsh+1,lsh+(n<<1|1))-lsh-1;
	for(int i=1;i<=n;++i)
		a[i]=std::lower_bound(lsh+1,lsh+m+1,a[i])-lsh,b[i]=std::lower_bound(lsh+1,lsh+m+1,b[i])-lsh;
	for(int j=0,l,r,res;j<m;++j){
		r=0;l=n+1;
		for(int i=1;i<=n;++i)
			if(a[i]>j&&b[i]>j)l=i,i=n;
		for(int i=n;i;--i)
			if(a[i]>j&&b[i]>j)r=i,i=1;
		for(int i=1;i<=n;++i)
			c[i]=c[i-1]+(a[i]>j||b[i]>j);
		res=0;
		if(l<=r){
			res=(res+base[n]*(r-l+1ll))%mod;
			for(int i=1;i<l;++i)
				res=(res+(base[c[i]]-1ll)*base[n-c[i]])%mod;
			for(int i=n;i>r;--i)
				res=(res+(base[c[n]-c[i-1]]-1ll)*base[n-(c[n]-c[i-1])])%mod;
		}else{
			for(int i=1;i<=n;++i)
				res=(res+(base[c[i-1]]-1ll)*(base[c[n]-c[i]]-1)%mod*base[n-c[n]]+(c[i]==c[i-1]?0:base[n-1]))%mod;
		}
		ans=(ans+1ll*(lsh[j+1]-lsh[j])*res)%mod;
	}
	if(ans<0)ans+=mod;
	printf("%d",ans);
	return 0;
}
```

时间复杂度：$O(n^2)$，可获得 70pts。

外层枚举 $h$ 实在优化不动了，发现内层还有极大的优化空间。看数据范围应该想让里边得到单次不超过 $O(\log n)$ 的复杂度，联想到用线段树维护 $c$。$l,r$ 指针可以做到均摊 $O(n)$ 的扫描，不展开讨论。把 $i$ 挂在 $\max(a_i,b_i)$，当枚举到 $h=\max(a_i,b_i)$ 时要将 $i$ 单点修改成 $0$。把每种情况的贡献拆开，看怎样好维护。

1. $(2^{c_i}-1)2^{n-c_i}$。

等于 $2^n-2^{n-c_i}$，去掉定值，只需要维护 $2^{-c_i}$。

2. $(2^{c_n-c_{i-1}}-1)2^{n-c_n+c_{i-1}}$。

等于 $2^n-2^{n-c_n+c_{i-1}}$，去掉定值，只需要维护 $2^{c_{i-1}}$。

3. 当 $c_i=c_{i-1}$ 时，$(2^{c_{i-1}}-1)(2^{c_n-c_i}-1)2^{n-c_n}$。

等于 $2^{n-c_n}(2^{c_n}-2^{c_i}-2^{c_n-c_i}+1)$，去掉定值，只需要维护 $2^{c_i}$ 与 $2^{-c_i}$。

4. 当 $c_i\ne c_{i-1}$ 时，$(2^{c_{i-1}}-1)(2^{c_n-c_i}-1)2^{n-c_n}+2^{n-1}$。

等于 $2^{n-1}+2^{n-c_n}(2^{c_n-1}-2^{c_i-1}-2^{c_n-c_i}+1)$，去掉定值，只需要维护 $2^{c_i-1}$ 与 $2^{-c_i}$。

噫，好，做完啦。

由于最终代码又丑又长就不放在这里恶心各位了。
