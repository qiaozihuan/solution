现在的计算机非常快，所以我们可以在 $O(m\log m)$ 的时间复杂度下通过。

设 $g(d)$ 为 $\gcd$ 恰好等于 $d$ 的数组个数，则 $f(N,i)=\sum\limits_{d=1}^id^2g(d)$。

所有数都是 $d$ 的倍数的数组数为 $\lfloor\frac id\rfloor^N$，枚举 $\gcd$ 得 $\lfloor\frac id\rfloor^N=\sum\limits_{k=1}^{\lfloor i/d\rfloor} g(dk)$。

再由莫比乌斯反演得 $g(d)=\sum\limits_{k=1}^{\lfloor i/d\rfloor}\mu(k)\lfloor\frac{i}{dk}\rfloor^N$。

代入 $f(N,i)$ 并交换求和顺序，令 $t=dk$，则 $f(N,i)=\sum\limits_{t=1}^{i}\left\lfloor\frac{i}{t}\right\rfloor^N\times\sum\limits_{d|t}d^2\mu\left(\frac{t}{d}\right)$。

设 $h(t)=\sum\limits_{d|t}d^2\mu\left(\frac{t}{d}\right)$。

则 $f(N,i)=\sum\limits_{t=1}^{i}h(t)\lfloor\frac{i}{t}\rfloor^N$。

接下来我们计算 $h(t)$，$h(t)$ 是积性函数，对于质数 $p$ 有

- $h(p)=p^2\cdot\mu(1)+1^2\cdot\mu(p)=p^2-1$

- $h(p^k)=p^{2k}-p^{2(k-1)}$，且 $h(p^{k+1})=p^2h(p^k)$。

可以用线性筛 $O(m)$ 计算，同时，自然数 $N$ 次幂也可以线性算出。

由 $f(N,i)=\sum\limits_{t=1}^ih(t)\lfloor\frac it\rfloor^N$ 得，对于每个固定的 $t$，$h(t)$ 乘上 $\lfloor\frac it\rfloor^N$ 只依赖于 $i$ 所在的区间。

当 $i$ 满足 $tk\le i<t(k+1)$ 时，$\lfloor\frac it\rfloor=k$，贡献为 $h(t)k^N$。

因此，对于每个 $t$，枚举 $k$ 从 $1$ 到 $\lfloor\frac Mt\rfloor$，将值 $h(t)k^N$ 加到区间 $[tk,\min(t(k+1)-1,M)]$ 上。

这里采用差分计算，最后做前缀和得到 $f(N,i)$。

对着式子实现一下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

constexpr int mod=998244353,mod2=1000000007;

int n,m;
int h[20000001],pw[20000001],diff[20000002];
bitset<20000001> np;
vector<int> pr;

inline ll qpow(ll a,ll b){
	ll res=1;
	for (;b;a=a*a%mod,b>>=1) if(b&1) res=res*a%mod;
	return res;
}

