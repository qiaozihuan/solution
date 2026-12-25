~~谨以此文，纪念笔者赛场险些切紫的壮举。~~

不难看出，构造 $c_i=a_i\oplus a_{i-1}$，之后不难手玩看出若 $a_i=a_{i-1}\oplus a_i\oplus a_{i+1}$，则 $c_i=a_i\oplus a_{i+1}$ 又 $c_{i+1}=a_i\oplus a_{i-1}$，故结果就是交换 $c_i$ 和 $c_{i+1}$。

至此，问题转换成了可以任意重排 $c_1$ 以外的数，来保证单调不递减。不难想到二进制位从高到低考虑，最高位最多只能出现一次，因为第二次出现一定会因为异或而变小。

由此性质我们继续扩张，**最高位为该二进制位**的数的出现次数是由**最高位更高且该位出现过**的数的数量决定的，因为该位初始为 $0$，每经过一次这种数便会变成 $1$，就可以继续安排一个。

目前唯一的问题是 $a_0$ 的值无法考虑，但已经可以通过此算法加打表获得[五十五分](https://www.luogu.com.cn/record/257116900)。

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long N=1e6+5,P=1e9+7;long long t,n,m,a[N],c[N],d[N],flag=0;
bool cmp(long long x,long long y){return x>y;}
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>t;while(t--){
		cin>>n;for(int i=1;i<=n;i++) cin>>a[i],c[i]=a[i]^a[i-1];sort(c+2,c+n+1,cmp);flag=(a[1]<=a[n]);
		if(n==3){cout<<((a[1]<=a[2]&&a[2]<=a[3])||(a[1]<=(a[1]^a[2]^a[3])&&(a[1]^a[2]^a[3])<=a[3])?"YES\n":"NO\n");continue;}
		for(int i=0;i<60;i++) d[i]=1;int tot=2;
		for(int i=59;i>=0;i--){
			int num=0;
			while(tot<=n&&((c[tot]>>i)&1)){for(int j=0;j<i;j++) d[j]+=((c[tot]>>j)&1);tot++,num++;}
			flag&=(num<=d[i]);
		}
		cout<<(flag?"YES\n":"NO\n");
	}
	return 0;
}
```

我们继续思考，对于 $a_1$ 无非就是它出现过的每一位**最初的可允许出现次数**为 $0$ 即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long N=1e6+5;long long t,n,m,a[N],c[N],d[N],flag=0;
bool cmp(long long x,long long y){return x>y;}
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>t;while(t--){
		cin>>n;for(int i=1;i<=n;i++) cin>>a[i],c[i]=a[i]^a[i-1];sort(c+2,c+n+1,cmp),flag=(a[n]>=a[1]);
		for(int i=0;i<60;i++) d[i]=1;int tot=2;
		while(a[1]) d[int(log2((a[1]&(-a[1]))))]=0,a[1]-=(a[1]&(-a[1]));
		for(int i=59,num=0;i>=0;i--,num=0){
			while(tot<=n&&((c[tot]>>i)&1)){for(int j=0;j<i;j++) d[j]+=((c[tot]>>j)&1);tot++,num++;}
			flag&=(num<=d[i]);
		}
		cout<<(flag?"YES\n":"NO\n");
	}
	return 0;
}
```
