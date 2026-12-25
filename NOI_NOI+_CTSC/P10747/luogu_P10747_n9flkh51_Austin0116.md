# 分析
首先，我们考虑如果题目询问的固定偷的人数是最多能够剩下多少钱怎么办。首先，如果偷 $x$ 给 $y$ 钱比偷 $y$ 给 $x$ 钱优，那么一定有式子 $m_x-p_y \ge m_y-p_x$。移项得 $m_x+p_x \ge m_y+p_y$，所以就可以按照这个标准排序。

我们于是我们可以枚举选 $m$ 的部分和选 $p$ 的部分的分界点，可以用堆来维护前面选 $m$ 的部分的前 $k$ 个最大 $m$，选 $p$ 同理（$k$ 指固定偷 $k$ 个人）

于是我们考虑如何固定偷 $k$ 个人。容易发现答案具有单调性，所以直接二分即可，时间复杂度 $O(n \log ^2 n)$。
# 代码
```cpp
#include <bits/stdc++.h>
#define N 100005
#define ll long long
#define x first
#define y second
using namespace std;
int n,l,r,mid,midd;
pair<int,int> a[N];
ll tmp[N];
priority_queue<int,vector<int>,greater<int>> q;
priority_queue<int> qq;
inline bool ck(int x){
	while(!q.empty()) q.pop();
	while(!qq.empty()) qq.pop();
	ll sum=0,mx=-(ll)2e18;
	for(int i=1;i<=n;i++){
		q.push(a[i].x);
		sum+=a[i].x;
		if((int)q.size()>x){
			sum-=q.top();
			q.pop();
		}
		if((int)q.size()>=x) tmp[i]=sum;
	}//处理选 m 的
	sum=0;
	for(int i=n;i;i--){
		qq.push(a[i].y);//处理选 p 的
		sum+=a[i].y;
		if((int)qq.size()>x){
			sum-=qq.top();
			qq.pop();
		}
		if((int)qq.size()>=x) mx=max(mx,tmp[i-1]-sum);//枚举分界点并更新答案
	}
	return mx>=0;
}
inline bool cmp(pair<int,int> &x,pair<int,int> &y){
	return x.x+x.y>y.x+y.y;
}//排序
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&a[i].x);
	for(int i=1;i<=n;i++) scanf("%d",&a[i].y);
	sort(a+1,a+1+n,cmp);
	r=(n>>1);
	while(l<=r){//二分
		mid=(l+r)>>1;
		if(ck(mid)){
			midd=mid;
			l=mid+1;
		}
		else r=mid-1;
	}
	printf("%d",midd);
	return 0;
}
```
