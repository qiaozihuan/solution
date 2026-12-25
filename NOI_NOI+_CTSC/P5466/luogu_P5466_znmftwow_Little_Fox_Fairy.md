FFT 解决通配符问题。

首先我们知道，若当前有一个长为 $ x $ 的 border，那么该字符串就有一个长为 $ n-x $ 的循环节。

考虑在这个循环节上面做文章。

一个字符串有一个长为 $ len $ 的循环节可以表示为若 $ i \equiv j (\bmod \ len) $，则 $ s_i \equiv s_j (\bmod \ len) $。

这个东西是充要的，即若对于字符串上的所有 $ i,j $ 都满足上面这个性质，那么这个字符串就有长为 $ len $ 的循环节即长为 $ n-len $ 的 border。

那么我们的原问题就可以从判断是否有长为 $ i $ 的 border 转化为求是否对于所有 $ i,j $ 都有上面那个结论。

若 $ i \equiv j (\bmod \ len) $，则 $ len | \operatorname{abs}(i-j) $，那有个暴力的思路就是直接枚举值分别为 $ 0 $ 和 $ 1 $ 的两个位置 $ i,j $，判断 $ \operatorname{abs}(i-j) $ 是否满足条件。

这个过程可以 FFT 优化，即对于 $ s_i = 1 $，令 $ a_i = 1 $；对于 $ s_i=0 $，令 $ b_{n-i} = 1 $。那么将这两个做乘法卷积过后即可得到 $ c_{i-j+n} = a_i \times b_{n-j} $，减去 $ n $ 后即可判断 $ \operatorname{abs}(i-j) $ 是否出现过。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO 模板省去
} using namespace fast_IO;
const int N=2e6+10;
namespace Poly {
    // Poly 模板省去
} using namespace Poly;

int n,m,a[N],b[N],res[N];
int vis[N];
string s;
vector<int> e[N];
signed main() {
	cin>>s;n=s.size();
	rep(i,0,n-1) {
		if (s[i]=='0') a[i]++;
		else if (s[i]=='1') b[n-i]++;
	}
	Poly::Polymul(a,b,n+1,n+1,res);
	rep(i,1,2*n) vis[abs(i-n)]|=(res[i]>0);
	long long ans=0;
	rep(i,1,n-1) {
		bool can=0;
		for (int j=i;j<=n;j+=i) can|=(vis[j]);
		if (!can) ans^=(1ll*(n-i)*(n-i));
	}
	ans^=(1ll*n*n);
	cout<<ans<<endl;
	return (0-0);
} 
```
