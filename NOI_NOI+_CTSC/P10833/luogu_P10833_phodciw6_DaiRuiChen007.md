[Problem Link](https://www.luogu.com.cn/problem/P10833)

**题目大意**

> 给定长度为 $n$ 的序列 $a_1\sim a_n$，求有多少区间 $[l,r]$ 使得 $a_l\sim a_r$ 是 $1\sim r-l+1$ 的排列。
>
> 数据范围：$n\le 10^6$。

**思路分析**

考虑 CDQ 分治，我们用如下两个条件刻画一个好的区间：

- 区间最大值等于区间长度。
- 区间没有重复元素。

设当前分治区间中 $[l,mid]$ 的长度为 $i$ 的后缀最大值为 $L_i$，$[mid+1,r]$ 的长度为 $i$ 的前缀最大值为 $R_i$。

那么第一个条件等于 $i+j=\max(L_i,R_j)$，枚举 $j$ 并钦定 $R_j\ge L_i$，否则反过来类似处理，此时 $i$ 的范围是 $[l,mid]$ 的一段后缀，可以双指针求出。

我们只要判断 $i=R_j-j$ 时是否合法即可，先判定 $R_j\ge L_i$，然后就要求区间内无重复。

如果两个重复的元素都在 $[l,mid]$ 中，找出最靠右的一对相当于限制 $i$ 的下界，同理两个元素都在 $[mid+1,r]$ 中就是限制 $j$ 的上界。

然后考虑 $[mid-i+1,mid]$ 范围内不能出现和 $[mid+1,mid+j]$ 范围内相同的数。

从小到大枚举 $j$，求出每个 $a_{mid+j}$ 在左侧的首次出现，又转化成 $i$ 的下界限制，最终可以 $\mathcal O(1)$ 检验。

时间复杂度 $\mathcal O(n\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e6+5;
int n,ans=0,a[MAXN],mx[MAXN],lp[MAXN],rp[MAXN];
void cdq(int l,int r) {
	if(l==r) return ans+=(a[l]==1),void();
	int mid=(l+r)>>1;
	cdq(l,mid),cdq(mid+1,r);
	mx[mid]=a[mid],mx[mid+1]=a[mid+1];
	for(int i=mid-1;i>=l;--i) mx[i]=max(mx[i+1],a[i]);
	for(int i=mid+2;i<=r;++i) mx[i]=max(mx[i-1],a[i]);
	int L=l,R=r;
	for(int i=mid;i>=l;--i) {
		if(lp[a[i]]) { L=i+1; break; }
		lp[a[i]]=i;
	}
	for(int i=mid+1;i<=r;++i) {
		if(rp[a[i]]) { R=i-1; break; }
		rp[a[i]]=i;
	}
	for(int i=mid+1,j=mid+1,p=L;i<=R;++i) {
		while(j>L&&mx[j-1]<=mx[i]) --j;
		if(lp[a[i]]) p=max(p,lp[a[i]]+1);
		if(1<=mx[i]-(i-mid)&&mx[i]-(i-mid)<=mid-max(j,p)+1) ++ans;
	}
	for(int i=mid,j=mid,p=R;i>=L;--i) {
		while(j<R&&mx[j+1]<mx[i]) ++j;
		if(rp[a[i]]) p=min(p,rp[a[i]]-1);
		if(1<=mx[i]-(mid+1-i)&&mx[i]-(mid+1-i)<=min(j,p)-mid) ++ans;
	}
	for(int i=l;i<=mid;++i) lp[a[i]]=0;
	for(int i=mid+1;i<=r;++i) rp[a[i]]=0;
}
signed main() {
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]);
	cdq(1,n),printf("%d\n",ans);
	return 0;
}
```
