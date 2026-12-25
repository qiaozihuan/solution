### 题目描述
有一个栈，从 $1$ 到 $n$，每次要弹出数 $i$ 前的所有数，然后在把除数 $i$ 外的所有数重排压入栈内，求最少出栈次数。
### 解题思路
首先容易发现假如一个数后面有比他小的数，那么它重排后就能一次出来，所以只有在一个数是后缀最小值的时候才会将前面的大于它的数的个数加进答案里。答案就是**所有后缀最小值前面大于它的数的个数**加**当前数的数量**。

考虑容斥一下，将**所有后缀最小值前面大于它的数的个数**拆为**所有后缀最小值大于它的数的个数**减去**所有后缀最小值后面大于它的数的个数**。由于是后缀最小值，所以答案就是 $n+\sum i-a_i$。

考虑一个数在什么时候是后缀最小值，从**它前面比他大的数被删除的时间的最大值**开始，到**这个数被删除**期间都是后缀最大值，拿个树状数组随便维护一下即可。（要注意一个数还不是后缀最大值就被删了的情况）

然后扫一遍时间，简单维护一下答案就行了。

一共用了 $5$ 个树状数组，时间复杂度 $O(n\log_2n)$。
### 代码实现
:::success[$\texttt{code}$]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=2e5+10;
vector<ll> ins[N],del[N],d[N];
ll a[N],t[N];
ll n,q,ans;
struct BIT
{
	ll t[N]; bool op;//0:add 1:max
	void add(ll x,ll y)
	{
		while(x<=n) t[x]=op?max(t[x],y):t[x]+y,x+=x&(-x);
	}
	ll ask(ll x)
	{
		ll ans=0;
		while(x) ans=op?max(ans,t[x]):ans+t[x],x-=x&(-x);
		return ans; 
	}
	void clear()
	{
		for(int i=1;i<=n;i++) t[i]=0;
	}
}t1,t2,t3,t4,t5;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i],t[i]=q+1;
	ll x; t1.op=1;
	for(int i=1;i<=q;i++) cin>>x,t[x]=i;
	for(int i=n;i>=1;i--)
	{
		x=t1.ask(a[i]);
		if(x>t[i]) d[t[i]].push_back(i);
		else ins[x].push_back(i),del[t[i]].push_back(i);
		t1.add(a[i],t[i]);
	}
	for(int i=1;i<=n;i++) t2.add(i,1),t3.add(i,1);
	for(int i=0;i<=q;i++)
	{
		for(auto v:ins[i])
		{
			ans+=t2.ask(v)-t3.ask(a[v]);
			t4.add(v,1),t5.add(a[v],1);
		}
		for(auto v:del[i])
		{
			ans-=t2.ask(v)-t3.ask(a[v]);
			ans-=t4.ask(n)-t4.ask(v)-t5.ask(n)+t5.ask(a[v]);
			t2.add(v,-1),t3.add(a[v],-1),t4.add(v,-1),t5.add(a[v],-1);
		}
		for(auto v:d[i])
		{
			ans-=t4.ask(n)-t4.ask(v)-t5.ask(n)+t5.ask(a[v]);
			t2.add(v,-1),t3.add(a[v],-1);
		}
		cout<<n-i+ans<<" ";
	}
	return 0;
}
```
:::
