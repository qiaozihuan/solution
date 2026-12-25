## 思路
首先可以发现考虑到第 $i$ 台机器时，钻石数一定时 $2^i$ 的倍数，否则不优。

那么设计 $f_{i,j}$ 表示考虑前 $i$ 台机器，钻石数为 $j\times2^i$ 时的最优方案，转移是简单的：

$$f_{i,j}=\min_{k=1}^{k<=j}f_{i-1,2\times k}+a_i\times(j-k)+b_i\times\frac{(j-k)\times(j-k-1)}{2}$$

考虑一下 $j$ 的范围：

$$\frac{j\times(j+1)}{2}\le a_n$$
$$j\le\sqrt {2\times a_n}$$

那么直接实现朴素 dp 是 $O(na_n)$ 的，斜率优化即可优化到 $O(n\sqrt {a_n})$，斜率优化的实现是板的，这里就不讲了，可以自己推一下。

多维的斜率优化可以用滚动数组 $f,g$ 实现，写起来会很方便，可以看代码实现。

最后注意转移的边界问题，这题的转移是 $2k$ 转移到 $j$，单调队列入队时要判断一下。

目前最优解，[提交记录](https://www.luogu.com.cn/record/242098592)。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e4+10;
int n,a[N],b[N],lim;
int f[N],g[N];
int q[N],ql,qr;
double k(int o,int j,int k){
	return 1.0*(g[k]-g[j]-(k-j)*a[o]+(k*(k+1)-j*(j+1))/2*b[o])/(k-j);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	lim=(int)sqrtl(2.0*a[n]);
	for(int i=1;i<=lim;i++) f[i]=a[1]*i+b[1]*i*(i-1)/2;
	for(int o=2;o<=n;o++){
		for(int i=1,j;2*i<=lim;i++) g[i]=f[2*i];
		q[ql=qr=1]=g[0]=0;
		for(int i=1,j;i<=lim;i++){
			while(ql<qr && k(o,q[qr-1],q[qr])>=k(o,q[qr],i)) --qr;
			if(2*i<=lim) q[++qr]=i;
			while(ql<qr && k(o,q[ql],q[ql+1])<=i*b[o]) ++ql;
			j=q[ql];
			f[i]=g[j]+(i-j)*a[o]+(i-j)*(i-j-1)/2*b[o];
		}
	}
	cout<<f[1];
	return 0;
}

```
