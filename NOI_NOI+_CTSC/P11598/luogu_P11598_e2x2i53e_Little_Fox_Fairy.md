首先你可以轻易地写出转移方程 $f_i (x) = \min\limits_{y \in [x-H,x+H]} f_{i-1} (y) + |a_i - x| $。

考虑 slope trick 优化，把这个转移看作两步。

第一步：$g(x) = \min\limits_{y \in [x-H,x+H]} f_{i-1} (y) $ ，第二步：$f(x) = g(x) + |a_i - x| $。

第二步简单的，直接两个堆分别维护斜率为 $-1,1$ 时的断点即可。

考虑第一步怎么做。

观察一下你维护的堆在经历长度为 $2H$ 的滑动窗口后会变成什么样。

如果左边时滑动窗口的右端点没有碰到最小值，那么最小值一定是最右端点，即 $g(x) = f(x+H)$。

只要滑动窗口与最小值区间有交，那么就一定取得到最小值，即最小值区间向左右两边分别扩张 $H$。

如果右边时滑动窗口的左端点已经超过最小值，那么最小值一定时最左端点，即 $g(x) = f(x-H)$。

合起来：

$$

g(x)=
\begin{cases}
f(x+H),&x<L-H,\\
c,&L-H\le x\le R+H,\\
f(x-H),&x>R+H.
\end{cases}

$$

那么整个函数即是，左半边向左平移了 $H$ 格，右半边向右平移了 $H$ 格，直接打 tag 做即可。

时间复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define pb push_back
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for (int i=(a);i<=(b);i++)
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
const int N=3e5+10;

int n,m,a[N];
string s;
vector<int> e[N];
struct Slope_Trick {
	priority_queue<int> ql;
	priority_queue<int,vector<int>,greater<int> > qr;
	int addL,addR,minval;
	inline int topl() {
		return ql.top()+addL;
	}
	inline int topr() {
		return qr.top()+addR;
	}
	inline void pushl(int x) {
		ql.push(x-addL);
		return ;
	}
	inline void pushr(int x) {
		qr.push(x-addR);
		return ;
	}
	inline void maintain() {
		while (!ql.empty() and !qr.empty() and topl()>topr()) {
			int x=topl(),y=topr();ql.pop(),qr.pop();
			minval+=x-y;
			pushl(y),pushr(x);
		}
		return ;
	}
	inline void addl(int x) {
		pushl(x);
		maintain();
		return ;
	}
	inline void addr(int x) {
		pushr(x);
		maintain();
		return ;
	}
	inline void add(int x) {
		addl(x),addr(x);
		return ;
	}
	inline void upd(int H) {
		addL-=H,addR+=H;
		return ;
	}
}q;
signed main() {
	cin>>n>>m;
	rep(i,1,n) {
		cin>>a[i];
		q.upd(m),q.add(a[i]);
	}
	cout<<q.minval<<endl;
	return (0-0);
} 
```
