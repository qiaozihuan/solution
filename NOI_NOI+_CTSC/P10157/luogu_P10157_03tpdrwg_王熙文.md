被精神污染到了。

## 思路

一眼不可做，所以先打表看看。

打表可以发现，$1$ 的度数（记作 $m$）永远 $\ge \lfloor \dfrac{n}{2}\rfloor$（记作 $k$），而且不会超过 $k+\mathcal O(\log n)$。还可以发现，树的层数不超过 $3$。

考虑证明 $m \ge k$。可以通过构造 $m=k$ 的解来证明。如果 $n$ 是偶数或 $k$ 是偶数，在 $1$ 下面接 $k$ 个点，再在 $2$ 下面接 $k-1+(n \bmod 2)$ 个点；否则，在 $1$ 下面接 $k$ 个点，再在 $2$ 下面接 $k-2$ 个点，在 $3$ 和 $4$ 下面各接一个点。容易证明这是对的。

再证明树的层数不超过 $3$。考虑将一个层数大于等于 $3$ 的节点的儿子们都接到一个层数为 $2$ 的叶子的节点下，这样度数的集合不变，而且字典序会更小。接下来只需要证明一定存在一个层数为 $2$ 的叶子了。因为 $m \ge k$，所以层数大于等于 $3$ 的点 $\le k$，因此如果不是所有的点层数都是 $3$，则一定有一个层数为 $2$ 的点为叶子。

因为 $m$ 的范围很小（下面会证明），所以考虑枚举 $m$。考虑形式化问题。设层数为 $2$ 的 $m$ 个点的子树大小为 $a_1,a_2,\cdots,a_m$，那么要求一个字典序最大的 $a$ 使得 $\forall i,a_i \ge 1;\sum a = n-1;\oplus a = m \oplus ((n-m-1) \bmod2)$。第二个限制是因为每个 $a_i$ 也是 $i$ 这个点的度数，后面的 $n-m-1$ 是叶子节点的个数。记 $x=m \oplus ((n-m-1) \bmod2)$。

因为有 $a_i \ge 1$ 比较难受，所以考虑将 $a$ 的限制改为：$\sum a = n-m-1;\oplus (a+1)=x$。这时候可以发现，$n-m-1$ 与 $x$ 的值比较接近。可以发现，$a_i$ 有值的位置至少有 $need=2\lfloor \dfrac{x}{2}\rfloor-(n-m-1)$ 个。这是因为，对于 $x$ 的二进制上除了最后一位的 $1$，都至少需要总和来贡献。而总和不够，于是就需要异或中给的 $1$。需要多少 $1$ 就是多少有值的位置。然后，容易证明，当 $m \not=k$ 时，$need >0$。这样，我们可以先特判掉 $m= k$，以防一些细节，然后在 $need>0$ 的条件下做。

当选择 $need$ 个有值的位置时，它要求这些值加 $1$ 的二进制中的 $1$ 是 $x$ 的子集且互不相交，因为如果相交了异或值就会减少。这样 $need$ 满足要求的一个条件是 $need \le \text{popcount}(2\lfloor \dfrac{x}{2}\rfloor)$。根据这个条件，可以证明 $m$ 的范围。当 $m$ 大于 $k$ 太多（$\mathcal O(\log n)$），$need$ 一定大于 $\log n$ 就不满足这个条件了。还有一个比较显然的条件是 $need \le m$。最后一个条件是对于最低位，这么异或出来的值与 $x$ 的最低位相同。我们惊奇地发现，这个条件一定满足！这个条件等价于，度数的异或和是偶数。因为度数的总和为 $2(n-1)$，所以度数为奇数的个数为偶数，就一定满足了这个条件。根据这个条件，我们还可以发现，不可能有比 $need$ 大的有值的位置。因为 $need$ 越小越满足，而且根据下面的构造可知这种构造的字典序最大。另外，如果想要通过制造值加 $1$ 的二进制中的 $1$ 位置的重复使得字典序更大也不行，因为在这种构造下，每加两个有值的位置就会产生一个位置的重复，不优。

接下来考虑构造，对于这 $need$ 个有值的位置，显然要让第一个位置越大越好。那么如果 $x$ 除了最低位的 $1$ 有 $tot$ 位，则前 $tot-need+1$ 位都给第一位位置，剩下的位给剩下的位置。这样就构造好了。

下面捋一下思路。枚举 $m$，计算出 $need$，检查是否满足上述的两个条件。如果满足，则求出 $x$ 的所有位并按照上述方法构造。注意如果前面没求出答案，使用 $m=k$ 的构造。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int n;
inline int get_sum(int l,int r)
{
	return (l+r)*(r-l+1)/2%mod;
}
int tot,a[35];
signed main()
{
	ios::sync_with_stdio(false),cin.tie(0);
	int t; cin>>t; while(t--)
	{
		cin>>n;
		if(n==3) { cout<<-1<<'\n'; continue; }
		int ans=-1;
		for(int m=min(n-1,n/2+15); m>=n/2+1; --m)
		{
			int x=m^((n-m-1)%2),xx=2*(x/2),ppct=__builtin_popcount(xx);
			int need=xx-(n-1-m);
			if(need<=m && need<=ppct)
			{
				tot=0;
				for(int i=30; i>=1; --i)
				{
					if(xx>>i&1) a[++tot]=(1<<i);
				}
				ans=get_sum(2,m+1)%mod;
				int sum=0;
				for(int i=1; i<=tot-need+1; ++i) sum+=a[i];
				int lst=m+1;
				for(int i=1; i<=need; ++i)
				{
					int cnt=(i==1?sum:a[tot-need+i])-1;
					ans=(ans+get_sum(lst+1,lst+cnt)*(i+1))%mod;
					lst+=cnt;
				}
				break;
			}
		}
		if(ans==-1)
		{
			if(n%2==0 || n/2%2==0) ans=(get_sum(2,n/2+1)+get_sum(n/2+2,n)*2)%mod;
			else ans=(get_sum(2,n/2+1)+get_sum(n/2+2,n-2)*2+(n-1)*3+n*4)%mod;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
