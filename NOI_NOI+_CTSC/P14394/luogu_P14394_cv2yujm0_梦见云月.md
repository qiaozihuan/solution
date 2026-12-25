🍡

转化一下这个题目，就是给定了 $n$ 个点，每个点的坐标 $(r_i,h_i)$，每次查询就是给出右下角的一个矩形，问这个矩形最少能划分成几条链，使得每条链都是严格上升的序列。

用 Dilworth 定理转化一下，实际上就是把 $r_i$ 排序之后要求 $h_i$ 单调不增的最长长度。

由于是右下角往外扩散，所以我们把 $r_i$ 从大到小排序，然后不断正常加点就可以了，对于每个查询是当前维护出的一定下半部分；加点和查询都可以用树状数组来维护。

所以代码就简单了，注意离散化。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,q;
struct node{
	int x,y,id;
}a[1000005];
int b[1000005];
int tot;
int ans[1000005];

inline bool cmp(node a,node b){
	if (a.x!=b.x) return a.x>b.x;
	if ((a.id<=n)!=(b.id<=n)){
		return (a.id<=n)>(b.id<=n);
	}
	return a.y<b.y;
}
struct Node{
	int tree[1000005];
	inline int lowbit(int x){
		return x&(-x);
	}
	inline void add(int p,int x){
		for (int i=p;i<=n+q;i+=lowbit(i)){
			tree[i]=max(tree[i],x);
		}
		return;
	}
	inline int ask(int p){
		int res=0;
		for (int i=p;i;i-=lowbit(i)){
			res=max(res,tree[i]);
		}
		return res;
	}
}T;

signed main(){
	cin>>n>>q;
	for (int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		a[i].id=i;
		b[++tot]=a[i].y;	
	}
	for (int i=1;i<=q;i++){
		cin>>a[i+n].x>>a[i+n].y;
		a[i+n].id=i+n;
		b[++tot]=a[i+n].y;
	}
	sort(b+1,b+tot+1);
	tot=unique(b+1,b+tot+1)-(b+1);
	for (int i=1;i<=n+q;i++){
		a[i].y=lower_bound(b+1,b+tot+1,a[i].y)-b;
	}
	sort(a+1,a+n+q+1,cmp);
	for (int i=1;i<=n+q;i++){
		if (a[i].id<=n){
			T.add(a[i].y,T.ask(a[i].y)+1);
		}
		else{
			ans[a[i].id-n]=T.ask(a[i].y);
		}
	}
	for (int i=1;i<=q;i++){
		cout<<ans[i]<<'\n';
	}
	
	
	return 0;
}
```
