提供一种（自认）较易理解的思路。

由题易得：最优方案中每一个区间都是单调的；合并两个单调区间时，所增加的总值固定为第二个区间最左端的值减去第一个区间最右端的值的绝对值，也就是说，合并时增加的值只与合并处的值之差有关，与其他信息无关。

因为所有操作都只与相邻的数之间的差有关，所以可以以差分数组来进行所有操作，并将区间修改变为单点修改。

根据上面的信息可得：合并时可以只需用到子区间的某种（或某几种）最值，转移时只需要判断两个区间是否可以合并，如果可以就加上合并处差值的绝对值即可。

注意两个区间原来最优的方案不一定能合并，所以我们还需要保留（尽可能）能合并的最优值，这个可以通过限制左端区间和右端区间递减还是递增实现。

最后注意排除单个元素组成既递增又递减的区间。（它本身合法，但会使由它得到的数据出现错误）

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN=2e5+5;
int n,q,num[MAXN],cf[MAXN];
struct seg{
	int l,r;
	long long z[2][2];
	long long *operator [](const int x){
		return z[x];
	}
}tree[MAXN*4];
#define now tree[s]
#define lc tree[s<<1]
#define rc tree[s<<1|1]
void update(int s){
	int mid=(now.l+now.r)/2;
	for(register int i=0;i<=1;i++){
		for(register int j=0;j<=1;j++){
			now[i][j]=max(lc[i][0],lc[i][1])+max(rc[0][j],rc[1][j]);
			now[i][j]=max(now[i][j],lc[i][0]+rc[0][j]+(cf[mid+1]>=0)*cf[mid+1]);
			now[i][j]=max(now[i][j],lc[i][1]+rc[1][j]+(cf[mid+1]<=0)*(-cf[mid+1]));
		}
	}
}
void add(int s,int wz){
	if(now.l==now.r) return;
	int mid=(now.l+now.r)/2;
	if(wz<=mid) add(s<<1,wz);
	else add(s<<1|1,wz);
	update(s);
}
void build(int s,int l,int r){
	now.l=l,now.r=r;
	if(l==r){
		tree[s][0][1]=tree[s][1][0]=-0x3f3f3f3f3f3f3f3f;
		return;
	}
	int mid=(l+r)/2;
	build(s<<1,l,mid);
	build(s<<1|1,mid+1,r);
	update(s);
}
int lsl,lsr,lsk; 
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++) scanf("%d",&num[i]);
	for(int i=2;i<=n;i++) cf[i]=num[i]-num[i-1];
	build(1,1,n);
	for(int i=1;i<=q;i++){
		scanf("%d%d%d",&lsl,&lsr,&lsk);
		if(lsl!=1) cf[lsl]+=lsk,add(1,lsl);
		if(lsr!=n) cf[lsr+1]-=lsk,add(1,lsr+1);
		printf("%lld\n",max(max(tree[1][0][0],tree[1][0][1]),max(tree[1][1][0],tree[1][1][1])));
	}
	return 0;
}
```
