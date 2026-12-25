一开始幻视成斐波那契类似状物了，虚空思考了 5min。

考虑 $n\le 10^9<2^{30}$，所以 $a\ge2$ 的时候不会有太多项，而且容易证明对于每一个 $A_i \ge \sum_{j<i} A_j$，所以从大到小暴力做一下就好了。

所以我们考虑 $a=1$ 的时候的情况。

$A_i=a_0+i \times b$。

那么若有解，则 $n=k \times a_0 + t \times b$。

其中 $t\ge \dfrac{k(k+1)}{2}$。

这个东西可以拿 $\text{exgcd}$ 先求一组解，然后调整到 $k$ 最小的时候，毕竟 $k$ 越小越容易达成条件。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int T;
int a0,a,b,n;
int ans;
int w[104];

inline int exgcd(int a,int b,int &x,int &y){
	if (!b){
		x=1;
		y=0;
		return a;
	}
	int g=exgcd(b,a%b,x,y);
	int t=y;
	y=x-a/b*y;
	x=t;
	return g;
}

inline void solve(){
	cin>>a0>>a>>b>>n;
	if (!n){
		if (!a0 && !b){
			ans++;
		}
		return;
	}
	if (a0==0 && b==0){
		return;
	}
	
	if (a>1){
		int now=1;
		w[0]=a0;
		for (int i=1;i<=n;i++){
			now=i;
			w[i]=(w[i-1]*a+b);
			if (w[i]>=n){
				break;
			}
		}
		for (int i=now;i>=1;i--){
			if (n>=w[i]){
				n-=w[i];
			}
		}
		if (!n){
			ans++;
		}
		return;	
	}
	if (!a0){
		if (!b){
			return;
		}
		if (n%b==0){
			ans++;
		}
		return;
	}
	if (!b){
		if (n%a0==0){
			ans++;
		}
		return;
	}
	int x,y;
	int g=exgcd(a0,b,x,y);
	x=x*n/g;
	y=y*n/g;
	if (n%g){
		return;
	}
	int wb=b/g;
	int wa=a0/g;
	
	int k=x%wb;
	if (k<=0){
		k+=wb;
	}
	int t=(k-x)/wb;
	y=y-t*wa;
	
	if (k*(k+1)/2<=y){
		ans++;
	}
	return;
}

signed main(){
	cin>>T;
	while (T--){
		solve();
	}
	cout<<ans;
	return 0;
} 
```
