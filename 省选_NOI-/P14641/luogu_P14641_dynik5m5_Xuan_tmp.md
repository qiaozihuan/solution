第一步永远是令 $a_{p-1}=0$，接下来分两种情况讨论。
### $n$ 是 $p$ 的二次剩余
由欧拉判别法，我们知道 $n^{\frac{p-1}{2}}\equiv 1\pmod p$。所以当评测机给出 $a_i=x$ 的操作时：
- 若 $i\ge \frac{p-1}{2}$，那么我们给出 $a_{i'}=n-1-x$，其中 $i'=i-\frac{p-1}{2}$。此时 $a_in^i+a_{i'}n^{i'}\equiv n^i[x+(n-1-x)\times n^{\frac{p-1}{2}}]\equiv n^i[x+(n-1-x)]\equiv n^i\times(n-1)\pmod p$。
- 若 $i< \frac{p-1}{2}$，那么我们给出 $a_{i'}=n-1-x$，其中 $i'=i+\frac{p-1}{2}$。此时 $a_in^i+a_{i'}n^{i'}\equiv n^{i'}[(n-1-x)+x\times n^{\frac{p-1}{2}}]\equiv n^{i'}\times(n-1)\pmod p$。

容易发现，最终总会有 $\sum_{i=0}^{p-1}a_in^i\equiv \sum_{i=0}^{\frac{p-1}{2}-1}(n-1)n^i\equiv n^{\frac{p-1}{2}}-1\equiv 0\pmod p$，满足要求。
### $n$ 是 $p$ 的二次非剩余
由欧拉判别法，我们知道 $n^{\frac{p-1}{2}}\equiv -1\pmod p$。所以当评测机给出 $a_i=x$ 的操作时，我们给出 $a_{i'}=x$，其中：
- 若 $i\ge \frac{p-1}{2}$，则 $i'=i-\frac{p-1}{2}$。
- 若 $i< \frac{p-1}{2}$，则 $i'=i+\frac{p-1}{2}$。

此时 $x\times n^i+x\times n^{i'}\equiv n^{\min(i,i')}(x+x\times n^{\frac{p-1}{2}})\equiv 0\pmod p$，因此最终的 $\sum_{i=0}^{p-1}a_in^i\equiv 0\pmod p$，满足要求。

因此逐句实现即可。
### code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,p;
int ksm(int a,int q,int mod){
	int res=1;
	while(q){
		if(q&1)res=res*a%mod;
		a=a*a%mod;
		q>>=1;
	}
	return res;
}
signed main(){
	cin>>p>>n;
	cout<<p-1<<" 0"<<endl;
	if(ksm(n,(p-1)/2,p)==1){
		int l=(p-1)/2;
		for(int i=1;i<=l;i++){
			int ps,x;cin>>ps>>x;
			if(ps>=l)ps-=l;
			else ps+=l;
			cout<<ps<<" "<<n-1-x<<endl;
		}
	}
	else{
		int l=(p-1)/2;
		for(int i=1;i<=l;i++){
			int ps,x;cin>>ps>>x;
			if(ps>=l)ps-=l;
			else ps+=l;
			cout<<ps<<" "<<x<<endl;
		}
	}
	return 0; 
}
```
