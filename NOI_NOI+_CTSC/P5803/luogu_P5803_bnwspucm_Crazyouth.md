## 分析

我们对 $a$ 进行从小到大排序，考虑以下结论：

1. 若 $\exist a_i>i$，则 $i<a_i<n-1$，故 $i$ 后面必然还有一个祖先（即 $p$ 数组中的数），但均不能做到 $p_i<i$，因此无解（若无特殊说明，无解定义为全部输出 `-1`）。
2. 若 $\exist a_i=i$，则 $i$ 必然位于 $1\sim n$ 的路径上：若 $i=n-1$，则后面无可以作为 $p_n$ 的数，故 $p_n=i$；否则后面的数的 $p$ 值必定大于等于 $i$，所以它们不能和前面的 $[1,i)$ 的点连通除非经过 $i$。
3. 由上，$\forall i<\sum[a_j=j]$，输出 `-1`。
4. $\forall i>\sum[a_j\ne a_{j-1}]$，输出 `-1`。
5. 不在上两个范围内的 $i$，按照如下方式构造答案：除 $a_j=j$ 的点外，取出与前面这些 $j$ 不同并且互相也不同的 $i-\sum[a_x=x]$ 个最小的 $a$ 值作为 $p$ 数组，剩余的数里面选最大的 $i$ 个作为边权，这样的构造必定符合题意。

对于结论 $5$ 的构造，用线段树二分做到 $O(n\log n)$ 求出边权和。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int a[200010],n,t[400010],c[400010];
set<int> st;
void upd(int k,int c,int s=1,int t=n,int p=1)
{
	if(s==t)
	{
		::t[p]+=k*c;
		::c[p]+=c;
		return;
	}
	int m=s+t>>1;
	if(k<=m) upd(k,c,s,m,p<<1);
	else upd(k,c,m+1,t,p<<1|1);
	::t[p]=::t[p<<1]+::t[p<<1|1];
	::c[p]=::c[p<<1]+::c[p<<1|1];
}
int qry(int k,int s=1,int t=n,int p=1)
{
	if(k<=0) return 0;
	if(s==t) return k*s;
	int m=s+t>>1;
	if(k<=c[p<<1|1]) return qry(k,m+1,t,p<<1|1);
	return ::t[p<<1|1]+qry(k-c[p<<1|1],s,m,p<<1);
}
signed main()
{
	cin>>n;
	for(int i=1;i<=(n-1<<1);i++) cin>>a[i];
	sort(a+1,a+(n-1<<1)+1);
	int cnt=0,tot=0;
	for(int i=1;i<=(n-1<<1);i++) st.insert(a[i]);
	for(int i=1;i<=(n-1<<1);i++)
	{
		cnt+=(a[i]==i);
		tot+=(a[i]!=a[i-1]);
		if(a[i]>i)
		{
			for(int j=1;j<n;j++) cout<<-1<<' ';
			return 0;
		}
		if(a[i]!=i) upd(a[i],1);
		else st.erase(i);
	}
	if(cnt>tot)
	{
		for(int i=1;i<n;i++) cout<<-1<<' ';
		return 0;
	}
	for(int i=1;i<cnt;i++) cout<<-1<<' ';
	for(int i=cnt;i<=tot;i++)
	{
		cout<<qry(i)<<' ';
		if(i==tot) break;
		upd(*st.begin(),-1);
		st.erase(st.begin());
	}
	for(int i=tot+1;i<n;i++) cout<<-1<<' ';
}
