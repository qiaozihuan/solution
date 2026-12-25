绝世好题。

考虑我们不敢高精度，于是跟着题目做一个简单情况 $b_i=2$。

发现无论如何逃不了高精度保留多位。

于是高精度怎么办。

我们考虑 $b_i=10$，发现直接高精度枚举 $i_0$ 即可，每加一个 $a_i$ 每位乘一下在十进制进位。

复杂度 $O(nm)$。

考虑一般情况。

考虑进位不是每位进的个数必须一样，可以第 $i$ 位每 $b_i$ 位进一。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int b[5009];
int bb[5009];
__int128 s[5009];
int a[5009];
int n,m;
void jw(){
	for(int i=1;i<=m;i++){
		s[i+1]+=s[i]/b[i];
		s[i]%=b[i];
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	bb[0]=1;
	for(int i=1;i<=m;i++){
		cin>>b[i];
		bb[i]=bb[i-1]*b[i]%mod;
	}
	s[1]=1;
	jw();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			s[j]*=a[i];
		}
		jw();
		int ans,sum;
		ans=sum=0;
		for(int j=1;j<=m;j++){
			sum+=s[j]*bb[j-1];
			sum%=mod;
			ans=ans*mod+sum;
			ans%=1000000007;
		}
		cout<<ans<<endl;
	}
	return 0;
}
```
