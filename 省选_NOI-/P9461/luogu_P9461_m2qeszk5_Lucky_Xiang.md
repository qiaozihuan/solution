# 题目

[P9461](https://www.luogu.com.cn/problem/P9461)

# 思路

假设原序列 $a=[5,3,4,2,3]$，则 $b=[1,2,3,4,5,1,2,3,1,2,3,4,1,2,1,2,3]$。如果要计算最小众数为 $3$ 时的贡献，就子区间一定要以 $3$ 开头，否则一定会出现更小众数。假如以最左边的 $3$ 开头，则可以在以下红色、蓝色和绿色的位置结尾：

$$\color{grey}b=[1,2,\color{red}{3,4,5}\color{grey},1,2,\color{blue}3,\color{grey}1,2,\color{lime}3,4\color{grey},1,2,1,2,\color{orange}3\color{grey}]$$

而在序列中第二个 $3$ 开头也可以在蓝色和绿色的位置结尾，因此蓝色位置要算两遍，同理绿色位置要算三遍，橙色位置只能算一遍。整理 $a$ 序列中各个位置的计算次数得：

$$w=[1,2,3,0,1]$$

因此，最小众数为 $3$ 的子区间共有 $\sum_{i=1}^{n}w_i(a_i-3+1)$ 个，总贡献为 $\sum_{i=1}^{n}3w_i(a_i-3+1)$。

形式化的，最小众数为 $k$ 的总区间数为 $\sum_{i=1}^{n}w_i(a_i-k+1)$，总贡献为 $\sum_{i=1}^{n}kw_i(a_i-k+1)$。

这时如果想求最小众数为 $2$ 的贡献，序列 $w$ 要发生以下变化：

$$w=[1,2,3,\color{red}4,5\color{black}]$$

可以发现红色部分同时加了 $4$，因此可以通过维护 $\sum_{i=1}^{n}w_i$ 和 $\sum_{i=1}^{n}w_ia_i$，从而计算新的贡献（计算顺序为从大数到小数）。

值得注意的是，$1$ 的贡献应该单独计算，因为它不满足必须由 $1$ 开始。它的贡献值为总区间数减去其他数的区间数。

# 代码

代码中 `S` 表示 $\sum_{i=1}^{n}w_ia_i$，`ccnt` 表示 $\sum_{i=1}^{n}w_i$，`cnt` 表示总区间数。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int mn=1000010;
const int mod=998244353;
int n;
int x[mn];
vector<int>P[mn];
LL sum[mn],cnt,ccnt;
LL res;
int mx;
int p[mn];
int gf(int x)
{
	if(x==p[x])return x;
	return p[x]=gf(p[x]);
}
LL w[mn];
bool b[mn];
LL S;
void unlock(int k)
{
	b[k]=1;
	if(b[k-1])p[gf(k-1)]=gf(k);
	if(b[k+1])p[gf(k)]=gf(k+1);
	w[gf(k)]+=w[k-1]+1; //一段中只有最右边的 w 会对后续更新产生影响
	S+=(w[k-1]+1)*(sum[gf(k)]-sum[k-1])%mod;
	S%=mod;
	ccnt+=(w[k-1]+1)*(gf(k)-(k-1))%mod;
	ccnt%=mod;
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&x[i]);
		sum[i]=sum[i-1]+x[i]; sum[i]%=mod;
		P[x[i]].push_back(i);
		mx=max(mx,x[i]);
		p[i]=i;
	}
	for(int i=mx;i>=2;i--) //计算 i 的贡献
	{
		for(int k:P[i])unlock(k); //更新 w
		res+=(S-ccnt*(i-1)%mod)*i%mod;
		cnt+=S-ccnt*(i-1)%mod;
		res%=mod; cnt%=mod;
	}
	//计算 1 的贡献
	cnt=sum[n]*(sum[n]+1)/2-cnt; cnt%=mod;
	res+=cnt;
	res=(res%mod+mod)%mod;
	printf("%lld\n",res);
	return 0;
}
```
