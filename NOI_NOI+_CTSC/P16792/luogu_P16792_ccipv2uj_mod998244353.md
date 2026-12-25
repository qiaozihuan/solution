首先想到求 $sg$ 函数，然后考虑如何预处理出所需的所有值。

有 $sg(p)=0,p$ 为质数，因为质数先手必败。

想到计算 sg 函数需要计算 $\operatorname{mex}$，可以想到使用 bitset 维护。

具体来讲，考虑从小到大枚举 $i$ 计算 $sg(i)=\operatorname{mex}\{sg(y)\vert 1\leq y<i,\gcd(i,y)>1\}$。

$\gcd(i,y)>1$ 即存在质数 $p$ 使得 $p\vert i$ 和 $ p\vert y$，考虑用 bitset 对每个质数 $p$ 维护 $\{sg(y)\bigg\vert 1\leq y<i,p|y\}$。

计算 $sg(i)$ 的时候，只需要找到 $i$ 的所有质因数 $p$，将对应得 bitset 或起来就是 $\{sg(y)\vert 1\leq y<i,\gcd(i,y)>1\}$。

但这还不够， 这个集合的最大值太大了。所以利用上述算法打表观察一下，发现 $sg(2n)=n-1$。

这很好理解，当 $x=2n$ 时可以使剩余的石子数为 $2,4,\cdots ,2n-4,2n-2$。另外，通过 assert 验证发现 $sg(2n+1)<n$，意味着奇数的 $sg$ 函数不会有影响。

所以偶数的 $sg$ 函数可以直接计算，然后发现奇数的 $sg$ 最大值为 $75000$，所以开 $\lceil\dfrac{75000}{64}\rceil=1172$ 大小的 bitset 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const ull inf=~0llu;
const int MAXN=300005,N=1172;
bool np[MAXN];
int prime[MAXN],d[MAXN],sg[MAXN],pcnt;
ull tmp[N],a[26000][N];
void solve() {
	int ans=0,n,x;
	cin>>n;
	while(n--) cin>>x,ans^=sg[x];
	cout<<(ans?"Yes":"No")<<endl;
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	//int mx=0;
	for(int i=2; i<MAXN; ++i) {
		if(!np[i]) prime[++pcnt]=i,d[i]=pcnt;
		for(int j=1; j<=pcnt&&i*prime[j]<MAXN; ++j) {
			np[i*prime[j]]=true;
			d[i*prime[j]]=j;
			if(i%prime[j]==0)break;
		}
		if(i%2==0) sg[i]=i/2-1;
		else if(np[i]) {
			memset(tmp,0,sizeof(tmp));
			for(int y=i,lst=-1; y>1; y/=prime[d[y]])
				if(lst!=d[y]) {
					lst=d[y];
					for(int k=0; k<N; ++k)
						tmp[k]|=a[d[y]][k];
				}
			bool ff=false;
			for(int k=0; !ff&&k<N; ++k)
				if(tmp[k]!=inf)
					for(int l=0; l<64; ++l)
						if((~tmp[k]>>l)&1) {
							sg[i]=k<<6|l;
							ff=true;
							break;
						}
			//assert(ff);
			//mx=max(mx,sg[i]);
		}
		if(sg[i]<(N<<6))
			for(int y=i,lst=-1; y>1; y/=prime[d[y]])
				if(lst!=d[y]) {
					lst=d[y];
					a[d[y]][sg[i]>>6]|=1llu<<(sg[i]&63);
				}
	}
	//cout<<mx<<endl;
	int t;
	cin>>t;
	while(t--)solve();
	return 0;
}
```
