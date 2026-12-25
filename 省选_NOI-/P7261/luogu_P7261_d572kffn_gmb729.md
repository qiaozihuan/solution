#### 前置芝士 莫队 线段树。
## 思路
因为~~标签里有莫队~~询问次数小于 $10^4$，所以想到莫队，再用线段树做到单点修改，区间查询最大值。发现 T 了。

看看莫队有哪些优化：奇偶性排序。这一重大发现使时间减少 $\frac{1}{2}$，但还不够。

我们再次看向题目，发现线段树单点修改是两倍常数，所以我们直接找到叶子节点的位置往上面更新，时间就卡进一秒了。

注意，莫队的块长是 $\frac{n}{\sqrt{m}} $。

## code


```cpp
#include<bits/stdc++.h>
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)>>1)
#define lson ls,l,mid
#define rson rs,mid+1,r
#define pii pair<int,int>
using namespace std;
struct node{int l,r,id;}e[10005];
int n,c,m,a[1000005],t[10005],t1[10005],rt[1000005],tr[1000005],id[1000005],o;
inline bool cmp(node a,node b){
	if(a.l/o==b.l/o){
		if(((a.l/o)&1)==1)return a.r<b.r;
		else return a.r>b.r;
	}else return a.l<b.l;
}
inline void cha(int x,int u){
	x=rt[x];
	tr[x]+=u;
	while(x){
		x>>=1;
		if(tr[ls]<tr[rs])id[x]=id[rs],tr[x]=tr[rs];
		else id[x]=id[ls],tr[x]=tr[ls];
	}
}
inline pii query(){return {tr[1],id[1]};}
inline void build(int x,int l,int r){
	if(l==r){
		id[x]=l;
		rt[l]=x;
		return;
	}
	build(lson);
	build(rson);
	id[x]=l;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>c;
	for(int i=1;i<=n;i++)cin>>a[i];
	build(1,1,c);
	cin>>m;o=n/sqrt(m);
	for(int i=1;i<=m;i++)cin>>e[i].l>>e[i].r,e[i].id=i;
	sort(e+1,e+m+1,cmp);
	for(int i=1,l=1,r=0;i<=m;i++){
		while(l<e[i].l)cha(a[l++],-1);
		while(l>e[i].l)cha(a[--l],1);
		while(r<e[i].r)cha(a[++r],1);
		while(r>e[i].r)cha(a[r--],-1);
		pii p=query();
		t[e[i].id]=(p.first>(r-l+1)/2);t1[e[i].id]=p.second;
	}
	for(int i=1;i<=m;i++)if(t[i])cout<<"yes "<<t1[i]<<"\n";else cout<<"no\n";
	return 0;
}
```
