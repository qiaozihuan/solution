将 $n$ 看成乘上 $10^k$ 后值域在 $[10^7,10^8)$ 的数，最后再连除 $10$ 直至最末位不是 $0$。

先询问 $1$ 得知最高位 $d$，将 $n$ 的范围限制在 $[d\times10^7,(d+1)\times10^7)$。

每次二分一个 $mid$ 询问 $\lceil\frac{10^{16}}{mid+1}\rceil$。由于我们 $n$ 的最小与最大的差值一定不到 $2$ 倍，故肯定会有 $(mid,r]$ 的最高位为 $1$，$[l,mid]$ 的最高位不为 $1$。

总次数是 $1+\lceil\log_2{10^7}\rceil=25$ 次。

代码：

```cpp
inline int ask(int x){cout<<"? "<<x<<endl;int d;cin>>d;return d;}
inline bool check(int x){return ask(10000000000000000ll/x+(10000000000000000ll%x!=0))==1;}
inline void solve(){
	int d=ask(1);
	long long l=d*10000000,r=(d+1)*10000000-1;
	while(l<r){
		int mid=(l+r)>>1;
		if(check(mid+1))l=mid+1;
		else r=mid;
	}
	while(l%10==0)l/=10;
	cout<<"! "<<l<<endl;
}
```
