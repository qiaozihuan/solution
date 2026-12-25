# Solution

神秘构造题。

首先考虑将问题转化，我们只需要求 $(\deg_1,\deg_2,\cdots,\deg_n)$ 的字典序最大值，其中满足：

1. $\deg_i \ge 1$；
2. $\sum_{i=1}^n \deg_i = 2n-2$；
3. $\bigoplus_{i=1}^n \deg_i = 0$。

这样确定了每个节点儿子的个数，每个节点贪心选编号最小且还有接口的节点当做父亲即可。

显然有 $\deg_1 \ge \deg_2 \ge \cdots \ge \deg_n = 1$，因为他们的结构高度对称。

首先考虑计算 $\deg_1$ 的最大值。

考虑 $\bigoplus_{i=2}^n \deg_i = \deg_1$，那么只考虑 $\deg_i \ge 1$ 的限制，$\sum_{i=2}^n \deg_i$ 最小是多少？

容易发现，最优情况下是把 $\deg_1$ 进行**二进制拆分**，将 $\deg_{2,3,\cdots,n}$ 中前几个赋为二的幂次，后几个赋为 $1$ 即可，得到 $\sum_{i=1}^n \deg_i \ge 2 \deg_1 + n - 1 - \text{popcount}(\deg_1)$。

考察函数 $f(x) = x - \text{popcount}(x)$，则需要满足 $f(2\deg_1) \le n-1$。显然 $f(x)$ 是单调不降的（$f(x+1)-f(x)$ 是 $x$ 和 $1$ 相加在二进制位下的进位次数）因此可以二分找到最大的 $\deg_1$。

考虑在我们刚才找到的一组 $\deg$ 的基础上略加调整，使 $\sum_{i=1}^n \deg_i = 2n-2$。容易发现，我们可以选择将一个二的幂次变为 $1$，而将原值加在 $\deg_2$ 上，这样 $\sum_{i=1}^n \deg_i$ 会整体加 $1$。

重复此过程直到 $\sum_{i=1}^n \deg_i = 2n-2$ 就行了吗？

~~第一次提交的时候我猜测 $2^k-1$ 型无解，然后交了一发，发现只有 $50$ 分，还是最后一个 $\rm Subtask$~~

对于大多数情况确实如此，因为这的确是 $\deg_2$ 能取到的最大值了，对 $\deg_3$、$\deg_4$ 都是如此（这里不是特别严谨，偏感性理解。$\deg_2$ 如果要大于这个值，会引起 $\sum \deg_i$ 的剧烈增加。）

打表发现，当 $n=2^k-1$ 时，最后得到了 $(2^{k-1}-1,2^{k-1}-1,1,1,\cdots,1)$，求和得到 $\sum \deg = 2^{k}-5$。（通过上面对 $\deg_1$ 的分析发现，如果调整到最后无法达到 $2n-2$ 的目标，必须有 $\text{popcount}(n+1)=1$，这和我们打表的结果不谋而合！）

手动模拟一下，发现你可以调整为 $(2^{k-1}-1,2^{k-1}-2,2,2,1,1,\cdots,1)$，这肯定是最优的……（但是对 $n=3$ 不成立，它无解！）

复杂度：$O(T \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MOD=998244353;
int T,n;
int f(int a) {return a*2-__builtin_popcountll(a);}
int bfind(int n) {
	int ans=-1,l=1,r=2000000000;
	while(l<=r) {
		int mid=l+r>>1;
		if(f(mid)<=n-1) ans=mid,l=mid+1;
		else r=mid-1;
	}
	return ans;
}
int sum(int l,int r) {
	int v1=(r-l+1),v2=l+r;
	if(v1%2==0) v1/=2;
	else v2/=2;
	v1%=MOD,v2%=MOD;
	return v1*v2%MOD;	
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n;
		if(((n+1)&(-n-1))==n+1)	{
			if(n==3||n==1) {cout<<-1<<'\n';continue ;}
			int ans=sum(2,(n+1)/2)+2*sum((n+1)/2+1,n-2)+3*(n-1)+4*n;
			cout<<(ans%MOD)<<'\n';
			continue ;
		}
		int deg1=bfind(n);
		vector<int> pos,ans;
		int rst=(n+n-2)-(2*deg1+n-1-__builtin_popcount(deg1));
		roff(i,30,0) if(deg1&(1ll<<i)) pos.push_back(i);
		int ad=0;
		ffor(i,0,rst) ad+=(1ll<<pos[i]);
		ans.push_back(ad);
		ffor(i,rst+1,pos.size()-1) ans.push_back(1<<pos[i]);
		int res=0,tot=1,psl=1;
		res=sum(2,deg1+1),tot+=deg1;
		for(auto id:ans) ++psl,res=(res+psl*sum(tot+1,tot+id-1))%MOD,tot+=id-1;
		cout<<res<<'\n';
	}
	return 0;
}
```
