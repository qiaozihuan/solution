补题。  
定义 $l_i$ 为 $i$ 左侧第一个满足 $A_j<A_i$ 的 $j$，$r_i$ 为 $i$ 右侧第一个满足 $A_j<A_i$ 的 $j$（默认 $A_0=A_{n+1}=0$），显然有 $(i-l_i)\times(r_i-i)=B_i$。  
并且 $l_1=0$，所以我们可以得到 $r_1=B_1$，并且 $\forall 1<i<r_1$ 有 $a_i>a_1,a_i>a_{r_1}$。而且 $a_{r_1}$ 为 $[1,r_1]$ 前缀最小值，所以 $l_{r_1}=0$，$r_{r_1}$ 就也可求了。然后便可以一直递推下去。记推出 $l,r$ 的点为 $p_1,p_2,p_3...p_k$，他们将序列分裂成了 $k$ 个区间。这个时候就可以看出用分治，对每个区间再做一遍这种操作。  
考虑赋值：对每个区间记一个值 $x$，对于 $a_{p_i}$ 赋值为 $x+k-i$，$x$ 最初为 $1$。分裂时把分裂出的区间的左右端点的值 $+1$ 赋给新区间。  
于是做完了。注意区间若有重复的数 $x$ 最开始要 $-1$。  
```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define mpi make_pair
#define fi first
#define se second
#define lb(x) (x&-x)
using namespace std;
const double eps=1e-6;
const int maxn=5e6+10;
const int maxm=1e6+10;
const int INF=1e18;
const int mod=998244353;
int n,b[maxn],a[maxn];
struct node{int l,r,x;};
queue <node> q;
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n;
	for (int i=1;i<=n;i++) cin >> b[i];
	q.push({1,n,1});
	while (!q.empty())
	{
		int l=q.front().l,r=q.front().r,x=q.front().x;
		q.pop();
		if (r<l) continue;
		vector <int> p;
		int now=l;
		while (now<=r)
		{
			p.push_back(now);
			if ((now-l+1)*(r-now+1)<=b[now]) break;
			now=b[now]/(now-l+1)+now;
		}
		x-=(p.back()-l+1)*(r-p.back()+1)<b[p.back()];
		p.push_back(r+1);
		for (int i=p.size()-2;i>=0;i--) a[p[i]]=x++,q.push({p[i]+1,p[i+1]-1,x});
	}
	for (int i=1;i<=n;i++) cout << a[i] << " ";
	return 0;
}
```
