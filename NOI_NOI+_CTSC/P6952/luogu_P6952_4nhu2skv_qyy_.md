### [P6952 [NEERC 2017] Archery Tournament](https://www.luogu.com.cn/problem/P6952)

双老哥做法。

#### solution

naive 的想法是每次查询找在 $x$ 坐标上离射击点最近的两个（分别在它左边和右边）目标然后判断。这显然是错的，因为离得更远但是半径更大的目标也可以被击中。

对于任意两个目标 $(a_0,r_0),(a_1,r_1)$（钦定 $r_0\le r_1$），推一下“没有两个目标同时存在相交（但它们可能接触）”的必要条件：
$$
\begin{align*}
&\sqrt{(a_0-a_1)^2+(r_0-r_1)^2}\ge (r0+r1)^2\\
\Rightarrow \quad &|{a_1-a_0}|\ge 2\sqrt{r_0r_1}\\
\Rightarrow \quad &|{a_1-a_0}|\ge 2r_0
\end{align*}
$$
放缩一下一次射击 $(x,y)$ 能击中两个目标（这里只是假设实际上并不可能出现）的必要条件：
$$
|{x-a_0}|<2r_0 \land |{x-a_1}|<r_1
$$
运用一下注意力，发现当 $2r_0\ge r_1$ 时，这三个条件就不能同时成立了。~~这不是废话吗？~~

当 $a_0,a_1$ 都在 $x$ 的右侧（左侧同理）时，根据前面的结论，不可能存在 $|{x-\min(a_0,a_1)}|<2r_0$ 的情况（可以推出  $|{x-\max(a_0,a_1)}|<2r_0$），也就是说，对于一堆满足 $2r_0\ge r_1$ 的目标，做原来的贪心就对了。

接下来就好办了，将所有点按照 $[2^k,2^{k+1})$ 分组，组内任两个数都满足 $2r_0\ge r_1$。

对于每一组用 set 维护即可。修改 $O(\log n)$ 的，查询是 $O(\log V \log n)$ 的。总复杂度 $O(n\log V \log n)$。

#### code

~~也许可以胜在好写（吗）。~~

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
#define fi first
#define se second
#define mkp make_pair
const int maxn=200002,maxl=30;
int n;
int y[maxn];
set <pii> lhs[maxl];
inline ll pf(int x){return (ll)x*x;}
inline ll dis(int x,int y,int x_,int y_){return pf(x-x_)+pf(y-y_);}
void Solve(){
	cin>>n;
	for(int i=1,op,x;i<=n;i++){
		cin>>op>>x>>y[i];
		if(op==1) lhs[__lg(y[i])].emplace(x,i);
		else{
			int j;
			for(j=0;j<maxl;j++){
				auto it=lhs[j].lower_bound(mkp(x,0));
				if(it!=lhs[j].end()&&dis(x,y[i],it->fi,y[it->se])<pf(y[it->se])){cout<<(it->se)<<'\n',lhs[j].erase(it);break;}
				else if(it!=lhs[j].begin()&&(--it,1121)&&dis(x,y[i],it->fi,y[it->se])<pf(y[it->se])){cout<<(it->se)<<'\n',lhs[j].erase(it);break;}
			}
			if(j==maxl) cout<<(-1)<<'\n';
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	Solve();
	return 0;
}
```
