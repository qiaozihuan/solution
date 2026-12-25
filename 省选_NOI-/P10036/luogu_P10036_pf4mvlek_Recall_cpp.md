好题，非常困难，看了题解、想了一个晚上才会，记录一下。

肯定是 dp，设 $dp_i$ 为最后一个数为 $i$ 的方案数。

设 $vis_i$ 表示 $i$ 是否处在 $a$ 数组中。

能转移到 $i$ 的 $j$ 需要满足 $j+1 \le i \le 2j$。

变一下形，即为 $j\in [\left \lceil \frac{x}{2} \right \rceil , i-1]$。

所以 $dp_i=vis_i+\sum^{i-1}_{j=\left\lceil\frac{i}{2}\right\rceil}dp_j$。

还是很暴力，但是只求一段连续的和，考虑使用前缀和优化。

设 $f_i=\sum^i_{j=1} dp_j$。

转移可以看成 $dp_i=vis_i+f_{i-1}-f_{\left\lceil\frac{i}{2}\right\rceil-1},f_i=f_{i-1}+dp_i$。

这个时候 $dp$ 数组就没有多大用了，因为答案可以用 $f_n-f_{n-1}$ 表示出来。

发现那个前缀和的下标非常难看，可以改写一下。

把转移的 $i$ 往前挪一位，即为由 $i$ 转移到 $i+1$。

因为有 $\left\lceil\frac{i+1}{2}\right\rceil-1=\left\lfloor\frac{i}{2}\right\rfloor$，所以原来的式子就可以写为 $f_{i+1}=2\times f_i-f_{\left\lfloor\frac{i}{2}\right\rfloor}+vis_i$。

先不管 $vis$ 的贡献，前面的如何减少空间消耗。

因为转移只用到了 $i$ 和 $\left\lfloor\frac{i}{2}\right\rfloor$，所以考虑只存形如 $f_{\left\lfloor\frac{i}{2^x}\right\rfloor}$ 的数。

现在来看这些项如何转移。

由 $i-1$ 到 $i$ 的过程中，只有 $2^x\le lowbit(i)$ 的 $f_{\left\lfloor\frac{i}{2^x}\right\rfloor}$ 会改变，并且都是 $+1$。

这句话可以写出一些数的二进制来进行理解。

然后 $f_{\left\lfloor\frac{i}{2^x}\right\rfloor}$ 的转移就和上面的式子一样了，因为 $f_{\left\lfloor\frac{i}{2^{x+1}}\right\rfloor}$ 已经被处理出来了。

思维难度高的代价是代码难度极其小。

代码如下。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<int,int> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
namespace cute_fzj_kuai_ruarua{
	const ll mod=1e9+7;
	int now[33];
	ll f[33];
	int a[1000005];
	int n,m;
	void main(){
		cin>>n>>m;
		for(int i=1;i<=m;i++){
			cin>>a[i];
		}
		a[m+1]=INF;
		ll ans=0;
		for(int i=1;i<=n;i++){
			int _=lowbit(i);
			int j=0;
			while(_){
				j++;
				_>>=1;
				f[j]=(f[j]*2-f[j+1]+mod)%mod;
				if(a[now[j]+1]==(i>>(j-1))){
					now[j]++;
					f[j]=(f[j]+1)%mod;
				}
			}
			if(i==n-1) ans=(ans-f[1]+mod)%mod;
			if(i==n) ans=(ans+f[1])%mod;
		}
		cout<<ans;
	}
}
using namespace cute_fzj_kuai_ruarua;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cute_fzj_kuai_ruarua::main();
	return 0;
}
```
