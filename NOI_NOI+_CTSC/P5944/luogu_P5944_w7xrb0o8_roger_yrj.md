这题一眼 CRT。

因为我们只知道每次谁会出圈。通过暴力模拟，我们可以知道出圈的人和最开始报数的人的距离。这个距离也就是 $k\ \bmod$ 圈内人数的值。

这样，我们可以得到 $k\bmod i\ (2\le i\le n)$ 的值。直接 CRT 即可。

注意特判 $0$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=30;
int n,vis[N],a[N];
ll M=1,B=0;
void merge(ll &m1,ll &b1,ll m2,ll b2){
	ll m3=m1/__gcd(m1,m2)*m2;
	for(ll i=0;i<m2;i++){
		ll x=i*m1+b1;
		if(x%m2==b2){
			b1=x%m3,m1=m3;
			return;
		}
	}
	cout<<"NIE";
	exit(0);
} 
int main(){
	cin>>n;
	for(int i=1,x;i<=n;i++)scanf("%d",&x),a[x]=i;
	for(int i=n,j=1;i>1;i--){
		int x=1,y=a[n-i+1];
		for(;j!=y;j=j%n+1)if(!vis[j])x++;
		vis[j]=1;x%=i;
		merge(M,B,i,x);
	}
	if(B)cout<<B;
	else cout<<M;
}
```
