**本篇题解为非正解，不满足《[洛谷模板题题解规范](https://help.luogu.com.cn/rules/academic/solution-standard-for-patterning)》，请读者自行决定是否查看本篇题解。**

大家好，我非常喜欢暴力，于是我用分段打表过了这题。

首先很明显有 $O(n)$ 做法（线性筛）。

这种做法过不去，考虑优化。

可以发现数据范围只有 $10^{10}$，并且是输入一个数输出一个数的题目，可以想到分段打表。

如果不了解分段打表的可以看[这篇文章](https://www.luogu.com.cn/article/as222wb6)。简单来说，就是如果可以 $O(1)$ 或 $O(\log n)$ 之类的低复杂度求单点答案，然后又要求一个数据范围 $10^9\sim10^{11}$ 左右的前缀和，那么就可以每 $10^7\sim10^8$ 分一块，打一个每段前缀和的表，查询的时候先看在哪个块，加上这个块前面的答案，剩下的暴力处理即可。

但是这题显然不能低复杂度求单点答案。最快的求单点答案也就 $O(n^\frac{1}{4})$（Pollard-Rho）。考虑能否在低复杂度下求区间答案。如果能够在 $O(L \log L)$ 或者其他比较低的时间复杂度求出一个区间的答案（$L$ 是区间长度），那么这题不就做完了。

诶，还真有这样的做法，而且是个黄题（[P1835 素数密度](https://www.luogu.com.cn/problem/P1835)）。意思就是，我们先求出 $2\sim \sqrt{n}$ 的质数，然后用这些质数去筛区间内的数，这样时间复杂度是 $O((L+\sqrt n) \log \log n)$ 的（使用埃氏筛）。于是先分段打表，然后块内用这种方法暴力即可。

但是还有个问题，通过线性筛的方式分段打表，空间就爆炸了。别急，我们还用上面提到的求区间答案的做法来打表不就行了，空间就不会炸了。块长取 $2.5\times10^6$ 最好，这样打出来的表不会超代码长度限制，而且散块暴力也能在时限内跑完。打表程序可能要跑一个小时。

于是我们就用蓝题的思维和黄题的算法切了一道黑。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
bool isp[100005];
ll f[2500005],d[2500005];
const ll N=1e5,M=2.5e6,mod=1e9+7;
void init(){
	memset(isp,1,sizeof isp);
	isp[1]=0;
	for(ll i=2;i<=N;i++){
		if(isp[i])for(ll j=2*i;j<=N;j+=i)isp[j]=0;
	}
}
ll sf(ll l){
	for(ll i=1;i<=M;i++)d[i]=i+l,f[i]=1;
	for(ll i=2;i<=N;i++){
		if(isp[i]){
			for(ll j=i-l%i;j<=M;j+=i){
				ll c=1;
				while(d[j]%i==0)d[j]/=i,c*=i;
				c%=mod;
				f[j]=f[j]*c%mod*(c-1)%mod;
			}
		}
	}
	for(ll i=1;i<=M;i++)if(d[i]>1)d[i]%=mod,f[i]=f[i]*d[i]%mod*(d[i]-1)%mod;
	ll ans=0;
	for(ll i=1;i<=M;i++)ans+=f[i];
	return ans;
}
ll tab[5005]={/*【数据删除】*/};
int main(){
    ll n;
    cin>>n;
    ll st=(n/2500000)*2500000;
    init();
    sf(st);
    ll ans=tab[n/2500000];
    for(int i=1;i<=n%2500000;i++)ans+=f[i];
    cout<<ans%mod;
}
```

[通过记录](https://www.luogu.com.cn/record/257496597)。

~~注意到已经有一篇分段打表过模板题的[题解](https://www.luogu.com.cn/article/gkcjx36t)过审了。~~
