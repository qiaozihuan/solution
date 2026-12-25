思维题和 dp 的结合题。可惜场上连最基本的结论都没想到。

这题的部分分设的很强，很有启发性。

### $k\leq 2$

我们考虑这档部分分怎么做。首先对于一个点，我们可以算出它被哪些区间所包含。设这个点的位置为 $x$，稍微画图再结合乘法原理可知，它会被 $x\times (n-x+1)$ 个区间包含。

如何构造出一组最小的解？注意到这个贡献的两个项相加是一个定值，即 $n+1$，说明了这个贡献随 $x$ 增大先变大后变小，是一个反比函数。

设 $x$ 最后一个 $1$ 的位置为 $w$，那么我们按 $w$ 从大到小排序，然后分别从两端往中间放就好了。

然后我们发现一个惊人的性质：对于所有 $n$，$k=1$ 与 $k=2$ 的答案完全一样！这也为下一个部分有所启发。

### $n\in [29,10^6]$

继续考虑这个部分分怎么做。首先有一个性质是，假如两个点的 $w$ 相等，那么将他们的位置互换不会影响答案的大小。

猜一个结论：当 $k$ 比较大的时候，所有情况的答案都是最小值。

我们发现当 $n=29$ 时，分别会产生 $16$ 个 $w=1$，$8$ 个 $w=2$，$4$ 个 $w=3$，$2$ 个 $w=4$，$1$ 个 $w=5$，此时至少有 $16!\times 8!\times 4!\times 2!\times 1$ 个状态是相同的。简单算一下这个东西已经超过 $10^{18}$ 了。所以我们对于 $n\geq 29$ 的情况我们只需要处理最小值就好了，最小值考虑上面那种构造就可以了。

### $n\in [29,10^{18}]$

考虑到 $10^{18}$ 时，这个东西显然不能再让我们去一个一个填了，那么我们考虑能否用一种方式将他们整体计算贡献。

不难想到对于 $w$ 相同的，我们一起处理。这个时候遇到了第一个问题，如何快速计算 $[1,n]$ 内 $w$ 相等的值有多少个？

你发现这个东西本来就很像树状数组跳的操作。或者我们直接枚举一下：

```
1 2  3  4   5   6   7   8    9    10   11   12
1 10 11 100 101 110 111 1000 1001 1010 1011 1100
```

注意到一个性质：对于 $w=2$ 的，在 $x=2,6,10$ 时出现，对于 $w=3$ 的，在 $x=4,12$ 时出现，可以发现，对于一个 $w$ 起始的 $x$，就是 $2^{w-1}$，两个元素相隔的距离，恰为 $2^w$。这样就能 $O(1)$ 做了。

然后接下来还有一个难点：我们知道了这些元素有多少个，以及这些元素具体会被放到哪些地方（不难发现这些地方肯定是两个区间，一个在左边，一个在右边，当然这两个区间也可能相连）。那么我们如何快速计算一个区间对答案的贡献？考虑推式子。

首先，一个区间的贡献是 $w\sum_{i=l}^{r}i(n-i+1)$（区间每个元素所被包含的区间个数，乘上 $w$ 的总和）。

考虑把 $(n+1)$ 提出来，然后就会变成 $(n+1)(\sum_{i=l}^ri-\sum_{i=l}^ri^2)$。前后两个部分可以分别用数学方法 $O(1)$ 求出（具体地，前面求和公式，后面和的平方的那个公式）。

这样就可以做到 $O(\log n)$ 处理一个询问了。

### $n\in [1,28]$

那么现在唯一的问题就是 $28$ 以内如何做了。这个东西可以设一个 dp 式子简单求出。

首先这个东西可以转化为方案数 dp。

考虑这个东西可以无序取，但是无序的状态比较难设，对于这种算方案数的 dp，一种常用方法是钦定有序。我们直接钦定这个东西是有序的，必须以 $1$ 到 $n$ 的顺序取，然后最后对于 $w$ 相同的算个排列数是同理的。

设 $f_{i,p_1,p_2,p_3,p_4,p_5,st}$ 表示目前考虑了前 $i$ 个，$w=1,w=2,w=3,w=4,w=5$ 分别取了 $p_1,p_2,p_3,p_4,p_5$ 个，和为 $st$ 的方案数。简单算一下状态数大概在八亿左右。需要进一步优化。

发现 $p_1+p_2+p_3+p_4+p_5=i$。我们直接把第一维省掉，状态数四千万左右，可以朴素转移。

具体地，每一个元素可以让其对应的 $w$ 加 $1$，然后对 $st$ 算上它的贡献，考虑这个思路转移就可以了。

