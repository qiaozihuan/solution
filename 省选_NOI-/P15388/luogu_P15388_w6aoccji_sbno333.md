笨死了，简单题拿出了蓝紫难度构造，我还不会直接证明。

那就说说怎么在没有构造力下强行构造吧。

注意到我们打过 ARC，于是一个想法是把所有二进制下 $1$ 个数奇数的数拿出来，发现过掉了 $2^k$ 和 $2^k-1$ 的点。

进一步的，考虑找到最大 $k$ 使得 $2^k-1<n$，然后，$2^k-1$ 那边选二进制下 $1$ 个数奇数的数，另一边发现可以全选偶数，另一边贪心即可。

还是过不去啊。

考虑这个在我们需要选择 $1$ 时是对的。

我们猜测它选的最小数可以是 $2^k$ 形式。

此时我们按照除以 $2^k$ 的值分类，我们每类只考虑去掉最低 $k$ 位后的情况，每类只有都选或者都不选，于是又变成最小选 $1$，直接做就行。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int popcount[1000009];
int solve(int n,int k){
	int ans;
	ans=0;
	int g;
	g=(1ll<<__lg(n));
	for(int i=1;i<g;i++){
		if(popcount[i>>k]&1){
			ans++;
		}
	}
	int s0,s1;
	s0=s1=0;
	for(int i=g;i<=n;i++){
		if(popcount[i>>k]&1){
			s1++;
		}else{
			s0++;
		}
	}
	return ans+max(s0,s1);
}
void resolve(int n,int k){
	int ans;
	ans=0;
	int g;
	g=(1ll<<__lg(n));
	for(int i=1;i<g;i++){
		if(popcount[i>>k]&1){
			ans++;
		}
	}
	int s0,s1;
	s0=s1=0;
	for(int i=g;i<=n;i++){
		if(popcount[i>>k]&1){
			s1++;
		}else{
			s0++;
		}
	}
	cout<<ans+max(s0,s1)<<endl;
	for(int i=1;i<g;i++){
		if(popcount[i>>k]&1){
			cout<<i<<" ";
		}
	}
	if(s0>=s1){
		for(int i=g;i<=n;i++){
			if(!(popcount[i>>k]&1)){
				cout<<i<<" ";
			}
		}
	}else{
		for(int i=g;i<=n;i++){
			if((popcount[i>>k]&1)){
				cout<<i<<" ";
			}
		}
	}
	cout<<endl;
}
void _main(){
	int n;
	cin>>n;
	int ans;
	ans=0;
	int g;
	g=__lg(n);
	if(n<=3){
		resolve(n,0);
	}else{
		int ans,cc;
		cc=0,ans=solve(n,0);
		for(int i=1;i<g;i++){
			int g;
			g=solve(n,i);
			if(g>ans){
				cc=i;
				ans=g;
			}
		}
		resolve(n,cc);
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	for(int i=1;i<=1000000;i++){
		popcount[i]=popcount[i-(i&(-i))]+1;
	}
	int t,c;
	cin>>t>>c;
	while(t--){
		_main();
	}	
	return 0;
}
```
