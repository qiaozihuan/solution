经典分块题，赶紧做一下。

观察如此宽松的时间限制，这显然是一个 $O(n\sqrt{n\log n})$ 甚至 $O(n\sqrt{n}\log n)$ 都可以通过的东西。

首先环啥用没有（可能是出题人懒），转换成两段操作。

考虑分块：对于每个块维护一个大根堆，若堆顶比 $x$ 大，就把堆顶弹出，把 $x$ 压入。

但我们遇到了一个问题：我们似乎不知道这样子搞后一个块内的顺序如何，散块较难处理。我们不妨再对于每个块再维护一个小根堆。每次将堆顶弹出把 $x$ 压入时，我们还在小根队中压入 $x$。散块重构时，我们从左到右扫一遍：如果当前值大于堆顶，则交换堆顶与当前值。

设块长为 $B$，时间复杂度为 $O(qB\log n+\frac{qn\log n}{B})$。当 $B=\sqrt n$ 时最优，复杂度为 $O(q\sqrt n\log n)$。

Bonus：可以通过基数堆加上离散化做 $O(q\sqrt{n\log n})$，但应该没人写。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
//此处省略快读
constexpr int N=4e5+5,block=750;
int n,m,a[N],bl[N],L[N/block+5],R[N/block+5];
priority_queue<int>q[N/block+5];
priority_queue<int,vector<int>,greater<int> >pu[N/block+5];
inline void push_down(int x){
	if(!pu[x].empty())for(int i=L[x],c;i<=R[x];++i)if(a[i]>pu[x].top())c=a[i],a[i]=pu[x].top(),pu[x].pop(),pu[x].push(c);
	priority_queue<int>().swap(q[x]);
	priority_queue<int,vector<int>,greater<int> >().swap(pu[x]);
}
inline void push_up(int x){priority_queue<int>(a+L[x],a+R[x]+1).swap(q[x]);}
inline int query(int l,int r,int x){
	if(bl[l]==bl[r]){
		push_down(bl[l]);
		for(int i=l;i<=r;++i)(a[i]>x)?swap(a[i],x):(void());
		push_up(bl[l]);return x;
	}
	push_down(bl[l]),push_down(bl[r]);
	for(int i=l;i<=R[bl[l]];++i)(a[i]>x)?swap(a[i],x):(void());
	for(int i=bl[l]+1,c;i<bl[r];++i)if(q[i].top()>x)c=x,x=q[i].top(),q[i].pop(),q[i].push(c),pu[i].push(c);
	for(int i=L[bl[r]];i<=r;++i)(a[i]>x)?swap(a[i],x):(void());
	push_up(bl[l]),push_up(bl[r]);return x;
}
signed main()
{
	cin>>n>>m;int l,r,x;
	for(int i=1;i<=n;++i)cin>>a[i];
	for(int i=1;i<=block;++i)bl[i]=1;for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	for(int i=1;i<=bl[n];++i)L[i]=(i-1)*block+1,R[i]=min(i*block,n),push_up(i);
	while(m--)cin>>l>>r>>x,cout<<((l<=r)?query(l,r,x):query(1,r,query(l,n,x)))<<'\n';
	return 0;
}
```
