偶然看到蔚蓝的题，发现里面还有道莫队，这不得来写个题解。

## 思路
$$
\begin{aligned}
  &\sum_{i=l}^r \sum_{j=l}^r \gcd(a_i,a_j) \\
  =& \sum_{i=l}^r \sum_{d \mid a_i,\, d \mid a_j} \varphi(d) \\
  =& \sum_{d=1}^{V} \varphi(d) \left( \sum_{i=l}^r [d \mid a_i] \right)^2
\end{aligned}
$$
所以我们可以预处理出 $\varphi(d)$。

考虑莫队，对于一个数 $k$，其出现次数为 $c_k$，贡献为 $\varphi(k) \cdot c_k^2$。每向莫队中加入一个数 $x$ 时，它只会影响其所有因数。对于每一个因数 $d$，$c_d$ 增加 $1$，故原式增加 $\varphi(d) \cdot (2 c_d+1)$。\
那么我们可以预处理出 $1 \sim V$ 每一个数的因数，在修改时枚举因数即可。

接下来是时间复杂度为 $O(n \sqrt n \ln V)$ 的证明。
:::info[证明]
对于 $1 \le x \le V$，单次操作耗时 $O(\sigma_0(x))$，$\sigma_0(x)$ 为 $x$ 的正因数数量，即 $\sigma_0(x) =  \sum_{d \mid x} 1$。\
因此，有：
$$
\sum_{x=1}^{V} \sigma_0(x) 
= \sum_{x=1}^{V} \sum_{d \mid x} 1 
= \sum_{d=1}^{V} \sum_{\substack{x=1 \\ d \mid x}}^{V} 1 
= \sum_{d=1}^{V} \left\lfloor \frac{V}{d} \right\rfloor
$$
狄利克雷证明：
$$
\sum_{d=1}^{V} \left\lfloor \frac{V}{d} \right\rfloor 
= V \ln V + (2\gamma - 1)V + O(\sqrt V)
$$
因此，单个 $x$ 的平均因数个数为：
$$
\frac{1}{V}\sum_{x=1}^{V} \sigma_0(x) 
= \frac{1}{V} \sum_{d=1}^{V} \left\lfloor \frac{V}{d} \right\rfloor 
= \ln V + 2\gamma - 1 + O(V^{-1/2})
$$
其中 $\gamma \approx 0.57721$，故 $2\gamma - 1 \approx 0.1544$，常数项可忽略。\
所以，单次操作的复杂度为 $O(\ln V)$。\
所以总时间复杂度为 $O(n \sqrt n \ln V)$。
:::
:::success[代码]{open}
```cpp
#include<bits/stdc++.h>
#define int long long
#define min(a,b) (a>b?b:a)
#define max(a,b) (a>b?a:b)
using namespace std;
const int N=1e5;
struct node{
	int l,r,id;
}w[N+5];
int n,m,a[N+5],t,q,d[N+5],p[N+5],mu[N+5],tot,cnt[N+5],ans[N+5],f[N+5],sum;
vector<int> s[N+5];
inline bool cmp(node x,node y){
	return (x.l/t!=y.l/t?x.l<y.l:x.r<y.r);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	//预处理φ
	mu[1]=1;
	for(int i=2;i<=N;i++){
		if(!d[i]) d[i]=p[++tot]=i,mu[i]=-1;
		for(int j=1;j<=tot&&p[j]<=d[i]&&p[j]*i<=N;j++) 
			d[p[j]*i]=p[j],mu[p[j]*i]=-mu[i]*!!(i%p[j]);
	}
	for(int i=1;i<=N;i++)  
		for(int j=i;j<=N;j+=i) 
			f[j]+=mu[j/i]*i,s[j].push_back(i);//f为φ,s存所有因数
	//输入 
	cin >> n >> q;
	t=sqrt(n);
	for(int i=1;i<=n;i++) cin >> a[i];
	for(int i=1;i<=q;i++) cin >> w[i].l >> w[i].r,w[i].id=i;
	//莫队 
	sort(w+1,w+q+1,cmp);
	for(int j=w[1].l;j<=w[1].r;j++)
		for(int k=0;k<s[a[j]].size();k++)//枚举因数 
			cnt[s[a[j]][k]]++,sum+=(cnt[s[a[j]][k]]*2-1)*f[s[a[j]][k]];//右端点右移
	ans[w[1].id]=sum;
	for(int i=2;i<=q;i++){
		for(int j=w[i-1].r+1;j<=w[i].r;j++)
			for(int k=0;k<s[a[j]].size();k++)
				sum+=(cnt[s[a[j]][k]]*2+1)*f[s[a[j]][k]],cnt[s[a[j]][k]]++;//右端点右移
		for(int j=w[i].l;j<w[i-1].l;j++)
			for(int k=0;k<s[a[j]].size();k++)
				sum+=(cnt[s[a[j]][k]]*2+1)*f[s[a[j]][k]],cnt[s[a[j]][k]]++;//左端点右移
		for(int j=w[i].r+1;j<=w[i-1].r;j++)
			for(int k=0;k<s[a[j]].size();k++)
				cnt[s[a[j]][k]]--,sum-=(cnt[s[a[j]][k]]*2+1)*f[s[a[j]][k]];//右端点左移
		for(int j=w[i-1].l;j<w[i].l;j++)
			for(int k=0;k<s[a[j]].size();k++)
				cnt[s[a[j]][k]]--,sum-=(cnt[s[a[j]][k]]*2+1)*f[s[a[j]][k]];//左端点左移
		ans[w[i].id]=sum;
	}
	//输出 
	for(int i=1;i<=q;i++) cout << ans[i] << '\n';
	return 0;
}
```

:::
