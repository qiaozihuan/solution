首先根据小学数学 $f(n)=\frac{x^n-1}{x-1}$。

其次根据初中数学 $\gcd(f(a),f(b))=f(\gcd(a,b))$。

然后根据归纳可得 $\gcd(f(a_1),f(a_2),\dots,f(a_m))=f(\gcd(a_1,a_2,\dots,a_m))$。

我们发现我们现在要求 $\operatorname{lcm}$，而我们容易对于一系列 $a_i$ 求出 $\gcd$，不难想到 $\min-\max$ 容斥。（在这里是 $\gcd-\operatorname{lcm}$） 

于是，我们将问题转化为了对于每个 $p$ 有多少大小为奇数或偶数的 $a$ 的子集 $T$ 满足 $\gcd_{v\in T}v=p$。

套路地转化为 $p|\gcd_{v\in T}v$，于是我们只需要对于每个 $p$ 计算出有多少 $v\in a$ 满足 $p|v$，然后预处理系数（直接算也行），容斥回去即可。

考虑到 $a\leq10^9$，我们需要把所有 $a$ 的因数取出来取一个并集，在并集上做容斥。总复杂度 $O(n\sqrt{a_i}+nd(a_i)\omega(a_i))$。根据[这张表](https://cdn.luogu.com.cn/upload/image_hosting/j4ds5pcn.png)，可以发现是很快的。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
int a[105],cnt;
map<int,int> mp1,mp2;
vector<int> vc1,vc2;
int num[100005];
int C[105][105];
int qp(int a,int b){
	a%=mod;
	int ans=1;
	while(b){
		if(b&1) (ans*=a)%=mod;
		(a*=a)%=mod;
		b>>=1;
	}
	return ans;
}
signed main(){
	for(int i=0;i<=100;i++) C[i][0]=1;
	for(int i=1;i<=100;i++) for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%(mod-1);
	int x,n; cin>>x>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		a[i]++;
		for(int j=1;j*j<=a[i];j++){
			if(a[i]%j==0){
				if(!mp1[j]) vc1.push_back(j),mp1[j]=1;
				if(!mp1[a[i]/j]) vc1.push_back(a[i]/j),mp1[a[i]/j]=1;
			}
		}
		int t=a[i];
		for(int j=2;j*j<=t;j++){
			if(t%j==0){
				if(!mp2[j]) vc2.push_back(j),mp2[j]=1;
				while(t%j==0) t/=j;
			}
		}
		if((t!=1)&&(!mp2[t])) vc2.push_back(t),mp2[t]=1;
	}
	sort(vc1.begin(),vc1.end());
	for(auto v:vc1) mp1[v]=++cnt;
	for(int i=1;i<=n;i++){
		for(int j=1;j*j<=a[i];j++){
			if(a[i]%j==0){
				num[mp1[j]]++;
				if(j*j!=a[i]) num[mp1[a[i]/j]]++;
			}
		}
	}
	for(int i=1;i<=cnt;i++){
		int tmp=0;
		for(int j=1;j<=num[i];j++){
			if(j&1) (tmp+=C[num[i]][j])%=(mod-1);
			else (tmp+=(mod-1)-C[num[i]][j])%=(mod-1);
		}
		num[i]=tmp;
	}
	for(auto v:vc2){
		for(int i=1;i<=cnt;i++){
			int to=mp1[vc1[i-1]*v];
			if(to){
				(num[i]+=(mod-1)-num[to])%=(mod-1);
			}
		}
	}
	int ans=1;
	for(int i=1;i<=cnt;i++){
		(ans*=qp(qp(x,vc1[i-1])-1,num[i]))%=mod;
	}
	cout<<ans*qp(x-1,mod-2)%mod;
	return 0;
}

```
