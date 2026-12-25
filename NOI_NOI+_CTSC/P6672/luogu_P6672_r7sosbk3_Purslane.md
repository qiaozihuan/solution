# Solution

MO 学的头疼。回来学 OI。

考虑每张牌打出之后会对手中牌的数量产生什么样的影响。也就是 $\Delta_i=w_i-1$。（空牌的 $w$ 为 $0$）

然后你发现你最开始相当于有 $1$ 张手牌。而任何一个时刻你都得至少有一张手牌（最后一个时刻除外），也就是任何一个时刻你的 $\Delta$ 的前缀和都得是非负的。不过最后一个时刻会变成 $-1$。

那么你发现等价于任何一个后缀都是负的。我们不妨求这样的长度为 $m+1$ 的排列的个数。

然后根据 Raney 引理，这样的排列只有 $m!$ 个。

因为最后一个数是负的，因此只能是 $-1$。所以这些排列都满足最后一个时刻前缀和变成 $-1$。

不过这些 $-1$ 之间不做区分，你只希望它是最后一张固定的手牌，因此答案其实是

$$\frac{m!}{m-n+1}$$

感谢外校老哥的博客。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
int n,m,w;
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>w,m+=w;
	ll ans=1;
	ffor(i,1,m) if(i!=(m-n+1)) ans=ans*i%998244353;
	cout<<ans;
	return 0;
}
```
