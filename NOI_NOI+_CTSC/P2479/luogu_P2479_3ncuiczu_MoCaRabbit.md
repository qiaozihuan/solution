此题首先考虑把距离公式的绝对值拆了。

可以通过初一数学的拆绝对值常规方法，**分类讨论**。

OK，现在没有绝对值了，这个公式变成了 $(x_i-x_j)+(y_i-y_j)$，其他情况同理。

对于询问一个点 $i$ 的答案，化为 $(x_i+y_i)-(x_j+y_j)$，因为 $i$ 始终相等，所以使距离最小只用使 $(x_j+y_j)$ 最大，距离最大的情况同理。

然后，因为拆了绝对值，需要使 $x_i>x_j$，$y_i>y_j$。

很熟悉是吧，二维偏序，直接先对 $x$ 排序，再做个归并排序。

然后在归并中用树状数组统计 $(x_j+y_j)$ 的最大值就行了，注意特判不存在这个点的情况。

还要对 $y$ 离散化来统计树状数组。

做四遍 CDQ 即可，这里常数有点大。

因为要做四遍，所以说，建议不要用树套树，和用 `unordered_map` 维护树状数组。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
struct node{
	int x,y,_y,ans1,ans2;
}a[100010];
int b[100010];
bool operator < (node x,node y){return x.x<y.x;}
bool cmp(node x,node y){return x.y<y.y;}
bool operator <= (node x,node y){return x.y<=y.y;}
int c[100010];
inline int lowbit(int x){
	return x&-x;
}
inline void update(int x,int v){
	while(x<=1e5) c[x]=max(c[x],v),x+=lowbit(x);
}
inline void clear(int x){
	while(x<=1e5) c[x]=0,x+=lowbit(x);
}
inline int ask(int x){
	int ans=0;
	while(x) ans=max(ans,c[x]),x-=lowbit(x);
	return ans;
}
int d[100010];
inline void updated(int x,int v){
	while(x<=1e5) d[x]=min(d[x],v),x+=lowbit(x);
}
inline void cleard(int x){
	while(x<=1e5) d[x]=1e10,x+=lowbit(x);
}
inline int askd(int x){
	int ans=1e10;
	while(x) ans=min(ans,d[x]),x-=lowbit(x);
	return ans;
}
inline void cdq(int l,int r){
	if(l==r) return;
	int mid=l+r>>1;
	cdq(l,mid),cdq(mid+1,r);
	int i=l,j=mid+1;
	while(i<=mid && j<=r)
		if(a[i]<=a[j]) update(a[i]._y,a[i].x+a[i].y),updated(a[i]._y,a[i].x+a[i].y),i++;
		else{
			int qp=ask(a[j]._y);
			if(qp) a[j].ans2=min(a[j].ans2,a[j].x+a[j].y-qp);
			qp=askd(a[j]._y);
			if(qp!=1e10) a[j].ans1=max(a[j].ans1,a[j].x+a[j].y-qp);
			j++;
		}
	while(j<=r){
		int qp=ask(a[j]._y);
		if(qp) a[j].ans2=min(a[j].ans2,a[j].x+a[j].y-qp);
		qp=askd(a[j]._y);
		if(qp!=1e10) a[j].ans1=max(a[j].ans1,a[j].x+a[j].y-qp);
		j++;
	}
	i=l,j=mid+1;
	while(i<=mid && j<=r)
		if(a[i]<=a[j]) clear(a[i]._y),cleard(a[i]._y),i++;
		else j++;
	sort(a+l,a+r+1,cmp);
}
signed main() {
	memset(d,0x3f,sizeof d);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].y,b[i]=a[i].y,a[i].ans1=0,a[i].ans2=1e10,a[i].x++,a[i].y++;
	sort(b+1,b+n+1);
	int tot=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++) a[i]._y=lower_bound(b+1,b+tot+1,a[i].y)-b;
	sort(a+1,a+n+1);
	cdq(1,n);
	for(int i=1;i<=n;i++) a[i].x=1e9-a[i].x+1;
	sort(a+1,a+n+1);
	cdq(1,n);
	for(int i=1;i<=n;i++) a[i].y=1e9-a[i].y+1,b[i]=a[i].y;
	sort(b+1,b+n+1);
	tot=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++) a[i]._y=lower_bound(b+1,b+tot+1,a[i].y)-b;
	sort(a+1,a+n+1);
	cdq(1,n);
	for(int i=1;i<=n;i++) a[i].x=1e9-a[i].x+1;
	sort(a+1,a+n+1);
	cdq(1,n);
	int ans=1e10;
	for(int i=1;i<=n;i++) ans=min(ans,a[i].ans1-a[i].ans2);
	cout<<ans;
	return 0;
}
```

时间复杂度 $O(n\log^2n)$。
