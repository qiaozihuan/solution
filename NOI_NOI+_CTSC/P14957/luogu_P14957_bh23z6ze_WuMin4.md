注：一般偏序问题需要对重复点特殊处理，但是可以通过分为处理点和询问点两种类型的点排除重复点的影响。

## 二维偏序

给出 $n$ 个点 $(a_i,b_i)$，对每个 $i$ 求出 $a_j\le a_i,b_j\le b_i$ 的 $j$ 的数量。

### 思路

* 树状数组

按照 $a_i$ 升序排序，此时 $a_j\le a_i$ 的条件可以转换为 $j\le i$，于是从前往后扫，用权值树状数组求 $b_j\le b_i$ 的 $j$ 的数量即可。

时间复杂度 $O(n\log n)$。

* cdq 分治

首先仍然按照 $a_i$ 升序排序，然后我们考虑找出点对 $(j,i)$ 使得 $j\le i,b_j\le b_i$。

设当前区间为 $[l,r]$，中点为 $mid$。对于 $j,i$ 都在 $[l,mid]$ 或 $[mid+1,r]$ 的情况，我们可以递归求解。此时还剩下 $j$ 在 $[l,mid]$，$i$ 在 $[mid+1,r]$ 的情况。

我们可以在每次求出一个区间的答案后将该区间的 $b_j$ 升序排序，这样我们在两边的区间递归求解完成后便满足了 $b_j$ 与 $b_i$ 均为升序序列。此时再找 $(j,i)$ 使得 $j\le i,b_j\le b_i$ 便会变得十分容易，可以直接双指针求解。

如果直接排序，时间复杂度会是 $O(n\log^2 n)$，但是我们可以发现递归求解的过程十分像归并排序，因为排序 $[l,r]$ 时 $[l,mid]$ 和 $[mid+1,r]$ 均有序，所以可以直接 $O(n)$ 归并。时间复杂度 $O(n\log n)$。

可以发现，树状数组和 cdq 分治均能直接解决二维偏序问题，且时间复杂度均为 $O(n\log n)$，但是树状数组显然跑不满，会比 cdq 分治快得多。

## 三维偏序

给出 $n$ 个点 $(a_i,b_i,c_i)$，对每个 $i$ 求出 $a_j\le a_i,b_j\le b_i,c_j\le c_i$ 的 $j$ 的数量。

### 思路

* cdq 套树状数组

我们参考上面二维偏序的 cdq 做法，此时需要找 $(j,i)$ 使得 $j\le i,b_j\le b_i,c_j\le c_i$，发现这个问题跟二维偏序很像。由于 $b_j$ 与 $b_i$ 均为升序序列，所以仍然可以双指针维护，剩下的 $c_j\le c_i$ 可以使用权值树状数组维护。

cdq 分治为 $O(n\log n)$，树状数组为 $O(\log n)$，总时间复杂度为 $O(n\log^2n)$。

* cdq 套 cdq

考虑在第一层 cdq 求答案时再套一层 cdq 去对 $b_i$ 进行排序求答案，但是我们发现第二层 cdq 求答案时会把 $a_i$ 打乱，导致我们不知道第二层中的点对 $(j,i)$ 是否可以对应第一层中的 $(j,i)$，从而导致多统计答案。

解决方法也很简单。我们可以在第一层 cdq 时将 $[l,mid]$ 中的点打上 $L$ 标签，$[mid+1,r]$ 中的点打上 $R$ 标签，表示我们只要统计 $L$ 对 $R$ 的贡献，然后在第二层 cdq 中判一下即可。

时间复杂度同样为 $O(n\log^2 n)$。

## 四维偏序

给出 $n$ 个点 $(a_i,b_i,c_i,d_i)$，对每个 $i$ 求出 $a_j\le a_i,b_j\le b_i,c_j\le c_i,d_j\le d_i$ 的 $j$ 的数量。

### 思路

* cdq 套 cdq 套树状数组

其实已经跟上面没有多少区别了，无非就是将两种做法拼起来。参考以上做法，对第一维和第二维进行 cdq 分治，然后双指针和树状数组维护第三维和第四维。

时间复杂度 $O(n\log^3 n)$。

* cdq 套 cdq 套 cdq

cdq 套太多层已经没有太大必要了，因为常数太大，所以很容易时间爆炸。

具体做法仍然一样，只不过第一层 cdq 和第二层 cdq 都需要分别打一个标记，只有两个标记均为 $L$ 的点才能对两个标记均为 $R$ 的点产生贡献。

时间复杂度 $O(n\log^3 n)$。

## 本题代码

* cdq 套 cdq 套树状数组

注意对树状数组处理的那一维离散化。

