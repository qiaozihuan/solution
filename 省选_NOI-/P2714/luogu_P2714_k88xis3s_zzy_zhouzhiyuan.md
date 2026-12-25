####   题目大意：
有 $n$ 个正整数 $a_i$，你要统计有多少个四元组满足 $\gcd(a_i,a_j,a_k,a_l)=1$。

####   思路分析：
直接枚举四元组显然会超时。

所以我们可以考虑将每个数分解质因数，用 $f$ 数组统计。然后让 $ans$ 加上 $\sum_{i=1}^{10000}C_{f_i}^4$。
根据容斥原理，答案就是 $C_n^4-ans$。

#### 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=10000;
int n,s,t;
int a[10005],f[10005],ff[10005];
int c(int n){
	return (n-3)*(n-2)*(n-1)*n/24;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	while(cin>>n){
	    s=c(n);
    	for(int i=1;i<=n;i++)cin>>a[i];
    	for(int i=1;i<=n;i++){
    		for(int j=1;j*j<=a[i];j++){
    			if(a[i]%j==0){
    				f[j]++;
    				if(j*j!=a[i])f[a[i]/j]++;
    			}
    		}
    	}
    	for(int i=N;i>=2;i--){
    		if(f[i]>=4){
    			ff[i]=c(f[i]);
    			for(int j=i*2;j<=N;j+=i)ff[i]-=ff[j];
    		}
    	}
    	for(int i=2;i<=N;i++)s-=ff[i],f[i]=0,ff[i]=0;
    	cout<<s<<"\n";
	}
}
```
