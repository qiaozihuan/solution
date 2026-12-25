题目要求对于每一次访问，Cache 里都有对应的值，若没有，加入到 Cache 中，答案加一，若 Cache 已满，移除一个值并加入它，答案加一。

因为我们访问主存单元的编号顺序已知，唯一对答案可以产生影响的就是移出 Cache 的值的选择这一过程。

我们继续思考它的性质，假设我当前从 Cache 中取出了一个值 $x$，但是取出 $y$ 的结果比它更优，说明之后我们需要访问 $x$，而且 $x$ 的值在下一个 $y$ 的前面，导致移出 $x$ 之后又多了加入 $x$ 这一操作。

简单来说就是这么一个贪心性质，在 Cache 中，下一个对应的值越靠后，移出这个值就越优，因为它被访问到的可能更小。于是我们做这样一个贪心：每次取出 Cache 中下一个对应的值的下标最大的元素。

我们用 $las_i$ 记录下标为 $i$ 的值的下一个对应的值的下标为 $las_i$，如果没有这样一个值 $las_i=n+1$。用线段树维护 Cache 中 $las_i$ 最大的值的下标，操作时单点修改即可。

时间复杂度为 $O(n \log n)$，详细实现见代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,m,a[N],b[N],uni,ans,cnt,las[N],mark[N];
struct seg_tree{
	#define ls p<<1
	#define rs p<<1|1
	int t[N<<2];
	void push_up(int p){
		t[p]=t[ls];
		if(mark[t[rs]]>mark[t[p]])t[p]=t[rs];
		return;
	}
	void build(int p,int l,int r){
		if(l==r){
			t[p]=l;
			return;
		}
		int mid=l+r>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		push_up(p);
		return;
	}
	void change(int p,int l,int r,int x,int c){
		if(l==r){
			mark[l]=c;
			return;
		}
		int mid=l+r>>1;
		if(x<=mid)change(ls,l,mid,x,c);
		if(mid<x)change(rs,mid+1,r,x,c);
		push_up(p);
		return;
	}
	#undef ls
	#undef rs
}seg;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	uni=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+uni+1,a[i])-b;
	}
	for(int i=n;i>=1;i--){
		if(mark[a[i]])las[i]=mark[a[i]];
		else las[i]=n+1;
		mark[a[i]]=i;
	}
	memset(mark,0,sizeof mark);
	seg.build(1,1,uni);
	for(int i=1;i<=n;i++){
		if(mark[a[i]]){
			seg.change(1,1,uni,a[i],las[i]);
			continue;
		}
		if(cnt<m){
			seg.change(1,1,uni,a[i],las[i]);
			cnt++,ans++;
			continue;
		}
		int id=seg.t[1];
		seg.change(1,1,uni,id,0);
		seg.change(1,1,uni,a[i],las[i]);
		ans++;
	}
	printf("%d",ans);
	return 0;
}
```
