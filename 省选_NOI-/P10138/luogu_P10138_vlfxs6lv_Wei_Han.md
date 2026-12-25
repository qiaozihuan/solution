我是蠢货。

简单观察一下性质，我们假设有 $a_i < a_j < h_i < h_j$，也就是两个区间是有交的，那么 $h_i$ 应为 $[1,a_i]$ 之后的第一个最大值，且 $h_i$ 也应比 $(a_i,h_i)$ 中的所有数大，那么进而可以发现 $h_i$ 一定是 $[1,a_j]$ 后第一个比它大的数，而 $h_j$ 无论填什么都无法合法，完全覆盖的情况是同理的。所以当任意两个区间有交时，答案为 $0$，然后简单讨论一下重合情况就好了，左端点重合一样无解，右端点重合显然 $a_i$ 更小的要求更严格，所以我们可以将所有区间排序后去重，问题转化为一堆无交集区间怎么做。

这样就简单很多了，由于 $n \leq 10^9$，我们逐个区间来看：

![](https://cdn.luogu.com.cn/upload/image_hosting/o4mctec6.png)

设 $f_{i,j}$ 表示到第 $i$ 个区间，$h_i$ 为 $j$ 的方案数，如图，我们令 $(h_{i-1},a_i]$ 的区间长为 $l_1$，$[a_i,h_i)$ 的长度为 $l_2$。

考虑枚举 $k$ 表示 $(h_{i-1},a_i]$ 中的最大值，那么向 $(h_{i-1},h_i)$ 中填数的方案数为 $k^{l_1+l_2} - (k-1)^{l_1}k^{l_2}$，减一个数是减去了 $(h_{i-1},a_i]$ 没有取 $k$ 的方案，然后拿之前的方案数加起来就好了，注意再讨论一下 $i-1$ 时就取到了 $k$ 的方案，也就是有转移：

$$f_{i,j} = \sum \limits_{k=1}^{j-1} f_{i-1,k}k^{l_1+l_2}+k^{l_2}(k^{l_1}-(k-1)^{l_1})\sum \limits_{p=1}^{k-1} f_{i-1,p}$$

最后的一个 $\sum$ 显然可以前缀和优化掉，此时复杂度 $O(qc^2\log n)$，然后发现每一轮枚举计算的 $k$ 其实是重复的，可以再一遍前缀和优化，或者将转移该写为：

$$f_{i,j} = f_{i,j-1}+f_{i-1,k}k^{l_1+l_2}+k^{l_2}(k^{l_1}-(k-1)^{l_1})\sum \limits_{p=1}^{k-1} f_{i-1,p}$$

这里 $k=j-1$，这样就可以 $O(1)$ 转移了，注意对于最后一个位置，$(h_{m},n]$ 之前的数是可以随便取的，统计答案时算上就好了，复杂度 $O(qc\log n)$。

```cpp
const ll N=1e6+5,M=2e4+5,mod=1e9+7;
ll n,q,C,cnt,f[105][M],pre[105][M];
struct Q{ll a,h;}a[105],b[105];
inline ll qpow(ll a,ll b){return !b?1ll:qpow(a*a%mod,b>>1)*((b&1)?a:1ll)%mod;}
signed main(){
	read(n),read(q),read(C);fo(1,i,q) read(a[i].a),read(a[i].h);
	sort(a+1,a+1+q,[&](Q a,Q b){return a.h==b.h?a.a<b.a:a.h<b.h;});
	fo(1,i,q) fo(1,j,q) if(a[i].a<a[j].h&&a[i].a>=a[j].a&&a[i].h!=a[j].h) return wr(111),0;
	fo(1,i,q) if(a[i].h==a[i-1].h) continue;else b[++cnt]=a[i];q=cnt;fo(1,i,cnt) a[i]=b[i];
	fo(0,j,C) f[0][1]=1;fo(1,j,C) pre[0][j]=1;
	fo(1,i,q){
		fo(1,j,C)
		{
			ll k=j-1;if(k==0) continue;
			ll num=pre[i-1][k-1];
			ll len1=a[i].a-a[i-1].h,len2=a[i].h-a[i].a-1;
			num=num*qpow(k,len2)%mod*((qpow(k,len1)-qpow(k-1,len1)+mod)%mod)%mod;
			num=(num+f[i-1][k]*qpow(k,len1+len2)%mod)%mod;
			f[i][j]=(f[i][j-1]+num)%mod;
		}
		fo(1,j,C) pre[i][j]=(pre[i][j-1]+f[i][j])%mod;
	}
	ll sum=0;fo(1,j,C) sum=(sum+f[q][j]*qpow(C,n-a[q].h)%mod)%mod;wr(sum),pr;
	return 0;
}
``````
