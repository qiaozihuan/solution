直接推式子。  
$\sum\limits^{n}_{i=1}{(pi) \bmod q}=\sum\limits^{n}_{i=1}{pi-\left\lfloor{\frac{pi}{q}}\right\rfloor q}=\frac{pn(n+1)}{2}-q\sum\limits^{n}_{i=1}{\left\lfloor{\frac{pi}{q}}\right\rfloor}$

可以观察到右侧求和式为 [类欧算法](https://oi-wiki.org//math/number-theory/euclidean/#%E4%BB%A3%E6%95%B0%E8%A7%A3%E6%B3%95)。最终时间复杂度为 $O(W\log\min(p,q,n))$。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
int T;
LL solve(LL a,LL b,LL c,LL n){
  	if(a>=c||b>=c) return solve(a%c,b%c,c,n)+a/c*n*(n+1)/2+b/c*(n+1);
  	LL m=(a*n+b)/c;
  	if(!m) return 0;
  	return m*n-solve(c,c-b-1,a,m-1);
}
int main(){
    ios::sync_with_stdio(0); cin.tie(0);
    cin>>T;
    while(T--){
		LL p,q,n;
        cin>>p>>q>>n;
        cout<<p*n*(n+1)/2-q*solve(p,0,q,n)<<'\n';
    }
    return 0;
}
```
