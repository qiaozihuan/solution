首先，我们不考虑对答案的贡献，如何判定能否匹配？显然我们在 $d_i$ 处画右括号（$1$），$b_i$ 处画左扩号（$-1$），能匹配相当于括号序列合法，这又相当于 $\forall i$，后缀和 $s_i\ge 0$。

我们只需考虑同色对答案的贡献，其余只要保证合法即可。我们自右向左地扫描数轴，遇到左括号即考虑它的匹配。显然，若同色匹配，则一定匹配右侧第一个同色右括号，否则可以调整证明不优，合法的判定条件为 $\min_{l<i\le r}s_i >0$，我们断言，若可以匹配则一定匹配。

证明：若此时不匹配，一定后续有匹配 $[l',r']\cap[l,r]\not=\empty$，若 $\exist l\ge l',r\le r'$，调整显然不劣；若不存在上述情况，取 $l'\le l,r'\le r$ 且 $r'$ 最大，且此时不能再选 $[l,r]$，说明 $(l,r']$ 中某个 $s_i=0$，且 $\forall r'<i\le r,s_i>0$（因为不存在包含，且该时刻合法），我们调整一定合法，且对后续影响更小。

使用线段树维护即可 $O(n\log n)$。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int N=400005,inf=N*5;
vector<int>e[N];
int a[N],b[N],c[N],d[N],p[N],ans,n,V;
namespace SGT{
	int v[N*4],tag[N*4],L[N*4],R[N*4];
	void build(const int l,const int r,const int k=1)
	{
		L[k]=l,R[k]=r;
		if(l<r)
			build(l,l+r>>1,k*2),build(l+r+2>>1,r,k*2+1);
	}
	void ad(const int k,const int d)
	{
		tag[k]+=d,v[k]+=d;
	}
	void pushdown(const int k)
	{
		if(tag[k])
			ad(2*k,tag[k]),ad(2*k+1,tag[k]),tag[k]=0;
	}
	void add(const int l,const int r,const int d,const int k=1)
	{
		if(L[k]>r||R[k]<l)
			return;
		if(L[k]>=l&&R[k]<=r)
			return ad(k,d);
		pushdown(k);
		add(l,r,d,k*2),add(l,r,d,k*2+1);
		v[k]=min(v[2*k],v[2*k+1]);
	}
	int query(const int l,const int r,const int k=1)
	{
		if(L[k]>r||R[k]<l)
			return inf;
		if(L[k]>=l&&R[k]<=r)
			return v[k];
		pushdown(k);
		return min(query(l,r,k*2),query(l,r,k*2+1));
	}
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n,ans=n;
	for(int i=1;i<=n;++i)
		cin>>a[i]>>b[i],p[i]=b[i];
	for(int i=1;i<=n;++i)
		cin>>c[i]>>d[i],p[i+n]=d[i];
	sort(p+1,p+1+n+n),V=unique(p+1,p+1+n+n)-p-1;
	SGT::build(1,V);
	for(int i=1;i<=n;++i)
		d[i]=lower_bound(p+1,p+1+V,d[i])-p,b[i]=lower_bound(p+1,p+1+V,b[i])-p,SGT::add(1,d[i],1),SGT::add(1,b[i],-1);
	int j=0,u;
	for(int i=1;i<=n;++i)
	{
		while(j<n&&d[j+1]>=b[i])
			++j,e[c[j]].push_back(d[j]);
		if(!e[a[i]].empty())
		{
			u=e[a[i]].back();
			if(SGT::query(b[i]+1,u)>0)
				--ans,SGT::add(b[i]+1,u,-1),e[a[i]].pop_back();
		}
	}
	cout<<ans;
	return 0;
}
```