::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int x,y,X,Y,id,tg1;
}a1[800005],a2[800005],a3[800005];
bool cmp1(node x,node y){
	return x.x==y.x?x.id<y.id:x.x<y.x;
}
bool cmp2(node x,node y){
	return x.y==y.y?x.id<y.id:x.y<y.y;
}
bool cmp3(node x,node y){
	return x.X==y.X?x.id<y.id:x.X>y.X;
}
int n,m,ans[800005],c[800005];
void add(int x,int v){
	while(x) c[x]+=v,x-=(x&-x);
}
int qu(int x){
	int res=0;
	while(x<=n+m) res+=c[x],x+=(x&-x);
	return res;
}
void cdq2(int l,int r){
	if(l==r) return;
	int mid=((l+r)>>1);
	cdq2(l,mid);
	cdq2(mid+1,r);
	int i=l,j=mid+1;
	while(j<=r){
		while(a2[i].X>=a2[j].X&&i<=mid){
			if(a2[i].id<=n&&!a2[i].tg1)
				add(a2[i].Y,1);
			i++;
		}
		if(a2[j].id>n&&a2[j].tg1)
			ans[a2[j].id]+=qu(a2[j].Y);
		j++;
	}
	for(j=l;j<i;j++)
		if(a2[j].id<=n&&!a2[j].tg1)
			add(a2[j].Y,-1);
	merge(a2+l,a2+mid+1,a2+mid+1,a2+r+1,a3+l,cmp3);
	copy(a3+l,a3+r+1,a2+l);
}
void cdq1(int l,int r){
	if(l==r) return;
	int mid=((l+r)>>1);
	cdq1(l,mid);
	cdq1(mid+1,r);
	for(int i=l;i<=r;i++)
		a1[i].tg1=(i>mid);
	merge(a1+l,a1+mid+1,a1+mid+1,a1+r+1,a2+l,cmp2);
	copy(a2+l,a2+r+1,a1+l);
	cdq2(l,r);
}
vector<int> lsh;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>m;
	for(int i=1;i<=n+m;i++)
		cin>>a1[i].x>>a1[i].y>>a1[i].X>>a1[i].Y,a1[i].id=i,lsh.push_back(a1[i].Y);
	sort(lsh.begin(),lsh.end());
	auto ed=unique(lsh.begin(),lsh.end());
	for(int i=1;i<=n+m;i++)
		a1[i].Y=lower_bound(lsh.begin(),ed,a1[i].Y)-lsh.begin()+1;
	sort(a1+1,a1+1+n+m,cmp1);
	cdq1(1,n+m);
	for(int i=n+1;i<=n+m;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```

::::

* cdq 套 cdq 套 cdq

注：由于常数太大，所以过不去本题最后一个点。

::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int x,y,X,Y,id,tg1,tg2,tg3;
}a1[800005],a2[800005],a3[800005],a4[800005];
bool cmp1(node x,node y){
	return x.x==y.x?x.id<y.id:x.x<y.x;
}
bool cmp2(node x,node y){
	return x.y==y.y?x.id<y.id:x.y<y.y;
}
bool cmp3(node x,node y){
	return x.X==y.X?x.id<y.id:x.X>y.X;
}
bool cmp4(node x,node y){
	return x.Y==y.Y?x.id<y.id:x.Y>y.Y;
}
int n,m,ans[800005];
void cdq3(int l,int r){
	if(l==r) return;
	int mid=((l+r)>>1);
	cdq3(l,mid);
	cdq3(mid+1,r);
	int i=l,j=mid+1,tot=0;
	while(j<=r){
		while(a3[i].Y>=a3[j].Y&&i<=mid){
			if(a3[i].id<=n&&!a3[i].tg1&&!a3[i].tg2)
				tot++;
			i++;
		}
		if(a3[j].id>n&&a3[j].tg1&&a3[j].tg2)
			ans[a3[j].id]+=tot;
		j++;
	}
	merge(a3+l,a3+mid+1,a3+mid+1,a3+r+1,a4+l,cmp4);
	copy(a4+l,a4+r+1,a3+l);
}
void cdq2(int l,int r){
	if(l==r) return;
	int mid=((l+r)>>1);
	cdq2(l,mid);
	cdq2(mid+1,r);
	for(int i=l;i<=r;i++)
		a2[i].tg2=(i>mid);
	merge(a2+l,a2+mid+1,a2+mid+1,a2+r+1,a3+l,cmp3);
	copy(a3+l,a3+r+1,a2+l);
	cdq3(l,r);
}
void cdq1(int l,int r){
	if(l==r) return;
	int mid=((l+r)>>1);
	cdq1(l,mid);
	cdq1(mid+1,r);
	for(int i=l;i<=r;i++)
		a1[i].tg1=(i>mid);
	merge(a1+l,a1+mid+1,a1+mid+1,a1+r+1,a2+l,cmp2);
	copy(a2+l,a2+r+1,a1+l);
	cdq2(l,r);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a1[i].x>>a1[i].y>>a1[i].X>>a1[i].Y,a1[i].id=i;
	for(int i=n+1;i<=n+m;i++)
		cin>>a1[i].x>>a1[i].y>>a1[i].X>>a1[i].Y,a1[i].id=i;
	sort(a1+1,a1+1+n+m,cmp1);
	cdq1(1,n+m);
	for(int i=n+1;i<=n+m;i++)
		cout<<ans[i]<<'\n';
	return 0;
}
```

::::
