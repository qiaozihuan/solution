做法：李超线段树优化 dp

[题目链接](https://www.luogu.com.cn/problem/P11958)

### 题目描述

将序列划分为若干连续子段，使得每个子段的贡献（该子段最小值与最大值的乘积）之和最小。

### 解题思路

当序列中所有元素同号时，显然将整个序列作为一个子段是最优的，因为合并子段不会使贡献变差。对于这种情况，就是把整个数列划分为一个子段。

当序列中有正有负时，需要考虑如何划分。

首先列出 dp 式子：设 $f_i$ 表示划分完前 $i$ 个元素的最小代价，则 $f_i=\min_{0\leq j<i}\{{f_{i-1}},f_j+\min_{k=j+1}^{i}a_k\times\max_{k=j+1}^{i}a_k\}$。

直接计算这个 dp 是 $O(n^2)$ 的，需要优化。考虑李超线段树，但是这个 dp 方程的 $\min$ 和 $\max$ 看起来有些难办。

通过观察发现，当我们固定右端点 $i$ 向左移动时，区间的最小值和最大值会单调变化（最小值会变小，最大值会变大），所以钦定两个端点 $i,j$ 所对应的值 $a_i,a_j$ 为最值（这样做不影响答案）。

原 dp 方程转化为：$f_i=\min\{{f_{i-1}},{f_j+a_i\times a_j}\}$。

令 $k=a_j,b=f_j$，每次插入一条这样的直线，用李超线段树维护。最后 $f_n$ 就是划分这整个区间的最小花费。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+10,M=1e6;
ll a[N],f[N],tr[8*N];
struct node{
	ll k,b;
}q[N];
ll cal(int x,ll t){
	return q[x].k*t+q[x].b;
}
void modify(int x,int l,int r,ll t){
	if(l==r){
		if(cal(t,l)<cal(tr[x],l)) tr[x]=t;
		return;
	}
	int mid=(l+r)>>1;
	if(cal(t,mid)<cal(tr[x],mid)) swap(tr[x],t);
	if(cal(t,l)<cal(tr[x],l)) modify(x*2,l,mid,t);
	else if(cal(t,r)<cal(tr[x],r)) modify(x*2+1,mid+1,r,t);
}
ll query(int x,int l,int r,ll t){
	if(l==r) return cal(tr[x],t);
	int mid=(l+r)>>1;
	ll res=cal(tr[x],t);
	if(t<=mid) res=min(res,query(x*2,l,mid,t));
	else res=min(res,query(x*2+1,mid+1,r,t));
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int n;
	ll minn=M,maxn=-M; 
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		minn=min(minn,a[i]),maxn=max(maxn,a[i]);
	}
	if(maxn<=0||minn>=0){//如果整个数列符号一致，分为一个大的子序列最优 
		cout<<maxn*minn;
		return 0;
	}
	q[0]={a[1],f[0]};
	for(int i=1;i<=n;i++){
		if(i>1) f[i]=min(f[i-1],query(1,minn,maxn,a[i]));
		q[i]={a[i+1],f[i]};
		modify(1,minn,maxn,i);
	}
	cout<<f[n];
	return 0;
}
```
