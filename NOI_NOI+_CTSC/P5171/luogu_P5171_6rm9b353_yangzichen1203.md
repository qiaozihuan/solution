类欧模板题。

$$ans=\sum_{x=0}^{\lfloor\frac{c}{a}\rfloor}\left(\left\lfloor\frac{c-ax}{b}\right\rfloor+1\right)$$

设

$$m=\left\lfloor\frac{c}{a}\right\rfloor$$

则

$$ans=\sum_{x=0}^{m}\left(\left\lfloor\frac{c-a(m-x)}{b}\right\rfloor+1\right)$$

$$=\sum_{x=0}^{m}\left\lfloor\frac{ax+c-am+b}{b}\right\rfloor$$

直接上板子就做完了，时间复杂度显然是 $\log$ 级别的。

:::success[Code]
```python
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
long long f(long long n,long long a,long long b,long long c){
	if(a==0) return (b/c)*(n+1);
	if(a>=c||b>=c){
		return f(n,a%c,b%c,c)+n*(n+1)/2*(a/c)+(n+1)*(b/c);
	}else{
		int m=(a*n+b)/c;
		return n*m-f(m-1,c,c-b-1,a);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	long long a,b,c;
	cin>>a>>b>>c;
	cout<<f(c/a,a,c+b-a*(c/a),b)<<endl;
	return 0;
}
```

:::
