先看一道类似的题目。

#### P3773 [CTSC2017] 吉夫特

[题目链接](https://www.luogu.com.cn/problem/P3773)。

题意：输入一个长度为  $n$  的数列  $a_1, a_2, \cdots , a_n$  问有多少个长度大于等于  $2$  的不上升的子序列满足：

 $$\prod _{i=2}^{k} \binom{a_{b_{i-1}}}{a_{b_i}} \bmod 2 = \binom{a_{b_1}}{a_{b_2}} \times \binom{a_{b_2}}{a_{b_3}} \times \cdots \binom{a_{b_{k-1}}}{a_{b_k}} \bmod 2 > 0$$ 

输出这个个数对  $1000000007$  取模的结果。

感觉有点唐的题目。

$\bmod 2=0$ 也就是说每一个都是 $1$。

对 $C^a_b$ 进行拆解，Lucas 定理，所以等价于 $C^{a/2}_{b/2}C^{a\bmod 2}_{b\bmod 2}\bmod 2=1$。

显然的是，只有在 $C^{1}_{0}$ 的时候才不等于 $1$，观察到，不断 Lucas 定理，是一个不断取二进制位的过程，所以对于所有二进制位都没有 $a_i=1,b_i=0$，则说明，不存在 $a_i=1$ 而 $b_i=0$，所以 $a$ 中为 $1$ 的位，$b$ 也是 $1$，则换句话说，$b$ 是 $a$ 的超集，总结一下，如果想满足题目的条件，必须满足子序列的每一个数都是上一个数的子集，然后这道题目就完成了。

### P8688 [蓝桥杯 2019 省 A] 组合数问题

[题目链接](https://www.luogu.com.cn/problem/P8688)。

感觉是上一个题目的加强版。

同样进行 Lucas 定理，但这一次是 $k$ 进制数，合格的点对 $(a,b)$ 就是 $k$ 进制后的存在一位有 $a_i< b_i$。

正难则反，则不合格的点对并且 $a<b$ 有对于每一位都有 $a_i\ge b_i$。

这个可以数位 DP，设 $f_{i,0/1,0/1}$ 表示处理到了 $k$ 进制的第 $i$ 位并且当前填的 $a$ 是否抵达 $n$ 的上限，填的 $b$ 是否抵达 $m$ 的上限。

感觉下面的转移就是板子。。。

因为是数位 DP，所以应当是从高位向低位做的，因为高位一旦确定大小关系，那么低位就一定也会取得大小关系，所以是无后效性的，但是低位确是具备后效性的。

然后 $f_{i,1,1}$ 就是全部贴着 $n,m$ 取，只有一种答案。

$f_{i,1,0}$ 就是说 $n$ 仍然是，但是 $b$ 可以取得更小了，有两种情况，一种是从这个位刚开始变小，所以有 $0\dots b_i-1$ 这 $b_i$ 种可能，然而这个是要小于等于 $a_i$ 的，所以应当是 $0\dots \min(a_i,b_i-1)$ 这 $\min(a_i+1,b_i)$ 种可能，另一种情况是从之前就已经变小了，即从 $f_{i+1,1,0}$ 转移，则能取 $0\dots a_i$ 的 $a_i+1$ 种可能，于是 $f_{i,1,0}=f_{i+1,1,1}\times\min(a_i+1,b_i)+f_{i+1,1,0}\times (a_i+1)$。

对于 $f_{i,0,1}$ 感觉同理，先想对于从这一位开始小于 $n$，那么有 $a_i-1$ 种可能，但是又要大于 $b_i$ 于是就有 $a_i-b_i$ 种可能，另一种情况是 $f_{i,0,1}$ 转移来，所以有 $k-b_i$ 种可能，所以最后的转移式就是 $f_{i,0,1}=f_{i+1,1,1}\times (a_i-b_i)+f_{i+1,0,1}\times(k-b_i)$。

对于最后一个 $f_{0,0}$ 的转移有些复杂，有四种情况。

这里定义一个运算 $S(n,m)$ 位第一个数的取值范围为 $[0,n)$，第二个数是 $[0,m)$，然后对于点对 $(i,j)$ 有 $i\le j$ 的点对数有哪些。

这个 $S(n,m)$ 的计算可以分类讨论，对于 $i\ge m$ 的部分，有 $(n-m)$ 个，然后其每个 $i$ 个贡献是 $m$，所以总贡献是 $(n-m)m$，对于 $i<m$ 的部分来说，其贡献是 $i$，所以总贡献是 $\frac{(\min(n,m)+1)(\min(n,m))}{2}$，然后就做完了。

从 $f_{i+1,0,0}$ 转移来，也就是说 $a_i$ 和 $b_i$ 都有 $k$ 种可能，所以每种方案的贡献就是 $S(k,k)$，答案贡献就是 $S(k,k)\times f_{i+1,0,0}$。

从 $f_{i+1,0,1}$ 转移来，然后其每种方案贡献是 $S(k,b_i)$，答案贡献是 $f_{i+1,0,1}\times S(k,b_i)$。

从 $f_{i+1,1,0}$ 转移来，贡献是 $S(a_i,k)$，答案贡献是 $f_{i+1,1,0}\times S(a_i,k)$。

从 $f_{i+1,1,1}$ 转移来，$a_i$ 的上限是 $a_i-1$，$b_i$ 的上限是 $b_i-1$，答案贡献是 $f_{i+1,1,1}\times S(a_i,b_i)$。

综上所述 $f_{i,0,0}=S(k,k)\times f_{i+1,0,0}+f_{i+1,0,1}\times S(k,b_i)+f_{i+1,1,0}\times S(a_i,k)+f_{i+1,1,1}\times S(a_i,b_i)$。

然后就打就行了吧。

```
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
int T,k;
int a[65],b[65];
long long f[65][2][2];
long long suan(long long n,long long m){
	if(n>=m){
        n%=mod,m%=mod;
        return ((m*(m+1)/2)%mod+((n-m+mod)%mod)*m%mod)%mod;
    }else{
        n%=mod;
        return (n*(n+1)/2%mod);
    }
}
inline void solve(){
	memset(f,0,sizeof(f));
	long long n,m;
	cin>>n>>m;
	m=min(m,n);
	long long ln=n,lm=m;
	for(int i=0;i<64;i++){
		a[i]=(int)(ln%k);
		b[i]=(int)(lm%k);
		ln/=k,lm/=k;
	}
	f[64][1][1]=1;
	for(int i=63;i>=0;i--){
		f[i][1][1]=(a[i]>=b[i])?f[i+1][1][1]:0;
		f[i][1][0]=(f[i+1][1][1]*min(a[i]+1,b[i])%mod+f[i+1][1][0]*(a[i]+1)%mod)%mod;
		f[i][0][1]=(f[i+1][1][1]*max(a[i]-b[i],0)%mod+f[i+1][0][1]*(k-b[i])%mod)%mod;
		f[i][0][0]=(f[i+1][1][1]*suan(a[i],b[i])%mod+f[i+1][1][0]*suan(a[i],k)%mod+f[i+1][0][1]*suan(k,b[i])%mod+f[i+1][0][0]*suan(k,k)%mod)%mod;
	}
	cout<<((long long)(suan(n+1,m+1)-f[0][1][1]-f[0][1][0]-f[0][0][1]-f[0][0][0])%mod+mod)%mod<<'\n';
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>T>>k;
	while(T--)solve();
	return 0;
}
/*
2333333333 
2333333333

*/
```
