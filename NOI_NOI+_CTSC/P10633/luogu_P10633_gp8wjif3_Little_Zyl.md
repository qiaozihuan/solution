## 思路

KDT 板子题。

将下标看做 $x$ 坐标，所对应的值看做 $y$ 坐标，于是问题转化为求平面上有多少点与某个点的曼哈顿距离 $\le k$ 。

在 2DT 的每个矩形上维护它的上下左右边界及它所包含的点的个数。询问到某个矩形时若与该点的最**近**距离大于 $k$ 则返回 $0$；若与该点的最**远**距离大于 $k$ 则返回此矩形所包含的点的个数；不满足以上两个条件之一就继续递归。

因为需要动态加点且不需要删点，使用二进制分组即可。

时间复杂度 $O(n \sqrt{n})$，劣于 CDQ 做法，但是更好写，也更好想。（不需要曼哈顿转切比雪夫又转三维偏序等一大堆东西）

## 完整代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
struct Point{int x,y;};
bool cmpx(Point i,Point j){return i.x<j.x;}
bool cmpy(Point i,Point j){return i.y<j.y;}
struct KD_Tree{
	#define mid ((l+r)>>1)
	int n,rt[22],lc[N],rc[N];
	int xl[N],xr[N],yl[N],yr[N],tr[N];
	Point p[N];
	int dis(Point a,Point p){return abs(a.x-p.x)+abs(a.y-p.y);}
	int mindis(Point a,int u){return max(xl[u]-a.x,0)+max(a.x-xr[u],0)+max(yl[u]-a.y,0)+max(a.y-yr[u],0);}
	int maxdis(Point a,int u){return max(abs(a.x-xl[u]),abs(a.x-xr[u]))+max(abs(a.y-yl[u]),abs(a.y-yr[u]));}
	int query(int u,Point a,int k){
		if(!u||mindis(a,u)>k)return 0;
		if(maxdis(a,u)<=k)return tr[u];
		return (dis(a,p[u])<=k)+
		query(lc[u],a,k)+query(rc[u],a,k);
	}
	int query(Point a,int k){
		int ans=0;
		for(int i=0;i<20;i++)ans+=query(rt[i],a,k);
		return ans;
	}
	void pushup(int u){
		xl[u]=xr[u]=p[u].x,yl[u]=yr[u]=p[u].y,tr[u]=1;
		if(lc[u])xl[u]=min(xl[u],xl[lc[u]]),xr[u]=max(xr[u],xr[lc[u]]),yl[u]=min(yl[u],yl[lc[u]]),yr[u]=max(yr[u],yr[lc[u]]),tr[u]+=tr[lc[u]];
		if(rc[u])xl[u]=min(xl[u],xl[rc[u]]),xr[u]=max(xr[u],xr[rc[u]]),yl[u]=min(yl[u],yl[rc[u]]),yr[u]=max(yr[u],yr[rc[u]]),tr[u]+=tr[rc[u]];
	}
	int build(int l,int r){
		if(l>r)return 0;
		if(l==r)return lc[l]=rc[l]=0,pushup(l),l;
		nth_element(p+l,p+mid,p+r+1,rand()%2?cmpx:cmpy);
		lc[mid]=build(l,mid-1),rc[mid]=build(mid+1,r);
		return pushup(mid),mid;
	}
	void insert(Point a){
		p[++n]=a;int l=n;
		for(int i=0;i<20;i++)
			if(!rt[i]){rt[i]=build(l,n);break;}
			else rt[i]=0,l-=(1<<i);
	}
	#undef mid
}kdt;
int n,m,a[N];
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0),srand(time(0));
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i],kdt.insert({i,a[i]});
	string s;
	for(int i=1,x,k;i<=m;i++){
		cin>>s>>x>>k;
		if(s[0]=='Q')cout<<kdt.query({x,a[x]},k)<<"\n";
		else a[x]=k,kdt.insert({x,k});
	}
	return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/269969695)
