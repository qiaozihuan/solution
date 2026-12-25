## 思路

神仙计数题。

首先易推得 $f(l,r)=\prod\limits_{i=l}^{r}\binom{\sum\limits_{j=i}^{r}a_j}{a_i}$。

注意到 $p$ 很小且是一个质数，所以考虑使用 Lucas 定理去求组合数。

而 Lucas 定理的本质其实是将组合数的上下两项再 $p$ 进制下的每一位的组合数乘起来。

发现组合数是一个 $\binom{n+m}{n}$ 的形式，有经典结论：$p$ 为质数时，$\binom{n+m}{n}\equiv0\pmod p$ 当且仅当 $n+m$ 在 $p$ 进制下产生了进位。

> 证明：根据 Lucas 定理，$\binom{n+m}{n}\equiv0\pmod p$ 时 $n+m$ 在 $p$ 进制表示下一定存在一位比 $n$ 对应的那一位小，而满足这个的条件就是 $n+m$ 在 $p$ 进制下产生了进位。

那么对于每个右端点 $r$，$f(l,r)$ 有值的 $l$ 一定是一个以 $r$ 为右端点的区间。

我们猜测这个区间一定不会太长，考虑鸽巢定理，每一位最多被加 $p-1$ 次，一共有 $\log_pV$（$V$ 是值域）位。除去 $a$ 中的零就最多扩展 $O(p\log_pV)$ 次。

扩展左端点时我们如果暴力计算组合数时间复杂度就是 $O(n\log_p^2V)$ 的，还是过不了。

考虑优化。我们发现由于没有进位，$\sum\limits_{j=i}^{r}a_j$ 这一项中所有位的更新次数是 $O(p\log_pV)$ 的。下面 $a_{i}$ 这一项可以变成 $\sum\limits_{j=i+1}^{r}a_j$，和上面那一项是同理的。每存在一位被更新就重新计算这一位对组合数的贡献。

最后的时间复杂度就是 $O(np\log_pV)$ 的，可以通过。

## 代码

实现的常数有点大，仅供参考。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5+5;
int n,mod,cnt,a[N];
inline int qpow(int x,int y)
{
	int res = 1;
	while(y)
	{
		if(y&1) res = res*x%mod;
		y>>=1;
		x = x*x%mod; 
	}
	return res;
}
vector<pair<int,int>> vec[N];
int va[65],vb[65],c[65][65],inv[65][65],res,now;
inline bool add(auto &a,auto &vec)
{
	for(auto _:vec)
	{
		int x = _.first,y = _.second;
		if((a[x]+y)>=mod) return 0;
		res = res*inv[va[x]][vb[x]]%mod;
		a[x]+=y;
		res = res*c[va[x]][vb[x]]%mod;
	}
	return 1;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>mod;
	int mx = 0;
	for(int i = 1;i<=n;i++)
	{
		long long x;
		cin>>x;
		if(x==0) a[cnt+1]++;//记得缩掉 0 
		else
		{
			cnt++;
			int tmp = 0;
			while(x)
			{
				tmp++;
				if(x%mod!=0) vec[cnt].push_back({tmp,x%mod});
				x/=mod;
			}
			mx = max(mx,tmp);
		}
	}
	c[0][0] = 1;
	for(int i = 1;i<=mod;i++)
	{
		c[i][0] = 1;
		for(int j = 1;j<=i;j++)
			c[i][j] = (c[i-1][j-1]+c[i-1][j])%mod;
	}
	for(int i = 0;i<=mod;i++)
		for(int j = 0;j<=i;j++)
			inv[i][j] = qpow(c[i][j],mod-2);
	long long ans = 0;
	for(int i = 1;i<=cnt;i++)
	{
		for(int j = 1;j<=mx;j++)
			va[j] = vb[j] = 0;
		res = now = 1;
		int mul = (a[i+1]+1);
		for(int j = i;j;j--)
		{
			bool fl = add(va,vec[j]);
			if(!fl) break;
			if(j<i) add(vb,vec[j+1]);
			now = now*res%mod;
			ans+=1ll*now*(a[j]+1)*mul;
		}
	}
	for(int i = 1;i<=cnt+1;i++)
		ans+=a[i]*(a[i]+1)/2;
	cout<<ans;
	return 0;
}
```
