神秘做法，不知道为什么对，期待证明。

先判掉 $L=1$。

首先有结论：对于固定的 $k$，所有长为 $2k$ 的区间都满足 $cnt_0<k$ 或者所有区间都满足 $cnt_0>k$。理由是滑动窗口时相邻两个窗口的 $cnt_0$ 最多变化 $1$，如果 $cnt_0<k$ 和 $cnt_0>k$ 都存在那必然会经过一个 $cnt_0=k$ 的地方，矛盾。

更强的结论是 $\forall k\in[L,R]$，$cnt_0$ 和 $k$ 的大小关系都相同。证明与上一个结论类似。

记 $c\times x$ 表示连续的 $x$ 个 $c$，~~钦定~~不妨令 $m\le n$，那么算出最多能填多少个 $0$，再看它是否 $\ge m$ 即可。

考虑 $L=R$，容易想到按照 $0\times (L-1),1\times (L+1),0\times (L-1)\cdots$ 的方式排列，并且这个看起来很优，此时答案是 $\lfloor\frac{n+m}{2L}\rfloor(L-1)+\min((n+m)\bmod 2L),L-1)$。交上去发现是对的。

对于 $L<R$ 的部分，首先可以令 $R\gets \min(R,2L-2)$，理由若 $[L,2L-2]$ 合法，则 $[L,+\infin)$ 合法，证明也是容易的。考虑沿用上面的构造，按照 $0\times (L-1),1\times (R+1),0\times (L-1)\cdots$ 的方式排列，这样答案是 $\lfloor\frac{n+m}{L+R}\rfloor(L-1)+\min((n+m)\bmod (L+R),L-1)$，交上去发现不对。

考虑一个更靠近 $\lfloor\frac{n+m}{2L}\rfloor(L-1)$ 的构造，发现可以按照 $01\times (L-1),11,01\times (L-1),11\cdots$ 构造，这样的缺点是 $(n+m)\bmod (L+R)$ 的部分无法全部填 $0$。此时答案是 $\lfloor\frac{n+m}{2L}\rfloor(L-1)+\min(\lceil\dfrac{(n+m)\bmod 2L}2\rceil,L-1)$，然后跟上一种策略取个 $\max$ 就过了。

实现是容易的。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int t;
ll n,m,l,r;
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>t;
	while(t--){
		cin>>l>>r>>n>>m;
		if(n<m) swap(n,m);
		if(l==1){
			cout<<(n&&m?"No\n":"Yes\n");
			continue;
		}//从结果上来看这个特判也可以省略
		r=min(r,2*l-2);
		ll s=n+m;
		if(s/(l+r)*(l-1)+min(s%(l+r),l-1)<m&&s/(2*l)*(l-1)+min((s%(2*l)+1)/2,l-1)<m) cout<<"No\n";
		else cout<<"Yes\n";
	}	
	return 0;
}
```
