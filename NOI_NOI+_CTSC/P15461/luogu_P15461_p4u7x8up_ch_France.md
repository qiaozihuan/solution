[点击此处食用更佳。](https://www.luogu.com.cn/article/p4u7x8up)

## 思路：

设 $f_i$ 代表 $i$ 个当前货币兑换后能得到的最小总数量，则递推式子为：

- 若 $x<b$，则 $f_i=i$。
- 若 $x \ge b$，则 $i=q \times b+r$，即剩余 $r$ 个当前层货币，因此 $f_i=r+f_{q \times a}$。

则总递推式就为：
$$f_i=i \bmod b+f_{\left\lfloor\frac{i}{b}\right\rfloor \times a}$$

由于每次兑换的核心是减少量，用 $b$ 个换 $a$ 个，减少了 $c=b-a$ 个货币。

对于当前可兑换的份数 $\left\lfloor\dfrac{i}{b}\right\rfloor$，我们需要计算多轮兑换的总减少量。即为单次减少量 $c$ 和总兑换份数 $ans$ 的乘积。

因此最后的总答案为$n-c \times ans$。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
using namespace std;
int n,a,b,t;
signed main(){
	I_love_ch;
	China;
	France;
	cin>>t;
	while(t--){
		cin>>n>>a>>b;
		int c=b-a;
		int d=n/b;
		int ans=0;
		while(d){
			int dd=(d*c+b-1)/b;
			int cc=(b*(dd-1))/c+1;
			int k=max(1ll,(d-cc)/dd);
			ans=ans+k*d-dd*k*(k-1)/2;
			d=d-k*dd;
		}
		cout<<n-c*(ans)<<endl;
	}
	ch_France;
}
```
