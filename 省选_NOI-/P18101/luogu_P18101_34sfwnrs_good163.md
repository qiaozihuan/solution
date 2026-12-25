先考虑如果只是指定一个区间 $[l,r]$ 怎么做。考虑从 $r$ 到 $l$ 枚举，若 $op_i=0$ 且 $x_i>\max\limits_{i<j\le r,op_j=0} x_j$ 或 $op_i=1$ 且 $x_i<\min\limits_{i<j\le r,op_j=1} x_j$ 则该颜色一定被保留。当 $\max\limits_{i<j\le r,op_j=0} x_i +1 \ge \min\limits_{i<j\le r,op_j=1} x_i$ 则停止遍历。时间复杂度为 $O(m)$。

但我们现在给出了 $q$ 个询问，那我们应该怎么做？首先我们先处理出 $[l,r]$ 中下标最大且满足 $\max\limits_{i<j\le r,op_j=0} x_i +1 \ge \min\limits_{i<j\le r,op_j=1} x_i$ 的下标值 $t$，那我们需要找出区间 $[t,r]$ 中的严格后缀最大值和严格后缀最小值的个数。我们可以利用单调栈维护后缀最大值和后缀最小值，然后找到第一个大于等于或小于等于 $x_id$ 的下标 $nex_{id}$，则 $id$ 的影响范围为 $r \in [1,nex_{id}-1]$。然后做一个扫描线即可。

code：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e5;
int n,m,q,l,r;
int tr[N+5],tr2[N+5],po[N+5],f[20][N+5],f2[20][N+5],op[N+5],x[N+5],nex[N+5],ans[N+5];
stack<int>s;
vector<pair<int,int>>e[N+5],qu[N+5];
int lowbit(int n)
{
	return n&(-n);
}
void update(int x)
{
	for(int i=x;i<=m;i+=lowbit(i)) tr[i]++;
}
int query(int x)
{
	int ans=0;
	for(int i=x;i;i-=lowbit(i)) ans+=tr[i];
	return ans;
}
void update2(int x)
{
	for(int i=x;i<=m;i+=lowbit(i)) tr2[i]++;
}
int query2(int x)
{
	int ans=0;
	for(int i=x;i;i-=lowbit(i)) ans+=tr2[i];
	return ans;
}
int query_ST(int l,int r)
{
	int k=po[r-l+1];
	return max(f[k][l],f[k][r-(1<<k)+1]);
}
int query2_ST(int l,int r)
{
	int k=po[r-l+1];
	return min(f2[k][l],f2[k][r-(1<<k)+1]);
}
void solve()
{
	cin>>n>>m>>q;po[1]=0;
	for(int i=2;i<=m;i++) po[i]=po[i>>1]+1;
	for(int i=1;i<=m;i++)
	{
		cin>>op[i]>>x[i];
		if(!op[i]) f[0][i]=x[i],f2[0][i]=n+1;
		else f[0][i]=0,f2[0][i]=x[i];
	}
	for(int i=1;i<=po[m];i++)
		for(int j=1;j<=m-(1<<i)+1;j++)
			f[i][j]=max(f[i-1][j],f[i-1][j+(1<<i-1)]),f2[i][j]=min(f2[i-1][j],f2[i-1][j+(1<<i-1)]); 
	for(int i=m;i>=1;i--)
	{
		if(op[i]) continue;
		while(!s.empty()&&x[i]>x[s.top()]) s.pop();
		nex[i]=(s.empty()?m+1:s.top());
		s.push(i);
	}
	while(!s.empty()) s.pop();
	for(int i=m;i>=1;i--)
	{
		if(!op[i]) continue;
		while(!s.empty()&&x[i]<x[s.top()]) s.pop();
		nex[i]=(s.empty()?m+1:s.top());
		s.push(i); 
	}
	for(int i=1;i<=m;i++) e[nex[i]].push_back({i,op[i]});
	for(int i=1;i<=q;i++)
	{
		cin>>l>>r;
		int x=l+1,y=r,to=l;
		while(x<=y)
		{
			int mid=(x+y)>>1;
			if(query_ST(mid,r)+1>=query2_ST(mid,r)) to=mid,x=mid+1;
			else y=mid-1;
		}
		qu[r].push_back({to,i});
	}
	for(auto now:e[m+1])
	{
		if(!now.second) update(now.first);
		else update2(now.first);
	}
	for(int i=m;i>=1;i--)
	{
		for(auto now:qu[i])
		{
			int j=now.first,id=now.second;
			ans[id]=query(i)-query(j-1)+query2(i)-query2(j-1);
		}
		for(auto now:e[i])
		{
			if(!now.second) update(now.first);
			else update2(now.first);
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n'; 
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
    int _=1;//cin>>_;
    while(_--) solve();
	return 0;
}
```
