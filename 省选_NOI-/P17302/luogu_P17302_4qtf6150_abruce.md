一个非常显然的事是，对于一个价格和参数分别为 $b_i,c_i$ 的优惠券，其使用时相当于与价格为 $a$ 的某个物品产生匹配，产生 $\min\{c_i,a\}-b_i$ 的收益。然后加入一个价格为 $b_i$ 的物品（以方便其它优惠券对其作用）。  
由此可以发现 $b_i\ge c_i$ 的优惠券没有用，因为你自身首先会产生负收益，而你产生的 $b_i$ 物品也无法弥补更多因为 $\min\{c_i,a\}$ 造成的收益减少。  
接下来考虑如果我们已经选定要用的优惠券，该如何安排顺序。此时所有物品都已确定。为了减少 $c_i>a_i$ 造成的浪费，我们肯定会按 $c_i$ 从大到小，$a_i$ 从大到小依次匹配。这样显然也是不会出现几个优惠券互相需要在其之前买因为不会选中 $b_i \ge c_i$ 的。  
接下来考虑如何进行贪心，根据上面的思路，也应当是按照 $c$ 和 $a$ 排序依次选择。与已经选定要用优惠券不同的是，实际贪心时会加入新的物品 $b$，但是 $b_i<c_i$ 所以它不会影响我们前面和当前选择。同样，由于我们要求总代价最小，即使其消耗了一个较大的 $a$ 产出较小的 $b_i$ 造成后面选择时 $c_j>b_i$，两个优惠券同时选择也一定不劣于单独选择后面的。  
因此排序好后，我们用堆维护当前所有物品，每次看堆顶，尝试用当前 $(b_i,c_i)$ 去消耗，如果能产生正收益就选择并弹出堆顶，然后放入 $b_i$ 即可。
```cpp
#include<bits/stdc++.h>
#include<filesystem>
using namespace std;
typedef long long ll;
int read() {
	int x=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9') {
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')x=x*10+c-'0',c=getchar();
	return x*f;
}
namespace tokido_saya {
	const int maxn=5e5+5;
	struct node
	{
		int b,c;
		friend bool operator<(const node a,const node b)
		{
			return a.c==b.c?a.b<b.b:a.c>b.c;
		}
	}p[maxn];
	int a[maxn],t,n,m;
	priority_queue<int> q;
	int main(){
		t=read();
		while(t--)
		{
			ll ans=0;
			n=read(),m=read();
			for(int i=1;i<=n;i++)a[i]=read(),ans+=a[i],q.push(a[i]);
			for(int i=1;i<=m;i++)p[i].b=read();
			for(int i=1;i<=m;i++)p[i].c=read();
			sort(p+1,p+m+1);
			for(int i=1;i<=m;i++)
			{
				if(q.empty())break;
				if(q.top()<=p[i].b||p[i].b>=p[i].c)continue;
				ans-=min(q.top(),p[i].c)-p[i].b,q.pop(),q.push(p[i].b);
			}
			while(!q.empty())q.pop();
			cout<<ans<<'\n';
		}
		return 0;
	}
}
int main() {
	return tokido_saya::main();
}


```
