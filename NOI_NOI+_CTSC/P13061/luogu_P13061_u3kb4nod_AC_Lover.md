### [P13061 [GCJ 2020 #1C] Oversized Pancake Choppers](https://www.luogu.com.cn/problem/P13061)

首先我们知道答案的上界是 $d$，因为可以用 $d$ 刀切无限小的 $d$ 块。

那么答案在什么情况下才可以缩小呢，先假设我们要切出的蛋糕大小为 $x$，则我们发现唯一能缩小的方法就是在 $\frac{a_i}{x}=t$ 为整数时，我们可以只切 $t-1$ 刀就能切出 $t$ 块，这种情况下恰好省下了 $1$ 刀。

那么如果我们想让答案变小，则我们发现切的蛋糕大小一定在下面这些集合中：
$$
\left\{\frac{a_1}{1},\frac{a_1}{2},\frac{a_1}{3},\dots,\frac{a_1}{d}\right\}\left\{\frac{a_2}{1},\frac{a_2}{2},\frac{a_2}{3},\dots,\frac{a_2}{d}\right\}\dots\left\{\frac{a_n}{1},\frac{a_n}{2},\frac{a_n}{3},\dots,\frac{a_n}{d}\right\}
$$
总共有 $n\times d$ 个方案，对于一个固定的 $x$，我们可以先判断其是否可以切出 $\ge d$ 个块，如果可以，我们再看看这个 $x$ 可以贡献多少个整除时的 $-1$，每个可以被整除的决策，记其切除块数为 $w_i$，其意义是，得到 $w_i$ 块，需要 $w_i-1$ 次切。根据贪心，我们肯定是按照 $w_i$ 从小到大处理，这样可以贡献尽量多的 $-1$。这样非常暴力的做其时间复杂度是 $O(n^2d\log n)$ 的，无法通过，需要进行优化。

对于判断 $x$ 是否可以切出 $\ge d$ 个块，注意到这个可行性是有单调性的，考虑先将所有的分数约分后都存起来，从小到大排序后离散化，这样就可以二分找到最大的 $L$ 使得其可以切出 $\ge d$ 个块，现在考虑对于 $\le L$ 的分数 $x$ 求出答案。对于化简后和 $x$ 相等的分数，将其按照 $w_i$ 从小到大排序后做上述的贪心即可。时间复杂度为 $O(nd\log nd)$，可以通过。

:::info[代码]
```cpp
#include <bits/stdc++.h>	 
#define psb push_back

using namespace std;

typedef long long ll;
template<class T>void Min(T &x,T y) { if (y<x) x=y; }
const int N=10005,M=500005;
int n,d;
ll a[N];
struct Node
{
	ll a,b; int w;
	bool operator < (const Node &o) const { return a*o.b < o.a*b; }
	bool operator != (const Node &o) const { return a!=o.a || b!=o.b; }
} fact[M]; int tot;
vector<int> wei[M];

bool check(int mid)
{
	ll sum=0;
	for (int i=1;i<=n;i++) sum+=a[i]*fact[mid].b/fact[mid].a;
	return sum>=d;
}
 
int solve()
{
	cin >> n >> d;
	for (int i=1;i<=n;i++) cin >> a[i];
	
	tot=0;
	for (int i=1;i<=n;i++)
	{
		for (int j=1;j<=d;j++)
		{
			int g=__gcd(a[i],(ll)j);
			fact[++tot]={a[i]/g,j/g,j};
		}
	}
	sort(fact+1,fact+tot+1);
	int idx=1; for (int i=1;i<=tot;i++) wei[i].clear();
	for (int i=1;i<=tot;i++)
	{
		if (i!=1 && fact[i]!=fact[i-1]) fact[++idx]=fact[i];
		wei[idx].psb(fact[i].w);
	}
	tot=idx;
	
	int lb=1,rb=tot,L=0;
	while (lb<=rb)
	{
		int mid=(lb+rb)>>1;
		if (check(mid)) L=mid, lb=mid+1;
		else rb=mid-1;
	}
	int ans=1e9;
	for (int i=1;i<=L;i++)
	{
		sort(wei[i].begin(),wei[i].end());
		int res=0, rest=d; 
		for (int w : wei[i])
		{
			if (rest>=w) res+=w-1, rest-=w;
			else break;
		}
		Min(ans,res+rest);
	}
	return ans;
}

int main()
{
	//freopen("cake.in","r",stdin);
	//freopen("cake.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	int T; cin >> T;
	for (int _=1;_<=T;_++) 
	{
		int res=solve();
		cout << "Case #" << _ << ": " << res << "\n";
	}
	
	return 0;
}
```
:::
