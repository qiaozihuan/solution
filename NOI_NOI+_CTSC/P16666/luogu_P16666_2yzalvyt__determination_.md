我们称希望尽可能少的人为 Alice，尽可能多的人为 Bob。

* 显然的事实 0：Alice 一定只会删，Bob 一定只会合并。

* 显然的事实 1：最终留下的一定是原序列上的一个区间。

然后分讨 Alice 最后一次操作和 Bob 最后一次操作的情况。由于 Bob 最后一次操作更简单所以我们先讨论 Bob。

# Bob 最后一次操作

设 Alice 能够操作 $k=\lfloor \frac{n-1}{2}\rfloor$ 次，那么显然 Alice 可以自由决定从边界处删除 $k$ 个数，而 Bob 无力阻止。因此有一个答案有一个显然的上界就是 $\min_{i=1}^{n-k+1}(\sum_{j=i}^{i+k-1}a_j)$。而这个上界也是可以达到的，Bob 找到一个与两边距离都 > Alice 剩余步数的点进行合并即可保证 Alice 无论如何都无法利用 Bob 删点。而在这个 case 下是可以保证能找到的。

# Alice 最后一次操作

可以发现这个 case 不能保证这个上界可以取到了，我们考虑搞一个更严格的界。

设 Alice 需要操作 $k=\lfloor\frac{n}{2}\rfloor$ 次，那么显然如果划分出 $k+1$ 段则 Alice 不可能将每个段都破坏，因此答案不可能小于划分出每一段和的最小值。于是得到了一个下界。

现在我们证明这个东西是上界。实际上是希望证明“若无法将序列划分为 $k+1$ 段使每一段的和都 $\ge x$，则 Alice 一定有策略让结果 $<x$”。

考虑黑白染色。以 1 为最初的左端点，找到最小的让这一段的和 $\ge x$ 的右端点，在这里分段。我们划分出了 $\le k$ 段整段，将整段的右端点染成黑色，其他点染成白色。显然每段白色连续段的和都 $<x$。

我们规定合并时若某个球是黑色的则合并产物也是黑色的，否则合并产物是白色的。那么显然两个白色连续段不会合并，黑球个数单调不增。于是，只需要黑球个数在最终为 0 则最终结果一定 $<x$。

现在给出一个构造性策略，让最后一定没有黑球，显然这样最终结果就达标了。

Alice 每次操作时，若边界有黑球则删掉这个黑球，若有两个相邻黑球则合并这两个相邻黑球，否则随便删一个位置。考虑最后一个随便删一个位置的回合，设该回合结束后 Alice 还剩下 $t$ 次操作，显然剩下的长度是 $2t+1$，此时该 Bob 操作。当然显然如果没有这样的回合则显然最后不会剩下黑球。

由于此时既没有端点是黑球且没有相邻黑球，所以还剩下至多 $t$ 个黑球。而由于此后每次操作都会删掉一个黑球，所以最后会剩下 0 个黑球。

现在我们就证完了这个同时也是一个上界。最小值最大直接二分做完了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=2e5+10,M=2e5+10;
mt19937 rnd(time(0));
int n,k,a[N],pre[N],suf[N];
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	freopen("game.in","r",stdin);
	freopen("game.out","w",stdout);
	cin >> n >> k;
	for ( int i = 1 ; i <= n ; i++ )cin >> a[i];
	if(n%2!=k%2)
	{
		for ( int i = 1 ; i <= n ; i++ )pre[i]=pre[i-1]+a[i];
		for ( int i = n ; i ; i-- )suf[i]=suf[i+1]+a[i];
		k=(n-1)/2+(k==0&&n%2==0);
		int mx=0;
		for ( int i = 0 ; i <= k ; i++ )mx=max(mx,pre[i]+suf[n-(k-i)+1]);
		cout << pre[n]-mx;
	}else{
		k=n/2+1;
		int l=1,r=1e9;
		auto check=[&](int Lim){
			int cnt=0,sum=0;
			for ( int i = 1 ; i <= n ; i++ )
				if((sum+=a[i])>=Lim)sum=0,cnt++;
			return cnt>=k;
		};
		while(l<r)
		{
			int mid=(l+r+1)/2;
			if(check(mid))l=mid;
			else r=mid-1;
		}
		cout << l << endl;
	}
	return 0;
}
```
