警示后人：$m$ 不一定是质数。

随机化人类智慧题。

算法一：猜测 $m$ 应该很小，直接枚举加卡时，能拿 45 分。实际上把 $m$ 当质数能拿 84 分。

令 $m=2$，观察到 $n$ 个数中一定有一半以上对于 2 同余，所以答案的 $k$ 一定大于等于 $\left\lceil\dfrac{n}{2}\right\rceil$。

假设存在 $m>2$,既然有很多数都对于 m 同余，那么我们随机一个数，它在这些数之间的概率一定大于 $\dfrac{1}{2}$。随机个 k 次即可保证正确率为 $\dfrac{2^k-1}{2^k}$。

具体，设我们每次随机的数为 $a_{p0}$,枚举每个 $a_i$,那么 m 就有 $\dfrac{1}{2}$ 的概率为 $\left|a_{p0}-a_i\right|$ 的因数。设 $b_i=\left|a_{p0}-a_i\right|$。我们把所有的 $b_i$ 分解质因数，统计出现次数最多的质因数。然后把所有包含该质因数的 $b_i$ 做一遍 $\gcd$，以找出 $m$ 包含的其他质因数。最后把所有的 $k$ 和 $m$ 合并即可。

有一个细节，分解质因数是根号的，直接预处理所有质因数也不行。考虑存下每个数的最小质因数，就能做到 $O(V+\log n)$ 分解质因数。

复杂度 $O(Tn \log V+V)$，代码中 $T=20$，用时比较极限。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,a[100010],k,m=2,d[10000010];
map<int,int>mp;
void init(){
	d[1]=1;
	for(int i=2;i<=1e7;i++){
		if(!d[i]){
			d[i]=i;
			for(int j=2;i*j<=1e7;j++)d[i*j]=i;
		}
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	init();
	cin>>n;
	random_device rd;
	mt19937 gen(rd());
	uniform_int_distribution<int>dist(1,n);
	int s=0;
	for(int i=1;i<=n;i++)cin>>a[i],s+=a[i]%2;
	k=max(s,n-s);
	for(int T=1;T<=20;T++){
		int p0=dist(gen),z=0;
		map<int,int>pl;
		for(int i=1;i<=n;i++){
			int x=abs(a[i]-a[p0]);
			if(!x)z++;
			while(x>1){
				int t=d[x];
				pl[t]++;
				while(x%t==0)x/=t;
			}
		}
		int mx=0,mx2=0;
		for(auto i:pl)mx=max(mx,i.second);
		for(auto i:pl){
			if(i.second==mx){
				int p=i.first;
				int x=0;
				for(int j=1;j<=n;j++){
					int t=abs(a[j]-a[p0]);
					if(t%p==0)x=__gcd(x,t);
				}
				mx2=max(mx2,x);
			}
		}
		if(mx+z>k)k=mx+z,m=mx2;
		else if(mx+z==k)m=max(m,mx2);
	}
	cout<<k<<" "<<m;
}
```