void init(int n,int m){
	np[0]=np[1]=true;
	pw[1]=h[1]=1;
	for (int i=2;i<=n;i++){
		if (not np[i]){
			pr.push_back(i);
			pw[i]=qpow(i,m);
			h[i]=(ll(i)*i-1)%mod;
		}
		for (auto j:pr){
			int s=i*j;
			if (s>n) break;
			np[s]=true;
			pw[s]=ll(pw[i])*pw[j]%mod;
			if (i%j==0){
				h[s]=ll(h[i])*j%mod*j%mod;
				break;
			}else{
				h[s]=ll(h[i])*h[j]%mod;
			}
		}
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>m;
	init(m,n);
	for (int t=1;t<=m;t++){
		const ll ht=h[t];
		const int lim=m/t;
		for (int k=1,l=t;k<=lim;k++){
			const int r=min(l+t-1,m),val=ht*pw[k]%mod;
			diff[l]+=val;
			diff[l]-=(-(diff[l]>=mod))&mod;
			diff[r+1]-=val;
			diff[r+1]+=(-(diff[r+1]<0))&mod;
			l+=t;
		}
	}
	int cur=0;
	for (int i=1;i<=m;i++){
		cur+=diff[i];
		cur-=(-(cur>=mod))&mod;
		diff[i]=cur;
	}
	ll p=1,ans=0;
	for (int i=m;i>=1;i--){
		ans=(ans+diff[i]*p)%mod2;
		p=p*mod%mod2;
	}
	cout<<ans;
	return 0;
}
```

不出所料，这份代码超时了，不过在本地只跑了 4s 多一点，还是有希望通过的，我们来卡常。

首先注意到差分数组中的每一个元素最多只会被加 $\log$ 次，所以中间计算时**完全不需要取模**，最后统计前缀和时取模即可。

但这还不足以通过，我们发现计算时每次把差分数组的 $r+1$ 项减掉一个数后，在下一次循环中又马上加上了另一个数，我们把相邻两次循环合并后，每次循环就相当于给 $l$ 位置加上 $k^N-(k-1)^N$，把自然数幂的数组差分后每次循环里就只需要加一次了，这足以让我们通过。

代码（不同之处）：

```cpp
	for (int i=m;i>=1;i--) pw[i]-=pw[i-1];
	for (int t=1;t<=m;t++){
		const ull ht=h[t];
		for (int k=1,l=t;l<=m;k++,l+=t){
			diff[l]+=ht*pw[k];
		}
	}
	for (int i=1;i<=m;i++) diff[i]=(diff[i-1]+diff[i]%mod+mod)%mod;
```

但是我们仍然不满意，通过只是因为良心出题人开了二倍时限而已，我们能否进一步优化，用 2s 甚至更少的时间通过呢？

我们发现，现在的代码中又一个非常明显的缺陷，就是我们需要反复遍历一个 150 多 MB 的数组 $2\times10^7$ 遍，越到后面 cache miss 的次数越多，为了加快运行速度，我们要尽可能利用缓存。

一种经典的做法是分块计算，每 $B$ 个数一起放在计算，$B$ 的选取要使连续 $B$ 个数能被放入 L1 缓存中，我这里选择了 $2^{15}$。

我们先算出区间的左右端点，再从 $1$ 到 $B$ 枚举 $t$，考虑每个数的关系，注意除了原来的部分以外，还要加上 $pw$ 不变 $h$ 增加的部分（可以画一个简图方便理解）。

完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;

namespace{
constexpr int mod=998244353,mod2=1000000007,B=32768;

static int h[20000001],pw[20000001];
static ll diff[20000001];

inline ll qpow(ll a,ll b){
	ll res=1;
	for (;b;a=a*a%mod,b>>=1) if(b&1) res=res*a%mod;
	return res;
}

inline void init(int n,int m){
	bitset<20000001> np;
	vector<int> pr;
	np[0]=np[1]=true;
	pw[1]=h[1]=1;
	for (int i=2;i<=n;i++){
		if (not np[i]){
			pr.push_back(i);
			pw[i]=qpow(i,m);
			h[i]=(ull(i)*i-1)%mod;
		}
		for (auto j:pr){
			int s=i*j;
			if (s>n) break;
			np[s]=true;
			pw[s]=ull(pw[i])*pw[j]%mod;
			if (i%j==0){
				h[s]=ull(h[i])*j%mod*j%mod;
				break;
			}else{
				h[s]=ull(h[i])*h[j]%mod;
			}
		}
	}
}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	int n,m;
	cin>>n>>m;
	init(m,n);
	for (int i=m;i>=1;i--) pw[i]-=pw[i-1];
	for (int l=1,r;l<=m;l=r+1){
		r=min(l+B-1,m);
		for (int t=1;t<=B;t++){
			if (t*t>r) break;
			const ull ht=h[t],pwt=pw[t];
			int k=max(t,int(double(l-1)/t)+1);
			for (int j=k*t;j<=r;k++,j+=t) diff[j]+=ht*pw[k];
			k=max(t,int(double(l-1)/t)+1);
			k+=(k==t); // 注意不要算重
			for (int j=k*t;j<=r;k++,j+=t) diff[j]+=h[k]*pwt;
		}
	}
	for (int i=1;i<=m;i++) diff[i]=(diff[i-1]+diff[i]%mod+mod)%mod;
	ll p=1,ans=0;
	for (int i=m;i>=1;i--){
		ans=(ans+diff[i]*p)%mod2;
		p=p*mod%mod2;
	}
	cout<<ans;
	return 0;
}
```

我们发现这个优化非常有效，每个点用时均不超过 1s，还抢到了[最优解](https://www.luogu.com.cn/record/263633919)。
