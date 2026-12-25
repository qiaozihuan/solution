比 Easy 版本难一点，很有意思。

我们可以先把全部灯泡取反一次，询问有几个灯泡被取反。
- 若有 $n-2$ 个灯泡或 $n$ 个灯泡，则按照和 Easy 版本一样的方式，若有 $n$ 个灯泡被取反就再把全部灯泡取反一次，然后二分两次分别找到两个灯泡即可，最大操作次数为 $3+2\lceil\log_2n\rceil=21$。
- 否则，我们先使用二分找到没有被取反的灯泡，然后再把全部灯泡取反一次。此时有个棘手的问题（也是大多数人获得 $95\text{ pts}$ 的原因）：我们无法知道之前没有被取反的灯泡这次是否被取反，因此需要额外多一次操作。但是，考虑到只有 $1$ 个不知道状态的灯泡，且我们知道这个灯泡的位置，那么我们可以在二分的**询问时**不使用这个包含这个灯泡的区间，类似于线段树的递归。最大操作次数同样为 $3+2\lceil\log_2n\rceil=21$。

代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,x,l,r,m,a,b;
signed main(){
	cin>>t;
	while(t--){
		cin>>n;
		cout<<"1 1 "<<n<<endl;
		cout<<"2 1 "<<n<<endl;
		cin>>x;
		if(x==n){
			cout<<"1 1 "<<n<<endl;
			l=1;
			r=n;
			while(l<r){
				m=l+r>>1;
				cout<<"2 "<<l<<' '<<m<<endl;
				cin>>x;
				if(x==0){
					l=m+1;
				}
				else{
					r=m;
				}
			}
			a=r;
			l=a+1;
			r=n;
			while(l<r){
				m=l+r>>1;
				cout<<"2 "<<l<<' '<<m<<endl;
				cin>>x;
				if(x==0){
					l=m+1;
				}
				else{
					r=m;
				}
			}
			b=r;
		}
		else if(x==n-2){
			l=1;
			r=n;
			while(l<r){
				m=l+r>>1;
				cout<<"2 "<<l<<' '<<m<<endl;
				cin>>x;
				if(x==m-l+1){
					l=m+1;
				}
				else{
					r=m;
				}
			}
			a=r;
			l=a+1;
			r=n;
			while(l<r){
				m=l+r>>1;
				cout<<"2 "<<l<<' '<<m<<endl;
				cin>>x;
				if(x==m-l+1){
					l=m+1;
				}
				else{
					r=m;
				}
			}
			b=r;
		}
		else{
			l=1;
			r=n;
			while(l<r){
				m=l+r>>1;
				cout<<"2 "<<l<<' '<<m<<endl;
				cin>>x;
				if(x==m-l+1){
					l=m+1;
				}
				else{
					r=m;
				}
			}
			a=r;
			cout<<"1 1 "<<n<<endl;
			l=1;
			r=n;
			while(l<r){
				m=l+r>>1;
				if(a<=m){
					cout<<"2 "<<m+1<<' '<<r<<endl;
					cin>>x;
					if(x==1){
						l=m+1;
					}
					else{
						r=m;
					}
				}
				else{
					cout<<"2 "<<l<<' '<<m<<endl;
					cin>>x;
					if(x==1){
						r=m;
					}
					else{
						l=m+1;
					}
				}
			}
			b=r;
		}
		cout<<"3 "<<a<<' '<<b<<endl;
	}
	return 0;
}
```
