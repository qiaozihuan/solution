这也是个题啊。

首先 $g(x)=(x-1)\bmod 9+1$。然后我们去问 $a=2^n$，根据欧拉定理就有 $q^{a}\equiv 1\pmod {4a}$。

然后 CRT 一下就知道 $q^a\bmod{36a}$ 了。

显然不用写 CRT，用个暴力枚举代替就行。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define MP make_pair
mt19937 rnd(time(0));
ll ans[55];
ll n,k;
void solve(){
	cin>>n>>k;
	for(int i=2;i<=n+1;i++){
		cout<<(1ll<<i)<<endl;
		ll x;cin>>x;x%=9;
		for(ll j=1;;j+=(1ll<<i+2)) if(j%9==x){
			ans[i-1]=j;
			break;
		}
	}
	cout<<36<<endl;
	for(int i=1;i<=n;i++){
		cout<<ans[i];
		if(i<n) cout<<' ';
	}
	cout<<endl;
}
int main(){
	ios::sync_with_stdio(false);
	// freopen("Otomachi_Una.in","r",stdin);
	// freopen("Otomachi_Una.out","w",stdout);
	int _;cin>>_;
	while(_--) solve();
	return 0;
}
```
