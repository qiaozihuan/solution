## 一.题目大意

[原题链接](https://www.luogu.com.cn/problem/P4072)

给出一个长为 $n$ 的序列 $A$，你需要把这个序列分成 $m$ 段，使得子段和的方差 $S^2$ 最小。输出 $S^2\times m^2$ 的值。

## 二.思路详解

依旧推式子。设第 $i$ 段的子段和为 $c_i$，看看乘完 $m^2$ 之后方差会变成什么样子。这部分和其他题解差不多。

$$
\begin{align*}

S^2&=\frac{1}{m}\sum_{i=1}^{m}(c_i-\overline{c})^2\\

&=\frac{1}{m}\sum_{i=1}^{m}(c_i-\frac{1}{m}\sum_{j=1}^m c_j)^2\\

\end{align*}
$$

以下用 $A$ 来代表 $\sum_{i=1}^m c_i$。

$$
\begin{align*}

S^2&=\frac{1}{m}\sum_{i=1}^{m}(c_i-\frac{A}{m})^2\\

&=\frac{1}{m}\sum_{i=1}^{m}(c_i^2+\frac{A^2}{m^2}-\frac{2Ac_i}{m})\\

&=\frac{1}{m}\sum_{i=1}^{m}c_i^2+\frac{1}{m}\sum_{i=1}^{m}\frac{A^2}{m^2}-\frac{1}{m}\sum_{i=1}^{m}\frac{2Ac_i}{m}\\

&=\frac{1}{m}\sum_{i=1}^{m}c_i^2+\frac{A^2}{m^2}-\frac{2A^2}{m^2}\\

&=\frac{1}{m}\sum_{i=1}^{m}c_i^2-\frac{A^2}{m^2}

\end{align*}
$$

以下用 $B$ 来代表 $\sum_{i=1}^m c_i^2$。所以：

$$
S^2=\frac{B}{m}-\frac{A^2}{m^2}.
$$

那么乘上 $m^2$，

$$
m^2S^2=mB-A^2.
$$

其中，$A^2$ 和 $m$ 的值是个定值。所以想要让 $S^2$ 最小，只需要让 $B$ 最小即可。

于是问题转化为，给出一个长为 $n$ 的序列 $A$，你需要把这个序列分成 $m$ 段，使得子段和的平方和最小。

思考观察，如果没有分成 $m$ 段的限制，一定是把每个数单独分成一段最小。如果少分一段呢？它会把某两个相邻的数拼成一段。当段数比较多的时候，拼成的数会比较小，所以对答案的影响比较小。当段数比较少时，拼成的数会比较大，对答案的影响会增加。所以我们先大致认为 $f(m)=\min\{\sum_{i=1}^m c_i^2\}$ 关于 $m$ 是**下凸**的，即差分单调递增。实际做题时，思考到这一步也就差不多了，无需严谨证明。因为你只需写一个 $O(n^3)$ 的暴力打表检验凸性即可。

反正它就是凸了。下面是完全不严谨但又有点严谨的口胡证明。比较闲的读者可以自行理解。

:::info[证明]

设 $f(m)$ 为分成 $m$ 段时的最小的子段和的平方和。则若要证明它的凸性，只需证明 $f(m-1)-f(m)\ge f(m)-f(m+1)$。

设 $g(m)=f(m-1)-f(m)$。则我们需要证明 $g(m)\ge g(m+1)$。

首先，因为任何一个分成 $m$ 段的最优划分，一定可以由一个分成 $m-1$ 段的最优划分再切一刀得来。所以由 $g(m)$ 的定义可得，$g(m)$ 的实际意义为“在一个分成 $m-1$ 段的最优划分上再切一刀的最大收益”。

又因为随着段数增加，所有段的长度与和都不增，因此再切一刀能获得的最大收益单调不增。或者说，在 $m$ 段最优分割中，所有段的和的绝对值均不超过 $m−1$ 段最优分割中任意段的和的绝对值。所以有 $g(m)\ge g(m+1)$，凸性得证。

:::

然后进行下一步。观察到这是一个凸函数之后，就可以上一些特殊技巧了。比如我用的是 **wqs 二分**。具体方法是给每次转移增加一个惩罚 $-k$，再求出没有 $m$ 段的限制时的答案，并记录分成了几段，二分调整 $k$ 直至选出来的段数等于 $m$。

继续思考没了分成 $m$ 段的限制但是加上一个转移惩罚 $-k$ 后如何做。首先，我们能写出 DP 转移方程：

$$
dp_i=\min_{j=1}^{i-1}\{dp_j+(pre_i-pre_j)^2-k\}
$$

其中，$pre_i$ 表示 $\sum_{j=1}^{i}a_j$。

这是个很经典的斜率优化式子，不过我们这里不讲斜率优化~~因为我不会~~。事实上这不仅是斜率优化的经典式子，同时也是四边形不等式/决策单调性优化的经典式子。试着证明一下函数 $w(j,i)=(pre_i-pre_j)^2$ 满足四边形不等式：

$$
w(j,i)=(pre_i-pre_j)^2
$$

所以

$$
\begin{align*}

w(j,i+1)+w(j+1,i)&=(pre_{i+1}-pre_j)^2+(pre_i-pre_{j+1})^2\\

&=[(pre_i+a_{i+1})-pre_j]^2+[pre_i-(pre_j+a_{j+1})]^2\\

&=2(pre_i-pre_j)^2+2(a_{i+1}-a_{j+1})(pre_i-pre_j).

\end{align*}
$$

而

$$
\begin{align*}

w(j,i)+w(j+1,i+1)&=(pre_i-pre_j)^2+(pre_{i+1}-pre_{j+1})^2\\

&=(pre_i-pre_j)^2+[(pre_i+a_{i+1})-(pre_j+a_{j+1})]^2\\

&=2(pre_i-pre_j)^2+2(a_{i+1}-a_{j+1})(pre_i-pre_j)+(a_{i+1}-a_{j+1})^2.

\end{align*}
$$

又因为 $(a_{i+1}-a_{j+1})^2\ge 0$，所以 $w(j,i+1)+w(j+1,i)\le w(j,i)+w(j+1,i+1)$，满足四边形不等式（或者说 **Monge 性质**），即“包含优于交叉”。

于是就可以写在线决策单调性优化 DP 了。这里我用的是简化版 larcsh 算法。码量小常数小，时间复杂度 $O(n \log^2 n)$。

:::success[代码]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=3e4+10;
const ll inf=1e15+10;

ll n,m,ans;
ll a[N],pre[N];
ll dp[N],cnt[N],p[N];

inline ll w(ll l,ll r,ll k){
	
	return dp[l]+(pre[r]-pre[l])*(pre[r]-pre[l])-k;
}

inline void cmp(ll l,ll r,ll k){
	
	if(w(l,r,k)<dp[r]) dp[r]=w(l,r,k),p[r]=l,cnt[r]=cnt[l]+1;
	return;
}

inline void larsch(ll l,ll r,ll k){
	
	if(l+1==r) return;
	
	ll mid=(l+r)>>1;
	
	for(int i=p[l];i<=p[r];i++) cmp(i,mid,k);
	larsch(l,mid,k);
	
	for(int i=l+1;i<=mid;i++) cmp(i,r,k);
	larsch(mid,r,k);
	
	return;
}

inline pair<ll,ll> check(ll mid){
	
	for(int i=0;i<=n;i++) dp[i]=inf,cnt[i]=p[i]=0;
	
	dp[0]=0;
	cmp(0,1,mid);
	cmp(0,n,mid);
	cmp(1,n,mid);
	
	larsch(1,n,mid);
	
	return {dp[n],cnt[n]};
}

int main(){
	
	ios::sync_with_stdio(0),cin.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i],pre[i]=pre[i-1]+a[i];
	
	ll l=-inf,r=0,mid;
	while(l<=r){
		
		mid=(l+r)>>1;
		pair<ll,ll> qr=check(mid);
		
		if(qr.second<=m) l=mid+1,ans=qr.first+mid*m;
		else r=mid-1;
	}
	
	cout<<m*ans-pre[n]*pre[n]<<'\n';
	
	return 0;
}
```

:::
