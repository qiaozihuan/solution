# Solution

这个问题转化到阶梯博弈真的很简单吗……

容易发现，空格的数量不变。假设从左往右第 $i$ 个空格的左边恰有连续 $f_i$ 个棋子。

一次移动，相当于选定一个 $i$ 和 $0 < x \le f_i$，并且 $f_i \leftarrow f_i-x$，$f_{i-1} \leftarrow f_{i-1}+x$。

如果 $f_1 \neq 0$，那么先手必胜，而且必须移动这 $f_1$ 个棋子中的一个。

当 $f_1 = 0$ 的时候，二者会选择**避免让 $f_1 \neq 0$**。这相当于对 $(f_3,f_4,\cdots)$ 做阶梯 $\rm Nim$。

因此我们知道了先手必胜的条件是 $f_3 \oplus f_5 \oplus \cdots \neq 0$ 或 $f_1 \neq 0$。先手必输的条件是 $f_3 \oplus f_5 \oplus \cdots = 0$ 且 $f_1 = 0$。

直接模拟即可。由于 $m$ 很大，但是 $f$ 绝大多数都是 $0$，所以可以只维护非零位置。移动任何一个棋子只会改变 $O(1)$ 个 $f$，因此容易判断。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int m,n,a[MAXN],pre[MAXN];
map<int,int> f;
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>m>>n;
	ffor(i,1,n) cin>>a[i];
	sort(a+1,a+n+1);
	ffor(i,1,n) {
		if(a[i-1]==a[i]-1) pre[i]=pre[i-1]+1;
		else pre[i]=1;	
	}
	vector<int> pos;
	ffor(i,1,n) if(a[i+1]!=a[i]+1||i==n) f[m-a[i]-(n-i)]=pre[i],pos.push_back(m-a[i]-(n-i));
	if(f[1]) return cout<<f[1],0;
	int x=0,ans=0;
	for(auto pr:f) if(pr.first%2==1&&pr.first!=1) x^=pr.second;
	for(auto id:pos) if(id!=2) {
		int v=f[id];
		ffor(j,1,v) {
			int xx=x;
			if(id&1) xx^=v^(v-j);
			else xx^=f[id-1]^(f[id-1]+j);
			if(!xx) ans++;
		}
	}
	cout<<ans;
	return 0;
}
```
