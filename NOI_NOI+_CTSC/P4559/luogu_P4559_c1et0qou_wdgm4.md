第一次交紫题题解，内心十分~~鸡冻~~。QWQ

## 正文

~~知周所众~~，主席树是一种可以查询区间第 $k$ 小的权值线段树，所以说我们可以将它看做可以用 $O(\log n)$ 的时间复杂度将一个区间临时排序并从中解决问题。（这是我自己对于主席树的理解，如果有问题请指出）

开始说正题，学生要到达一个区间了，先说学生本身不在区间里的情况，可以首先让他们走到区间的边界，然后让他们一个一个站在区间里面（指从区间的一边开始，一个一个挨着站），如果这样的话，不难发现，即使他们到达区间中自己的位置时的相对位置发生了改变，他们总共的消耗的体力值总和是不会变的（要在区间的同一边上）。因为对于每一个学生，计算他的消耗的体力值可以分为他从原位置到达区间的边界的消耗的体力值和从区间的边界到自己在区间中的位置所消耗的体力值，而两个学生的相对位置改变只是改变计算消耗的体力值的顺序而已。

进而，我们可以将上述的东西分开算，先算所有同学到达区间边界的总消耗的体力值，在算他们到达自己的位置时的总消耗的体力值。即对于在区间左边界的左边的同学（设有 $k$ 个同学，他们的位置都在集合 $A$ 中，区间左边界是 $l$)，算他们到达区间边界的式子为 $l \times k -\sum\limits_{i \in A}i$，这些值都可以在主席树中求出来，在区间右边界的右边的同学同理。他们到达自己的位置时的总消耗的体力值先放一放。

要考虑本来就在区间里的同学，显然，他们不用算到区间边界消耗的体力值，但是很难将他们特殊计算，所以我们要探索他们的规律。

如果直接算他们消耗的体力值（设他的目标在他自己的左面，设自己的位置是 $i$，目标位置为 $a$），那就是 $a-i$。但是他的目标位置如何确定？由于刚才发现在区间外的同学站到区间内后无论相对位置怎么改变，他们消耗的体力值不会改变，那么就直接使所有同学到区间内后相对位置不变就行了，这样本来就在区间里的同学的目标位置就确定了。

此时再来看如何将他们消耗的体力值和之前的结合起来。如果将他们也像在区间外那样算的话（设边界还是 $l$，就当和在区间左边界的左边的同学一样），算式就是 $l-i+(a-l)$，这个式子化简后就是直接算的式子。这样就可以将他们结合起来，式子 $l \times k -\sum\limits_{i \in A}i$ 和 $l-i$ 结合，求算不在区间内的同学到达自己的位置时的总消耗的体力值和在区间内的同学的总消耗的体力值（也就是 $a-l$）结合起来，可以发现这就是个等差数列，这样就都可以在主席树中求出来了。

这里放上我的代码。

```cpp
#include<bits/stdc++.h>
#define XD 114514
#define MAXN 500010
#define MAXM 1000010
#define int long long
using namespace std;
int n,m,a[MAXN];
struct tree{
	int l,r,val,num;//num 存数量，val 存总和
} t[MAXM*50];
int cnt,top[MAXN];
int modify(int x,int l,int r,int k){//和模板一样
	int nem=++cnt;
	t[nem]=t[x];t[nem].val+=k;t[nem].num++;
	if(l==r) return nem;
	int mid=l+r>>1;
	if(k<=mid) t[nem].l=modify(t[x].l,l,mid,k);
	else t[nem].r=modify(t[x].r,mid+1,r,k);
	return nem;
}
int get_num(int x,int y){//这里最好不要用宏定义，不然可能会出现一些奇奇怪怪的问题
	return t[y].num-t[x].num;
} 
int get_val(int x,int y){
	return t[y].val-t[x].val;
} 
int query(int x,int y,int l,int r,int k1,int k2){
	if(r<=k2) return k2*(k2-k1+1)-get_val(x,y)-(k2-k1)*(k2-k1+1)/2;
	if(k1<=l) return get_val(x,y)-k1*(k2-k1+1)-(k2-k1)*(k2-k1+1)/2;
	int mid=l+r>>1;
	return query(t[x].l,t[y].l,l,mid,k1,k1+get_num(t[x].l,t[y].l)-1)+query(t[x].r,t[y].r,mid+1,r,k1+get_num(t[x].l,t[y].l),k2);
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int nem;cin>>nem;
		top[i]=modify(top[i-1],1,1e6,nem);
	} 
	for(int i=1;i<=m;i++){
		int l,r,k;
		cin>>l>>r>>k;
		cout<<query(top[l-1],top[r],1,1e6,k,k+r-l)<<"\n";
	}
	return 0;
}
```
