这里是线段树做法~

有关这个做法的大致思路，有神仙已经讲的很详细了。操作次数可以转化为选择的数的和。

因为我们在合并两个区间的信息的时候，交界处可能会同时选两个相邻的元素，所以就需要强制一个点不选，并开一大堆东西记录这个区间左右端点是否强制不选。

比如，这里记 $sum_{0/1/2/3},\,lm_{0/1/2/3},\,rm_{0,1,2,3}$ 分别为强制左右都不选 / 强制左端点不选 / 强制右端点不选 / 都不管时，这个区间对应的选择的数的和，左端点是否选择，右端点是否选择。

然后这道题的主要难度就在 `pushup` 怎么写上了。这里举例说明一下细节。

比如我们现在要根据左右孩子计算限制左端点的 $sum_{x,1},\,lm_{x,1},\,rm_{x,1}$，首先优先考虑中间均无限制的情况能不能选，也就是 $rm_{ls,1}$ 与 $rm_{rs,3}$ （因为只有左区间的左端点限制）是否有一个为 $0$。只要有一个是 $0$，就说明中间选的不相邻。此时可以直接用 $(ls,1)$ 和 $(rs,3)$ 计算 $(x,1)$。

否则，我们需要强制其中一个点不选。左区间的右端点和右区间的左端点，先选的会把后选的覆盖掉。因此我们强制小的那个不选（当然相等就是右边的不选）。

比如，假如右边小，意味着右区间也需要加入一个左端点限制，就变成了从 $(ls,1)$ 和 $(rs,1)$ 计算 $(x,1)$；如果左边小则是 $(ls,0)$ 和 $(rs,3)$。

然后有神仙写了这样的分类讨论....

```cpp
void pushup(int o, int l, int r) {
	int mid = (l + r) >> 1;
	if (rm[ls][0] && lm[rs][0]) {
		if (a[mid] >= a[mid + 1]) {
			lm[o][0] = lm[ls][0], rm[o][0] = rm[rs][1];
			s[o][0] = s[ls][0] + s[rs][1];
		} else{
			lm[o][0] = lm[ls][2], rm[o][0] = rm[rs][0];
			s[o][0] = s[ls][2] + s[rs][0];
		}
	} else lm[o][0] = lm[ls][0], rm[o][0] = rm[rs][0], s[o][0] = s[ls][0] + s[rs][0];

	if (rm[ls][1] && lm[rs][0]) {
		if (a[mid] >= a[mid + 1]) {
			rm[o][1] = rm[rs][1];
			s[o][1] = s[ls][1] + s[rs][1];
		} else {
			rm[o][1] = rm[rs][0];
			s[o][1] = s[ls][3] + s[rs][0];
		}
	} else rm[o][1] = rm[rs][0], s[o][1] = s[ls][1] + s[rs][0];

	if (rm[ls][0] && lm[rs][2]) {
		if (a[mid] >= a[mid + 1]) {
			lm[o][2] = lm[ls][0];
			s[o][2] = s[ls][0] + s[rs][3];
		} else {
			lm[o][2] = lm[ls][2];
			s[o][2] = s[ls][2] + s[rs][2];
		}
	} else lm[o][2] = lm[ls][0], s[o][2] = s[ls][0] + s[rs][2];

	if (rm[ls][1] && lm[rs][2]) {
		if (a[mid] >= a[mid + 1]) s[o][3] = s[ls][1] + s[rs][3];
		else s[o][3] = s[ls][3] + s[rs][2];
	} else s[o][3] = s[ls][1] + s[rs][2];
}
```

（这个题解跟我的 $0/1/2/3$ 的含义不太一样）

很显然，这个太长了，而且容易写错。

我们发现，所有的管不管左右端点，都可以通过对于 $0/1/2/3$ 的位运算来表示。

- 或 $1$（低位变1）表示不管右端点；
- 或 $2$（高位变1）表示不管左端点；
- 与 $1$（高位变0）表示限制左端点；
- 与 $2$（低位变0）表示限制右端点。

那么我们的 `pushup` 就可以这么写了：

```cpp
void pushup(int mid,int x){
	int ls=(x<<1),rs=(x<<1|1);
	for(int d=0;d<4;d++){
		if(rm[ls][d|1]==0 || lm[rs][d|2]==0)sum[x][d]=sum[ls][d|1]+sum[rs][d|2],lm[x][d]=lm[ls][d|1],rm[x][d]=rm[rs][d|2];//用(ls,d|1)和(rs,d|2)更新，左不管右，右不管左。
		else if(a[mid]>=a[mid+1])sum[x][d]=sum[ls][d|1]+sum[rs][d&1],lm[x][d]=lm[ls][d|1],rm[x][d]=rm[rs][d&1];//左比右大，限制rs左端点。
		else sum[x][d]=sum[ls][d&2]+sum[rs][d|2],lm[x][d]=lm[ls][d&2],rm[x][d]=rm[rs][d|2];//右比左大，限制ls右端点。
	}
}
```
感觉还是很好看的。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
int a[100005];
typedef long long ll;
//0:--
//1:-.
//2:.-
//3:..
int lm[400005][4],rm[400005][4];
ll sum[400005][4];
void pushup(int mid,int x){
	int ls=(x<<1),rs=(x<<1|1);
	for(int d=0;d<4;d++){
		if(rm[ls][d|1]==0 || lm[rs][d|2]==0)sum[x][d]=sum[ls][d|1]+sum[rs][d|2],lm[x][d]=lm[ls][d|1],rm[x][d]=rm[rs][d|2];
		else if(a[mid]>=a[mid+1])sum[x][d]=sum[ls][d|1]+sum[rs][d&1],lm[x][d]=lm[ls][d|1],rm[x][d]=rm[rs][d&1];
		else sum[x][d]=sum[ls][d&2]+sum[rs][d|2],lm[x][d]=lm[ls][d&2],rm[x][d]=rm[rs][d|2];
	}
}
void build(int l,int r,int x){
	if(l==r){
		lm[x][3]=rm[x][3]=1;
		sum[x][3]=a[l];
		return;
	}
	int mid=(l+r)/2;
	build(l,mid,x<<1);
	build(mid+1,r,x<<1|1);
	pushup(mid,x);
}
void upd(int l,int r,int x,int pos,int val){
	if(l==r){
		sum[x][3]=val;
		return;
	}
	int mid=(l+r)/2;
	if(pos<=mid)upd(l,mid,x<<1,pos,val);
	else upd(mid+1,r,x<<1|1,pos,val);
	pushup(mid,x);
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	build(1,n,1);
	int q;
	scanf("%d",&q);
	while(q--){
		int x,y;
		scanf("%d%d",&x,&y);
		a[x]=y;
		upd(1,n,1,x,y);
		printf("%lld\n",sum[1][3]);
	}
	return 0;
}
```
