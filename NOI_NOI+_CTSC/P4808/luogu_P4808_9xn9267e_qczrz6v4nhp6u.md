NOIP 能不能给我出这种题啊？？？

### Solution

首先一眼丁真有递推式

$$f_i=\sum_{2\le j\le i}f_{\lfloor\frac ij\rfloor}$$

考虑直接记搜。然后你发现这不就求是 $f$ 的块筛吗，跟朴素杜教筛一个复杂度 $O(n^{\frac 34})$。

然后发现 `map` 会被卡常，于是使用经典技巧：开静态数组，如果 $i\le \sqrt n$ 则访问 $i$，否则访问 $\lfloor\frac{n}{i}\rfloor+\sqrt n$ 即可。

另外还可以用杜教筛的那个根号分治进一步优化常数，但是我比较懒所以没搞。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=1e5+5;
int global_n,B;
ll f1[N],f2[N];
ll calc(int n){
	if(n==1)return 1;
	if(n<=B&&f1[n])return f1[n];
	if(n>B&&f2[global_n/n])return f2[global_n/n];
	ll res=0;
	for(int l=2,r;l<=n;l=r+1){
		r=n/(n/l);
		res+=(r-l+1)*calc(n/l);
	}
	return (n<=B?f1[n]:f2[global_n/n])=res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>global_n;B=sqrt(global_n);
	cout<<calc(global_n)<<'\n';
	return 0;
}
```
