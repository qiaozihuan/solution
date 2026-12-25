组合意义大法好！

考虑偶数情况，先刻画过程，由数学归纳法容易证明任意情况下第一个和第 $n$ 个始终相邻。

于是我们容易看出和第一个交换的都是编号奇数的，和第 $n$ 个交换的都是编号偶数的。

不妨第一个比第 $n$ 个大，考虑存在太难了，计算反过来的任意，于是奇数编号都比第 $n$ 个大，偶数都比第一个小，我们把第一个和偶数编号打包，第 $n$ 个奇数打包，黑白染色确定哪个包，于是第一个和第 $n$ 个就能确定是谁，只需要在值域上黑白不严格偏序即可，最后别忘了乘上阶乘。

奇数就是另外第一个和第二个换，第 $n$ 个和第三个换，这俩值必须二者之间，把他们和第一个打包，然后也是黑白染色，考虑枚举比最大的白小的黑有 $i$ 个的方案，乘上系数即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int jc[1000009];
int mod;
int ny[1000009];
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int c(int n,int m){
	if(m<0||m>n){
		return 0;
	}
	return jc[n]*ny[m]%mod*ny[n-m]%mod;
}
void _main(){
	int n;
	cin>>n>>mod;
	jc[0]=1;
	for(int i=1;i<=n;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	ny[n]=ksm(jc[n],mod-2);
	for(int i=n-1;i>=0;i--){
		ny[i]=ny[i+1]*(i+1)%mod;
	}
	if(n&1){
		if(n==3){
			cout<<4<<endl;
		}else{
			int ans;
			ans=0;
			for(int z=3;z<=n-(n-1)/2;z++){
				ans+=c(z-1,2)*c((n-1)/2+z-1,z)%mod;
				ans%=mod;
			}
			for(int z=3;z<=n-(n-2)/2;z++){
				ans+=c(z-1,2)*c((n-2)/2+z-1,z)%mod;
				ans%=mod;
			}
			/*for(int z=3;z<=n-1;z++){
				int sum;
				sum=0;
				for(int i=1;i<=n-z;i++){
					sum+=c(z-3,(n-4)/2-(i-1))+c(z-3,(n-3)/2-(i-1));
				}
				ans+=sum*c(z-1,2)%mod;
				ans%=mod;
			}*/
			//cout<<ans<<endl;
			ans=ans*jc[(n-4)/2]%mod*jc[(n-3)/2]%mod;
			ans*=2;
			ans%=mod;
			ans=jc[n]-ans+mod;
			ans%=mod;
			cout<<ans<<endl;
		}
	}else{
		int ans;
		ans=(c(n,n/2)-1)*2%mod;
		ans=jc[n/2-1]*jc[n/2-1]%mod*ans%mod;
		ans=(jc[n]-ans+mod)%mod;
		cout<<ans<<endl;
	}
	//a_n>a_1
	//a_ou,a_3>a_1
	//a_2,a_ji<a_n
	//a_1<a_2,a_3<a_n
}
signed main(){
	//ji
	//a_1和a_2,a_n和a_3
	//a_1 和 a_ji
	//a_n 和 a_ou
	//ou
	//a_1和a_ji
	//a_n和a_ou 
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
