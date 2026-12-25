先看见 mex，如果只有一个数且等于 $k$，那么不需要操作，否则最后一次操作一定由 $0$ 至 $k-1$ 操作一次得来，对于 $\ge k$ 的元素，若包含 $0$ 至 $k$ 的所有数，那么我们必须先把 $\ge k$ 的数变成 $0$，然后再进行操作，否则可以把 $\ge k$ 的数在任意一次操作中加进去，对答案没有任何影响，于是现在唯一的问题只剩下对于 $<k$ 的数怎么凑出 $0$ 至 $k-1$。

先考虑怎么从空集生成数 $x$，操作数为 $f_x$，有 $f_0=0$，容易发现生成 $x+1$ 时需要一个 $x$ 和 $0$ 到 $x-1$，这恰好是生成 $x$ 时的上一步，归纳得 $f_{x+1} = 2f_x$。此时，已有的数可以直接用，剩下一些多余的数和空的位置，随后，我们考虑尽可能好得利用已有的数。如果先放小数，可能导致大数不能用，而先用大数，占用了小数可能的位置，损失的贡献显然不会多于先用小数，于是考虑从大到小使用多余的数。

$k-1$ 需要使用 $1$ 次，比它小的 $k-2$ 最多可以使用 $2$ 次，继续模拟可以发现，若数减小 $d$，可以使用的最大次数会乘上 $2^d$，而目前使用 $x$ 对 $x-1$ 使用个数的影响为 $2\cdot lim-use$（原因是要凑一个 $x$ 的过程中恰好使用了一个 $x-1$），其中 $lim$ 为 $x$ 的使用次数上限，求 $use$ 时，可以将 $lim$ 和 $cnt$ 取较小，得出真正可以使用的数目，将答案去掉原本需要的 $use \cdot 2^x$ 即可，写的时候注意细节。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+5;
const ll mod = 998244353;
int n;
ll a[N],k,b[N],tt[40];
ll ksm(ll x,ll y){
	ll ret=1;
	while(y){
		if(y&1)ret=ret*x%mod;
		y>>=1,x=x*x%mod;
	}return ret;
}
struct upd{pair<ll,int> pre,aft; };
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int _;cin>>_;tt[0]=1;
	for(int i=1;i<=30;++i)tt[i] = (tt[i-1]*2);
	while(_--){
		cin>>n>>k;bool ist=0,hav=1;
		int cnt=0;ll ans = 0;
		for(int i=1;i<=n;++i){
			cin>>a[i];
			if(a[i]<k)b[++cnt] = a[i];
			else if(a[i]==k)ist=1;
		}
		if(n==1 && a[1] == k){
			cout<<0<<"\n";
			continue;
		}
		sort(b+1,b+cnt+1);
		b[++cnt] = k;(ans += (ksm(2,b[1])+mod-1)%mod)%=mod;
		for(int i=1;i<cnt;++i){
			int len = 0;
			while(b[i] == b[i+1])++len,++i;
			ans = (ans + ksm(2,b[i+1])-ksm(2,b[i]+1)+mod)%mod;
			if(b[i+1]-b[i] != 1){hav=0;}
		}
		ll lst = k,lim = 1;
		for(int i=cnt-1;i;--i){
			ll len = 1;
			while(i>1&&b[i] == b[i-1])--i,++len;
			int d = lst-b[i]-1;
			lim = (d >=20 ? (ll)n : min((ll)n,lim*(1ll<<d)));//相差太大直接判，防止炸，而且大于n无意义
			ll use = min(len,lim);
			ans = (ans-(use-1)*ksm(2,b[i])%mod+mod)%mod;//有一个在上面已经减去了
			lim = lim*2-use;lst=b[i];
		}
		if(hav && ist && b[1]==0)cout<<2<<"\n";
		else cout<<(ans+1)%mod<<"\n";
	} 
	return 0;
} 
```
