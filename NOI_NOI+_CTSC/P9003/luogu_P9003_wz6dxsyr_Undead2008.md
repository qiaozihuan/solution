令 $b_i=\operatorname{xor}_{j=1}^ia_j$，则操作变为选择满足 $1\le i<j\le n,b_i=1$ 的任意 $i,j$，翻转 $b$ 数组下标在 $[i,j)$ 中的元素。

可以把每个 $b_i=0/1$ 的位置 $i$ 看成偶数/奇数个独立的权值为 $i$ 的游戏，则操作变为选择当前局面中某个权值为 $i$ 的游戏和满足 $1\le i<j\le n$ 的 $j$，删除当前游戏并对于所有 $i<k<j$ 添加一个权值为 $k$ 的游戏。

设权值为 $i$ 的游戏的 SG 函数值为 $c_i$，$c_i$ 可以简单递推。进一步的，打表发现 $c_i=\text{lowbit}(n-i)$，证明可以直接归纳。

于是问题变成了对于区间 $[l,r]$ 求 $\text{lowbit}$ 等于某个值的数的个数，可以简单容斥解决。

```cpp
#include"bits/stdc++.h"
using namespace std;
#define int long long
int T,n,m,A;
void Solve(int &A,int l,int r){
	for(int i=61,K=0,V;i>=0;i--)
		V=((r>>i)^((l-1)>>i))&1,V^=K,A^=(V<<i),K^=V;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(nullptr),cin>>T;
	while(T--){
		cin>>n>>m,A=0;
		for(int i=0,l,r;i<m-1;i+=2)cin>>l>>r,Solve(A,n-r+1,n-l);
		cout<<(A==0?"TIN\n":"NIT\n");
	}
}
```
