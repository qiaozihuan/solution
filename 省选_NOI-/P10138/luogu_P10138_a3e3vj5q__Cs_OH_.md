## 无关内容
模拟赛场切蓝题还是很荣幸的。

## 题意
Farmer John 面试了 $N$（$2\le N\le 10^9$）头奶牛来担任该职位。他为候选牛分配一个 $1$ 到 $C$（$1\le C\le 10^4$）范围内的整数「牲任力」分数 $c_i$。

他记得 $Q$
（$1\le Q\le \min(N-1,100)$）对数字 $(a_i,h_i)$，其中奶牛 $h_i$ 是**第一头**比奶牛 $1$ 到 $a_i$ 拥有**严格**更高牲任力分数的奶牛（所以 $1\le a_i<h_i\le N$）。

求有多少个牲任力分数序列与此信息一致。答案对 $10^9+7$ 取模。

## 解析
观察到 $Q$ 很小， $C$ 也不大。

模拟赛画图模拟了一下，发现一个结论：如果两个数对 $(a_1,h_1)$ 和 $(a_2,h_2)$ 中 $h_1\neq h_2$，则集合 $(a_1,h_1)$ 和集合 $(a_2,h_2)$ 交集为空。
::::info[证明]
若交集非空，不妨设 $a_1\le a_2$。

设下标 $1$ 到 $a_1$ 的 $c$ 的最大值为 $m_1$，下标 $1$ 到 $a_2$ 的 $c$ 的最大值为 $m_2$。

根据题意，对于满足 $a_1\lt x\lt h_1$ 的正整数 $x$ 有 $c_x\lt m_1 \lt a_{h_1}$，另一边同理。

若 $h_1\lt h_2$，由交集非空得 $a_2\lt h_1$，$m_2=m_1$，$a_{h_1}\gt m_2$，$h_2$ 违反 **第一个** 的约束。

若 $h_2\lt h_1$，也容易得到 $h_1$ 违反 **第一个** 的约束。
::::
于是读入完就把 $h$ 相同的只留 $a$ 最小的，然后按照 $a_i$ 排序（其实一样，区间不交）。

既然区间是不交的，那么每一个区间可以分开讨论。

设 $f_i$ 表示当前最大值是 $i$ 的方案数，$s_i$ 表示 $f_i$ 的前缀和，另一维滚动数组掉（难以表述）。

$(h_{i-1}+1,a_i]$ 这段没有限制，设 $a_i-h_{i-1}=k$，有：

> $f_j=s_{j-1}\times (j^k-j^{k-1})+f_j\times j^k$

$(a_i+1,h_i]$ 这段 $f_j$ 有限制 $j$，设 $h_i-a_{i}=k_1$，有：
> $f_j=f_j\times j^{k_1}$

每次更新完之后重新计算前缀和。

最后剩下一个 $h_i$，有 $f_j=s_{j-1}$。

最后记得像第一步一样更新最后一个 $h$ 到 $N$ 的这些。

复杂度至此是 $O(QC\log N)$（快速幂）。

发现每次快速幂的幂次数量一样，有个小优化就是利用幂次也可以通过乘法得到，写个像线性筛一样的东西，这样复杂度就是 $O(\frac{QC \log N}{\ln C})$，会快一些。

代码（带神奇优化）：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pii pair<ll,ll>
ll n,c,q,inf=1e18,mod=1e9+7,len,ans,v,cd;
pii p[205],seg[205];
ll s[10005],f[10005];
ll qp[10005],pm[10005],vv;
bool vis[10005];
ll qpow(ll x,ll y)
{
	ll res=1;
	while(y)
	{
		if(y&1) res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
bool cmp(pii x,pii y)
{
	if(x.second<y.second) return true;
	if(x.second>y.second) return false;
	return x.first<y.first;
}
void ola(ll x,ll y)
{
	qp[1]=1,vv=0;
	memset(vis,false,sizeof(vis));
	for(ll i=2;i<=x;i++)
	{
		if(!vis[i]) pm[vv++]=i,qp[i]=qpow(i,y);
		for(int j=0;j<vv&&i*pm[j]<=x;j++)
		{
			vis[i*pm[j]]=true;
			qp[i*pm[j]]=qp[i]*qp[pm[j]]%mod;
			if(i%pm[j]==0) break;
		}
	}
}
int main()
{
	scanf("%lld%lld%lld",&n,&q,&c);
	for(int i=1;i<=q;i++) scanf("%lld%lld",&p[i].first,&p[i].second);
	sort(p+1,p+q+1,cmp);
	for(int i=1;i<=q;i++)
		if(p[i].second>p[i-1].second) seg[++v]=p[i];
	f[1]=1;
	for(int i=1;i<=c;i++) s[i]=(s[i-1]+f[i])%mod;
	for(int i=1;i<=v;i++)
	{
		cd=seg[i].first-seg[i-1].second;
		ola(c,cd);
		for(int j=1;j<=c;j++) f[j]=(s[j-1]*(qp[j]-qp[j-1]+mod)%mod+f[j]*qp[j]%mod)%mod;
		cd=seg[i].second-seg[i].first-1;
		ola(c,cd);
		for(int j=1;j<=c;j++) f[j]=f[j]*qp[j]%mod;
		for(int j=1;j<=c;j++) s[j]=(s[j-1]+f[j])%mod;
		for(int j=1;j<=c;j++) f[j]=s[j-1];
		for(int j=1;j<=c;j++) s[j]=(s[j-1]+f[j])%mod;
	}
	for(int i=1;i<=c;i++) s[i]=(s[i-1]+f[i])%mod;
	cd=n-seg[v].second;
	for(int j=1;j<=c;j++) f[j]=(s[j-1]*(qpow(j,cd)-qpow(j-1,cd)+mod)%mod+f[j]*qpow(j,cd)%mod)%mod;
	for(int i=1;i<=c;i++) ans=(ans+f[i])%mod;
	printf("%lld\n",ans);
	return 0;
}
```
