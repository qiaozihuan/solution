记 $n=n_A,m=n_B$。

考虑这个值在 $(n+m)$ 个格子里面随机分配的形式很概率啊，对着概率 DP。设 A 能够到达第 $i$ 位，B 能到达第 $j$ 位的概率为 $f_{i,j}$。有 $f_{1,1}=1$。

有两种情况，A 往前走一步或者 B 往前走一步转移到当前 $i,j$。A 能往前走当且仅当 $i$ 的钥匙落在了 A 游戏的前 $i-1$ 个格子或者落在了 B 的 $j$ 个格子里，从 B 转移同理，有 $f_{i,j}=f_{i-1,j}\times\frac{i+j-1}{n+m}+f_{i,j-1}\times\frac{i+j-1}{n+m}=(f_{i-1,j}+f_{i,j-1})\times\frac{i+j-1}{n+m}$。吗？

不难发现中间有一部分是算重的，也就是两种情况的交集。它们都从 $f_{i-1,j-1}$ 转移过来了一次，这样的概率也就是 $i,j$ 的钥匙都落在 $(i-1,j-1)$ 里面，概率就是 $(\frac{i+j-2}{n+m})^2$。斥掉这一部分，得到最终转移：

$$f_{i,j}=(f_{i-1,j}+f_{i,j-1})\times\frac{i+j-1}{n+m}-f_{i-1,j-1}\times(\frac{i+j-2}{n+m})^2$$

答案即为到 $n,m$ 的概率乘上总方案数，有 $(n+m-2)$ 把钥匙放在 $(n+m)$ 个位置，$(n+m)^{n+m-2}$。$(n+m)^{-1}$ 提前算出来，复杂度 $\mathcal O(nm)$。

:::info[P17387]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define ir(i,a,b) for(int i=b;i>=a;i--)
#define db double
#define ld long double
#define YES cout<<"YES\n"
#define Yes cout<<"Yes\n"
#define NO cout<<"NO\n"
#define No cout<<"No\n"
#define re return
#define len(str) (str.length())
#define inr(L,R,l,r) (l<=L and R<=r)
#define ofr(L,R,l,r) (L>r or l>R)
#define lowbit(x) (x&(-x))
#define tn2 tuple<node*,node*>
#define tn3 tuple<node*,node*,node*>
#define mt make_tuple
#define np nullptr
#define ioo cin.tie(0)->sync_with_stdio(0);cout.tie(0)->sync_with_stdio(0);
#define popc __builtin_popcount
using namespace std;
ll f[3141][3141];
int n,m,P;
ll qpow(ll a,ll b)
{
	ll res=1,bas=a;
	while(b)
	{
		if(b&1) res=res*bas%P;
		bas=bas*bas%P;
		b/=2;
	}
	re res;
}
ll inv(ll x)
{
	re qpow(x,P-2);
}
int main()
{
	cin>>n>>m>>P;ll q=inv(n+m);
	rep(i,1,n)
	{
		rep(j,1,m)
		{
			if(i==1 and j==1) f[i][j]=1;
			else{
				
				f[i][j]=((f[i][j-1]+f[i-1][j])%P*(i+j-1)%P*q%P+P-f[i-1][j-1]*(i+j-2)%P*q%P*(i+j-2)%P*q%P)%P;
			}
		}
	}
	cout<<f[n][m]*qpow(n+m,n+m-2)%P;
}
```
:::
