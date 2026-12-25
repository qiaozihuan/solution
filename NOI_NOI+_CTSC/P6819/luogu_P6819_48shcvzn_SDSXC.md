$O(\log^3 ans)$ 也太菜了，来点 $O(\log k)$ 的做法。

结论其他题解都有介绍，不赘述。

对每个 $i$ 预处理 $f_{i,j}$ 表示 $1\sim 2^i-1$ 中 SG 值为 $j$ 的有多少个，询问的时候从高位向低位填，可以做到预处理 $O(\log^2 ans)$，询问 $O(\log ans)$。

容易注意到 $f_{i,j}$ 的值非常有规律，具体地，对每个 $i$ 的所有可能的 $j$ 的取值，存在 $x$ 使得，$f_{i,j}=x-[j=0]$，这一点可以归纳证明。简单推一推容易发现其通项，于是可以去掉预处理。同时从这里也容易看出来 $\log ans$ 与 $\log k$ 同阶，大约是 $\log k+\log \log k+O(1)$。总复杂度 $O(\log ans)=O(\log k)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int main(){
	ll k;cin>>k;ll ans=0;int sum=0;
	for(int i=35;~i;--i){
		ll x=0;
		if(i==1)x=(sum==0);
		if(i>=2&&sum<(1<<(__lg(i-1)+1)))x=(1ll<<(i-__lg(i-1)-1))-(!sum);
		int t=(i?i^(i-1):0);
		if(sum==t)++x;
		if(k>x){
			k-=x;ans+=1ll<<i;
			sum^=t;
		}
	}
	cout<<ans+1<<"\n";return 0;
}
```