然后因为我们这里钦定有序了，所以最后对相同的元素还要乘排列数。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k,q;
const int mod=998244353;
int lowbit(int x){
	return log2(x&(-x))+1;
}
int qpow(int a,int p){
	int ans=1ll;
	while(p){
		if(p&1)ans=1ll*ans*a%mod;
		a=1ll*a*a%mod;
		p>>=1;
	}
	return ans;
}
namespace subtask1{
	int f[16][9][8][3][2][11005],cnt[6],now,inv[17];
	void solve(){
		inv[0]=1;
		for(int i=1;i<=16;i++)inv[i]=inv[i-1]*i;
		for(int i=1;i<=n;i++)cnt[lowbit(i)]++;
		f[0][0][0][0][0][0]=1;
		for(int p1=0;p1<=cnt[1];p1++)
			for(int p2=0;p2<=cnt[2];p2++)
				for(int p3=0;p3<=cnt[3];p3++)
					for(int p4=0;p4<=cnt[4];p4++)
						for(int p5=0;p5<=cnt[5];p5++)
							for(int st=0;st<=11000;st++){
								now=p1+p2+p3+p4+p5;
								if(!f[p1][p2][p3][p4][p5][st])continue;
								if(p1<cnt[1]&&st+1*(n-now)*(now+1)<=11000)
									(f[p1+1][p2][p3][p4][p5][st+1*(n-now)*(now+1)]+=f[p1][p2][p3][p4][p5][st])%=mod;
								if(p2<cnt[2]&&st+2*(n-now)*(now+1)<=11000)
									(f[p1][p2+1][p3][p4][p5][st+2*(n-now)*(now+1)]+=f[p1][p2][p3][p4][p5][st])%=mod;
								if(p3<cnt[3]&&st+3*(n-now)*(now+1)<=11000)
									(f[p1][p2][p3+1][p4][p5][st+3*(n-now)*(now+1)]+=f[p1][p2][p3][p4][p5][st])%=mod;
								if(p4<cnt[4]&&st+4*(n-now)*(now+1)<=11000)
									(f[p1][p2][p3][p4+1][p5][st+4*(n-now)*(now+1)]+=f[p1][p2][p3][p4][p5][st])%=mod;
								if(p5<cnt[5]&&st+5*(n-now)*(now+1)<=11000)
									(f[p1][p2][p3][p4][p5+1][st+5*(n-now)*(now+1)]+=f[p1][p2][p3][p4][p5][st])%=mod;
							}
		int res=0;
		for(int st=0;st<=11000;st++){
			res+=f[cnt[1]][cnt[2]][cnt[3]][cnt[4]][cnt[5]][st]*inv[cnt[1]]*inv[cnt[2]]*inv[cnt[3]]*inv[cnt[4]]*inv[cnt[5]];
			if(res>=k){printf("%lld\n",st);break;}
		}
		for(int p1=0;p1<=cnt[1];p1++)
			for(int p2=0;p2<=cnt[2];p2++)
				for(int p3=0;p3<=cnt[3];p3++)
					for(int p4=0;p4<=cnt[4];p4++)
						for(int p5=0;p5<=cnt[5];p5++)
							for(int st=0;st<=11000;st++)
								f[p1][p2][p3][p4][p5][st]=0;
		for(int i=1;i<=5;i++)cnt[i]=0;
	} 
}
namespace subtask2{
	int ans;
	int get(int l,int r){
		if(l>r)return 0;
		l%=mod,r%=mod;
		return 
		((((n+1)%mod*(l+r)%mod*(r-l+mod+1)%mod*qpow(2,mod-2)%mod)-
		(r*(r+1)%mod*(2*r+1)%mod*qpow(6,mod-2)%mod)+mod)%mod+
		(l*(l-1)%mod*(2*l-1+mod)%mod*qpow(6,mod-2)%mod))%mod;
	}
	void solve(){
		ans=0;
		int t=log2(n)+1;
		int ql=0,qr=n+1,lst=1;
		for(int i=t;i>=1;i--){
			int sum=n/(1ll<<i)+((n-((n/(1ll<<i))*(1ll<<i)))>=(1ll<<(i-1)));
			int nl=ql+((sum+lst)/2);
			int nr=qr-(sum-(sum+lst)/2);
			lst^=(sum&1);
			(ans+=i*((get(ql+1,nl)+get(nr,qr-1))%mod)%mod)%=mod;
			ql=nl,qr=nr;
		}
		printf("%lld\n",ans);
	}
}
signed main(){
	scanf("%lld",&q);
	while(q--){
		scanf("%lld%lld",&n,&k);
		if(n>28)subtask2::solve();
		else subtask1::solve();
	}
	return 0;
}
```
