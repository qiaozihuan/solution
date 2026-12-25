## 前言

模拟赛考了这道题，然后读错题了/ll

## 思路

将 $c_i$ 乘二，传输器 $i$ 将会把位置 $x$ 传送到 $c_i-x$。

显然，两个人分别选传送器 $p,q$，则 $A-B$ 会变为 $(c_p-A)-(c_q-B)=(c_p-c_q)-(A-B)$，而最后的两人见面则需要满足 $A-B=0$。

发现选择的序列为 $(p,q),(q,p),(p,q),\dots$ 或者 $(q,p),(p,q),(q,p),\dots$。此时可以做到将初始的 $A-B$ 变为 $k(c_q-c_p)\pm(A-B)$。

那么这就是一个不定方程的形式了，可以写为：

$$
\sum_{i=1}^{n}\sum_{j=i+1}^{n} |c_i-c_j|x_{i,j}=|A-B|
$$

根据裴蜀定理，这个方程有整数解当且仅当 $\gcd(|c_i-c_j|)$ 是 $|A-B|$ 的因数。

所以我们可以考虑二分答案 $x$，计算所有满足 $|f_i-f_j|\le x$ 的 $|c_i-c_j|$ 的最大公因数。但是时间复杂度非常劣。

注意到 $\gcd(|c_i-c_j|,|c_j-c_k|,|c_i-c_k|)=\gcd(|c_i-c_j|,|c_j-c_k|)$，所以我们可以将上面的式子化为：将传送器按照 $f$ 的顺序排序，对于所有满足 $|f_i-f_{i-1}|\le x$ 的 $\gcd(|c_i-c_{i-1}|)$。

此时这个问题就十分简单了。

首先将传送器按照 $f$ 的顺序排序。考虑扫描线，按 $|f_i-f_{i-1}|$ 从小到大的顺序，以传送器编号建立主席树。

查询时二分，然后传送器的 $f_i$ 在区间 $[L,R]$ 内的限制可以转化为 $i$ 在某个区间内（需要满足 $f_{i-1}\ge L,f_i\le R$）。

由于线段树单点修改，区间查询 $\gcd$ 的时间复杂度是 $O(n\log V)$ 的，其中 $V$ 是值域，所以总时间复杂度为 $O(n\log n\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e4+5,V = 1e9,inf = 2e9;
int n,q,id[N];
int b[N],cnt;
pair<int,int> a[N];
inline bool cmp(int x,int y){return a[x].first-a[x-1].first<a[y].first-a[y-1].first;}
struct node{
	int g,ls,rs;
}t[N<<5];
int rt[N],tot;
void change(int &k,int l,int r,int x,int v)
{
	t[++tot] = t[k],k = tot;
	t[k].g = __gcd(t[k].g,v);
	if(l==r) return;
	int mid = (l+r)/2;
	if(mid>=x) change(t[k].ls,l,mid,x,v);
	else change(t[k].rs,mid+1,r,x,v);
}
int ask(int &k,int l,int r,int x,int y)
{
	if(l>y||r<x) return 0;
	if(l>=x&&r<=y) return t[k].g;
	int mid = (l+r)/2;
	return __gcd(ask(t[k].ls,l,mid,x,y),ask(t[k].rs,mid+1,r,x,y));
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i = 1;i<=n;i++)
		cin>>a[i].second,a[i].second*=2,id[i] = i+1;
	for(int i = 1;i<=n;i++)
		cin>>a[i].first;
	sort(a+1,a+n+1);
	sort(id+1,id+n,cmp);
	b[0] = -1;
	for(int i = 1;i<n;i++)
	{
		if(a[id[i]].first-a[id[i]-1].first!=b[cnt])
		{
			b[++cnt] = a[id[i]].first-a[id[i]-1].first;
			rt[cnt] = rt[cnt-1];
		}
		change(rt[cnt],1,n,id[i],abs(a[id[i]].second-a[id[i]-1].second));
	}
	while(q--)
	{
		int x,y,L,R;
		cin>>x>>y>>L>>R;
		L = lower_bound(a+1,a+n+1,make_pair(L,-inf))-a+1;
		R = lower_bound(a+1,a+n+1,make_pair(R+1,-inf))-a-1;
		x = abs(x-y);
		int l = 1,r = cnt,res = 0;
		while(l<=r)
		{
			int mid = (l+r)/2;
			int w = ask(rt[mid],1,n,L,R);
			if(w!=0&&x%w==0) res = mid,r = mid-1;
			else l = mid+1;
		}
		cout<<b[res]<<' ';
	}
	return 0;
}
```
