> 有一个隐藏的整数 $n$（$1\le n< 10^8$），保证 $10\not\mid n$。
>
> 你可以进行如下询问：选择一个整数 $x(1\le x\le 10^9)$，你会得到数 $n\cdot x$ 最高位上的数字。
>
> 你要在 $28$ 次询问内找出 $n$。

发现 $28\approx \log n$，考虑二分。

首先考虑询问 $x=1$ 得到 $n$ 的首位 $d$，此时我们希望把 $n$ 压在一个比较小的数据范围，然后用首位的值来判断大小，发现我们无法区分 $n$ 和 $10n$，于是不妨在所有 $n$ 后面补 $0$ 使得 $n\in [d\cdot 10^7,(d+1)\cdot 10^7)$，最后将末尾 $0$ 全部去掉得到真实的 $n$。

考虑如何使用询问判断 $n$ 和 $mid\in [d\cdot 10^7,(d+1)\cdot 10^7)$ 的相对大小：

- 我们找到最小的 $x$ 满足 $mid\cdot x\ge 10^7\cdot 10^9=10^{16}$（选 $10^9$ 卡到 $x$ 的上界），即 $x=\lceil\frac{10^{16}}{mid}\rceil$，发现如果 $n\ge mid$ 那么 $n\cdot x$ 的首位为 $1$（首位不为 $2$ 是因为 $n$ 最多比 $mid$ 大 $10^6$），否则 $n<mid$ 那么 $n\cdot x$ 的首位不为 $1$（根据数据范围不可能有 $n$ 比 $mid$ 小 $10$ 倍得到首位 $1$）。

于是做完了。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;


int Qry(ll x){
	printf("? %lld\n",x),fflush(stdout);
	int res;
	scanf("%d",&res);
	return res;
}

int main(){
	int Num,Mx;
	scanf("%d%d",&Num,&Mx);
	while(Num--){
		int d=Qry(1);
		int l=d*(int)1e7,r=((d+1)*(int)1e7)-1,ans=-1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(Qry(((ll)1e16+mid-1)/mid)==1) ans=mid,l=mid+1;
			else r=mid-1;
		}
		while(!(ans%10)) ans/=10;
		printf("! %d\n",ans),fflush(stdout);
	}
}
```
