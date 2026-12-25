# 题意
给定一个排列 $Y$，求有多少个排列 $X$ 在经过 $k$ 轮置换后可以变成 $Y$。

# 结论
一个大小为 $len$ 的置换环在经过 $k$ 轮置换后会分裂为 $\gcd(len,k)$ 个长度为 $\frac{len}{\gcd(len,k)}$ 的小环。

## 证明
感性理解下，置换环的大小实际就是最少跳多少步之后回到原点，那么设原位置为 $x$，每次跳 $k$ 轮跳了了 $p$ 次，那么有
$$
x + p \times k \equiv x \pmod{len} 
$$
$$
p \times k \equiv 0 \pmod{len} 
$$
既然要求最少，那么有 $p \times k = len$，那么 $p_{min} = \frac{len}{\gcd(len,k)}$，既然环长求出来了，总长也知道了，那么还的个数就是 $\gcd(len,k)$。
# 应用
有了这个结论，我们可以发现经过若干轮置换，环只可能分裂而不会合并，那么 $Y$ 中的置换环一定是 $X$ 中的环分裂出的，所以可以考虑用 $Y$ 中的环拼出 $X$，发现这种行为长得像完全背包（~~其实只是长得像，而且转移系数和状态有关，有个大佬告诉我背包是 OGF 而这题的集合划分是 EGF 把我骇死了~~）所以考虑 DP。

设 $f_{i,j}$ 表示用前 $j$ 个环长为 $i$ 的环，设 $cnt$ 表示合并成同一个置换环的环长为 $i$ 的小环的个数，那么省略第一维可以写出下面的方程：
$$
f_j =\sum f_{j-cnt} \times \binom{j}{cnt} \times (cnt-1)! \times i^{cnt-1}
$$
然后 $cnt$ 必须是合法的也就是说要满足 $cnt \mid k$ 且 $\gcd(i,\frac{k}{cnt}) = 1$，当然，$cnt < j$。

然后只枚举有效状态也就是说只枚举 $k$ 的约数就行再算上判断 $\gcd$ 的 $\log n$ 总时间复杂度

$$
\boxed{
O\!\left(
n\,\tau(k)+\tau(k)\sqrt{n}\,\log n+\sqrt{k}
\right)
}
$$

然后就完了。吗？

注意到这里不同的环并不是等价的所以是有标号的，所以会算重，改的话也很好改，我们钦定先选编号最小的环再把组合数改一下就行了，最后方程长这样：

$$
f_j =\sum f_{j-cnt} \times \binom{j-1}{cnt-1} \times (cnt-1)! \times i^{cnt-1}
$$

~~那个大佬后来又告诉我他们的 EGF 本质不一样，一个是无序集合的 EGF 而一个是有序序列的 EGF，我也听不懂。~~

然后就真的做完了。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define re ree()
#define LL long long
#define pii pair<long long,long long>
#define pll pair<long long,long long>
#define debug(x) cout<<'\n'<<#x<<':'<<x<<'\n';
using namespace std;
inline long long ree()																										{long long x=0,f=1;char c=0;while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c-'0');c=getchar();}return x*f;}
const long long maxn=2e6+7,V=1e9+7,B=450,inf=1e18+7,mod=998244353;
long long fac[maxn],inv[maxn],cnt[maxn],p[maxn],n,k,ans,vis[maxn],f[maxn],tot;
long long pp(long long a,long long b){
	if(!b){
		return 1;
	}
	long long tmp=pp(a,b>>1);
	if(b&1){
		return (((tmp*tmp)%mod)*a)%mod;
	}
	else{
		return (tmp*tmp)%mod;
	}
}
long long C(long long x,long long y){
	if(x<y){
		return 0;
	}
	else{
		return (((fac[x]*inv[y])%mod)*inv[x-y])%mod;
	}
}
vector<long long> d,vec;
void work(){
	n=re;
	k=re;
	ans=1;
	d.clear();
	for(int i=1;i<=n;i++){
		p[i]=re;
		vis[i]=0;
		cnt[i]=0;
	}
	for(int i=1;i*i<=k;i++){
		if(k%i==0){
			d.push_back(i);
			if(k/i!=i){
				d.push_back(k/i);
			}
		}
	}
	for(int i=1;i<=n;i++){
		if(vis[i]){
			continue;
		}
		long long tmp=0,now=i;
		while(1){
			now=p[now];
			tmp++;
			vis[now]=1;
			if(now==i){
				break;
			}
		}
		cnt[tmp]++;
	}
	for(long long lrn=1;lrn<=n;lrn++){
		if(cnt[lrn]==0){
			continue;
		}
		for(int i=1;i<=cnt[lrn];i++){
			f[i]=0;
		}
		f[0]=1;
		tot=0;
		vec.clear();
		for(auto i:d){
			if(__gcd(lrn,k/i)==1){
				vec.push_back(i);
			}
		}
		for(int i=1;i<=cnt[lrn];i++){
			for(auto j:vec){
				if(i<j){
					continue;
				}
				f[i]+=(((f[i-j]*fac[j-1])%mod)*((pp(lrn,j-1)*C(i-1,j-1))%mod))%mod;
				f[i]%=mod;
			}
		}
		ans*=f[cnt[lrn]];
		ans%=mod;
	}
	cout<<ans<<'\n';
	return ;
}
int main(){
	fac[0]=1;
	for(int i=1;i<=100000;i++){
		fac[i]=fac[i-1]*i;
		fac[i]%=mod;
	}
	inv[100000]=pp(fac[100000],mod-2);
	for(int i=99999;i>=0;i--){
		inv[i]=inv[i+1]*(i+1);
		inv[i]%=mod;
	}
	int T;
	T=re;
	while(T--){
		work();
	}
	return 0;
}
```

::::
