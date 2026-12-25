考试原题，耶！

一个询问本质上是找点 $P_{j}$ 满足它在射线 $P_{i-1}P_{i}$ 上方，这个问题我们是可以二分的。

具体而言：二分一个区间 $[i+2,n]$ 时判断是否有点在其上方。考虑检查，我们发现可以维护区间内的上凸包，然后二分斜率来找到斜率第一个大于当前射线的折线是否在其上方。

外层二分加上内层二分是 $O(\log^3 n)$ 的，需要优化。很常见的思路就是把外层二分改成线段树二分，然后优化至 $O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+5;
struct Point{
	int x,y;
	Point operator-(const Point &tlh)const{
		return (Point){x-tlh.x,y-tlh.y};
	}
}a[N],s[N],b[N],st,ed;
int t,n,top,len;
bool cmp(Point x,Point y){
	return x.x<y.x;
}
vector <Point> c[N<<2];
int calc(Point x,Point y){
	return x.x*y.y-y.x*x.y;//交乘 
}
void insert(Point x){
	while(top>1&&calc(s[top]-s[top-1],x-s[top-1])>=0)top--;//可以取等? 
	s[++top]=x;
}
void updata(int x){
	len=top=0;
	for(int i = 0;i < c[x<<1].size();i++)b[++len]=c[x<<1][i];
	for(int i = 0;i < c[x<<1|1].size();i++)b[++len]=c[x<<1|1][i];
	sort(b+1,b+1+len,cmp);
	for(int i = 1;i <= len;i++)insert(b[i]);
	for(int i = 1;i <= top;i++)c[x].push_back(s[i]);
}
void build(int x,int l,int r){
	c[x].clear();
	if(l==r){
		c[x].push_back(a[l]);
		return;
	}int mid=(l+r)>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);updata(x);
}

bool check(int x)
{
	int l = 0,r = c[x].size()-1,ans=-1;Point tlh=ed-st;
	while(l<=r){
		int mid=(l+r)>>1;
		if(!mid||calc(tlh,c[x][mid-1]-st)<calc(tlh,c[x][mid]-st)){
			ans=mid;
			l=mid+1;
		}
		else r=mid-1;
	}
	return calc(tlh,c[x][ans]-st)>0;
}
int query(int x,int l,int r,int s){
	if(s<=l&&!check(x))return 0;
	if(l==r)return l-1;
	int mid=(l+r)>>1;
	if(s<=mid){
		int ans=query(x<<1,l,mid,s);
		if(ans)return ans;
	}
	return query(x<<1|1,mid+1,r,s);
}
void work(){
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i].x >> a[i].y;
	build(1,1,n);
	for(int i = 1;i < n-1;i++){
		st=a[i],ed=a[i+1];
		cout << query(1,1,n,i+2) << " ";
	}cout << 0 << "\n";
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> t;
	while(t--)work();	
	return 0;
}
 
  

```

但是，这个题 $n$ 开到 $10^6$ 我们就毫无办法了吗？是假的，请看 VCR。

```
有一个避免二分的做法。考虑对 i=1,2,⋯,n−2 的询问直线 ai,ai+1 离线下来并按照斜率从大到小排序。那么每次在线段树节点中查询的斜率是单调递增的，于是记录一个 px 表示当前斜率下查询 x 的切点位置即可。
```

摘自[这篇题解](https://www.luogu.com.cn/article/exnp29yr)。意思就是说我们在满足询问斜率单调后，在查询时答案下标时单调递增的，所以记录切点位置即可做到均摊 $O(n \log n)$。

挺好的这个做法。
