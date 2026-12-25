[原题链接](https://www.luogu.com.cn/problem/P3810)
## 前置知识：CDQ分治
‌CDQ 分治的主要作用是解决偏序问题‌。
### CDQ分治的基本原理
CDQ 分治的核心思想是将一个序列递归地分成两部分，先解决左半部分的问题，然后处理左半部分对右半部分的影响，最后解决右半部分的问题。具体步骤如下：

1.  找到范围中点 $mid‌$，递归解决 $(l,mid)$ 部分。
2.  递归解决 $(mid+1,r)$ 部分‌。
3.  处理 $mid$ 左边的修改对 $mid$ 右边查询的影响‌，计入答案‌。
### 正确性说明
*   由于所有操作按照时间顺序排序，因此在处理某个查询时，所有在此之前发生的修改操作都会被优先处理。这意味着，在递归过程中，左半部分的所有修改操作会被先应用到数据结构中，从而确保右半部分的查询能够正确反映这些修改的影响。
*   递归分解的过程保证了每个子问题的独立性和完整性。对于每个子问题，其内部的操作顺序仍然保持一致，且跨越左右两部分的查询能够在递归过程中被正确处理。这种递归分解的方式确保了全局问题的正确性。

## 思路分析

原题是三维偏序，那么先看二维偏序。

思路应该很容易想到，以 $a$ 为第一关键字排序，$b$ 为第二关键字排序，于是就去掉了一维，在第二关键字上建立 bit，复杂度 $\mathcal O (n \log n)$。

那三位偏序怎么办？此时我们可以加上 CDQ 分治。CDQ 分治，简单的来讲是一种二分，但又有些不同。

首先，以 $a$ 为第一关键字排序，$b$ 为第二关键字排序，$c$ 为第三关键字排序，此时第一维一定是有序的。

每次我们都将整个问题分割成左右两个子问题，先处理左子问题（此时左子问题的答案一定是对的），用左子问题更新右子问题，再在右子问题的内部计算，得到正确答案。

那么我们希望继续使用 bit，那么第二维也需要是有序的，于是我们可以在做完后以 $b$ 为第一关键字排序。这时问题变成了二维，仅含有 $b$ 和 $c$。于是可以按照原来的做法 bit 了。

但看看题目，两个点似乎可能重叠！

我们可以缩点解决这个问题，给每个点加属性，记录该位置点的个数。

对应也要修改细节，bit 加点时，注意是 `add(q[i].z,q[i].num)` 而不是 `add(q[i].z,1)`。同时，最后算答案时，是 `ans[q[i].id]=q[i].ans+q[i].num-1`。

### 进一步的优化

提交发现 TLE，这时每次分治的复杂度为 $\mathcal O(n \log n)$，而分治的深度为 $\mathcal O(\log n)$，因此总时间复杂度为 $\mathcal O(n \log ^2 n)$。

分析发现不需要每次在做完后以 $b$ 为第一关键字排序，可以使用临时数组来将原数组归并，虽然复杂度不变，但时间似乎减少了很多。

这样时间上就快了很多，问题解决。

## 代码实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=100009;
struct Point{
	ll x,y,z,id,num,ans;
}p[N],q[N],tmp[N];
ll n,nUnq,mxz,cnt[N],ans[N],bit[200009];
ll lowbit(ll i){
	return i&(-i);
}
void add(ll x,ll d){
	while(x<=mxz){
		bit[x]+=d;
		x+=lowbit(x);
	}
}
ll psq(ll x){
	ll ans=0;
	while(x>0){
		ans+=bit[x];
		x-=lowbit(x);
	}
	return ans;
}
bool cmpX(const Point&a,const Point&b){
	if(a.x<b.x){
		return 1;
	}
	if(a.x>b.x){
		return 0;
	}
	if(a.y<b.y){
		return 1;
	}
	if(a.y>b.y){
		return 0;
	}
	if(a.z<b.z){
		return 1;
	}
	if(a.z>b.z){
		return 0;
	}
	return a.id<b.id;
}
void cross(ll l,ll r){
	ll mid=(l+r)>>1;
	ll i=l;
	for(ll j=mid+1;j<=r;j++){
		while(i<=mid&&q[i].y<=q[j].y){
			add(q[i].z,q[i].num);
			i++;
		}
		q[j].ans+=psq(q[j].z);
	}
	for(--i;i>=l;--i){
		add(q[i].z,-q[i].num);
	}
}
void merge(ll l,ll r){
	ll mid=(l+r)>>1;
	ll i=l,j=mid+1;
	for(ll k=l;k<=r;k++){
		if(i<=mid&&(j>r||q[i].y<=q[j].y)){
			tmp[k]=q[i++];
		}else{
			tmp[k]=q[j++];
		}
	}
	for(ll k=l;k<=r;k++){
		q[k]=tmp[k];
	}
}
void cdq(ll l,ll r){
	if(l==r){
		return;
	}
	ll mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	cross(l,r);
	merge(l,r);
}
int main(){
	cin>>n>>mxz;
	for(ll i=1;i<=n;i++){
		cin>>p[i].x>>p[i].y>>p[i].z;
		p[i].id=i;
		p[i].num=1;
	}
	sort(p+1,p+n+1,cmpX);
	p[0].x=-1e9;
	for(ll i=1;i<=n;i++){
		if(p[i].x==p[i-1].x&&p[i].y==p[i-1].y&&p[i].z==p[i-1].z){
			q[nUnq].num++;
		}else{
			q[++nUnq]=p[i];
		}
	}
	cdq(1,nUnq);
	for(ll i=1;i<=nUnq;i++){
		ans[q[i].id]=q[i].ans+q[i].num-1;
	}
	for(ll i=1;i<=n;i++){
		if(p[i].x==p[i-1].x&&p[i].y==p[i-1].y&&p[i].z==p[i-1].z){
			ans[p[i].id]=ans[p[i-1].id];
		}
	}
	for(ll i=1;i<=n;i++){
		cnt[ans[i]]++;
	}
	for(ll i=0;i<n;i++){
		cout<<cnt[i]<<endl;
	}
	return 0;
}
```
