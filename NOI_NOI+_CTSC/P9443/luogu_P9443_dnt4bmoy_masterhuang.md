推销[博客](https://www.cnblogs.com/HaHeHyt/p/17773631.html)！第 $15$ 篇。

下文计算复杂度时设 $k,m$ 同阶。

枚举每种样式选了多少个，设当前考虑的情况为样式 $1\sim m$ 分别选了 $c_{1,2,\cdots, m}$ 个，考虑此时猜中的概率。

先计算选出这种情况的方案数。为 $s=\prod\limits_{i=1}^m \dbinom{a_i}{c_i}$。

考虑**根据桌面上牌**表示的信息情况总数。

前 $k$ 张有 $(k-1)!$ 种排列方式，枚举倒置的牌，计算得：

$(k-1)!\times \sum\limits_{i=1}^ms\times \dfrac{\dbinom{a_i}{c_i-1}}{\dbinom{a_i}{c_i}}=(k-1)!\times \sum\limits_{i=1}^ms\times \dfrac{c_i}{a_i-c_i+1}$。

于是猜中的概率为 $(k-1)!\times \sum\limits_{i=1}^m\dfrac{c_i}{a_i-c_i+1}$，然后要与 $1$ 取 $\min$，直接 $O(m^2)$ 计算即可。

考虑这种情况出现的概率，发现是 $\dfrac{s}{\binom{n}{k}}$，用你喜欢的写法 $O(m^2)$ 算即可。

---

枚举**合法的** $c_{1,2,\cdots, m}$ 的情况直接 **dfs** 做即可，情况数上界为选若干非负整数和为 $k$ 的方案数。即 $\dbinom{k+m-1}{k}$。

当 $k,m$ 同阶时，情况数 $\dbinom{k+m-1}{k}\le \dbinom{2m}{m}$。

总复杂度就是 $O\left(m^2\dbinom{2m}{m}\right)$，随便过。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LD long double
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=15;
int k,m,a[N],b[N];LL n;LD ans=1;
inline void calc()
{
	LD s=0;
	for(int i=1;i<=m;i++) s+=(LD)b[i]/(a[i]-b[i]+1);
	for(int i=1;i<k;i++) s*=i;
	if(s>=1) return;s=1-s;
	for(int i=1,K=0;i<=m;i++)
		for(int j=0;j<b[i];j++,K++) s*=(LD)(a[i]-j)/(b[i]-j)*(k-K)/(n-K);ans-=s;
}
void dfs(int v,int x)
{
	if(v==m+1){if(!x) calc();return;}
	for(int i=0;i<=min(a[v],x);i++) b[v]=i,dfs(v+1,x-i);
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>k>>m;
	for(int i=1;i<=m;i++) cin>>a[i],n+=a[i];
	dfs(1,k);printf("%.12Lf",ans);
	return 0;
}
```
