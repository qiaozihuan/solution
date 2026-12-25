看到异或问题，首先想到线性基，于是先建出原序列的线性基。

乍一看，这题不是做完了吗？根据 $Q$ 的二进制位就能求出他在线性基上的排名，再加一就是序列 $B$ 上的排名......吗？

观察样例，我们发现序列 $B$ 中有重复的数字，这些数使用线性基是统计不到的。但是，样例的 $B$ 中数的重复似乎很有规律：每个数重复的次数都一样。

这启发我们思考：假设线性基大小为 $k$，那么剩下 $n-k$ 个数都能被线性基中的数异或出来，可以看成 $0$。于是对于线性基中能异或出来的每个值，都有 $2^{n-k}$ 种选 $0$ 的方法，使异或值不变，也就是说每个值都会重复 $2^{n-k}$ 次。

有了这个结论，我们只需要把 $Q$ 在线性基上的排名乘上 $2^{n-k}$ 再加一，就是 $Q$ 在 $B$ 中的排名了。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mo=10086;
int n,x,q,p[1001],cn,su;
void in(int x){
	for(int i=30;i>=0;i--){
		if(!(x>>i&1))continue;
		if(!p[i]){
			p[i]=x;
			break;
		}
		x^=p[i];
	}
}
int pw(int a,int b){
	int an=1;
	while(b){
		if(b&1)an=an*a%mo;
		a=a*a%mo,b>>=1;
	}
	return an;
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>x,in(x);
	cin>>q;
	for(int i=0;i<=30;i++){
		if(!p[i])continue;
		if(q>>i&1)su+=(1ll<<cn);
		cn++;
	}
	su%=mo;
	cout<<su*pw(2,n-cn)%mo+1;
	return 0;
} 
```
