这种题个人感觉很无聊真的，就是无脑拆绝对值。

一句话题意：对于每个点，我们求离它最远的点的距离减去离它最近的点的距离的最大值，这里距离指曼哈顿距离。

考虑计算两点曼哈顿距离的公式：

$dis(i,j)=|x_i-x_j|+|y_i-y_j|$。

有绝对值我们肯定是需要分类讨论的，$dis(i,j)$ 的取值一共有以下四种情况：

- $x_i-x_j+y_i-y_j$，其中 $x_i\ge x_j,y_i \ge y_j$。

- $x_i-x_j-y_i+y_j$，其中 $x_i \ge x_j,y_i < y_j$。

- $-x_i+x_j+y_i-y_j$，其中 $x_i < x_j,y_i \ge y_j$。

- $-x_i+x_j-y_i+y_j$，其中 $x_i < x_j,y_i < y_j$。

这个东西显然是可以利用数据结构优化的。

首先，我们考虑把点离散化后按 $x$ 坐标为第一关键字，$y$ 坐标为第二关键字从小到大排序。

这样我们就消除了限制 $x_i>x_j$，在此基础上直接分类讨论求一下答案即可，具体就是把和 $j$ 有关的项拉出来做数据结构维护最值，这里推荐树状数组。

同理我们需要倒过来做一遍，与正着同理，式子需要变一下。

实际实现的一些细节：

1.可以用一个结构体存树状数组，维护最大值和最小值。

2.由于我们只需要存前缀和后缀的答案，我们可以维护一个参数 $op$ 表示前缀还是后缀，在维护的时候把 $lowbit$ 乘以这个系数即可，这样就需要维护编号的大小范围了。

代码不到 2k 感觉还行。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5,inf=1e18;
struct Point{
	int x,y,id;
}a[N];
bool cmp(Point x,Point y){
	if(x.x==y.x)return x.y<y.y;
	return x.x<y.x;
}
int n,b[N<<1],len,maxn[N],minn[N],c[N],c1[N];
struct tlh{
	int c[N<<1],d[N<<1],op;
	void clear(){memset(c,0x3f,sizeof(c));memset(d,0xc0,sizeof(d));op=0;}
	void add(int x,int y){for(int i = x;i <= len&&i;i+=(i&(-i))*op)c[i]=min(c[i],y),d[i]=max(d[i],y);}
	int query(int x){int ans=inf;for(;x&&x<=len;x-=(x&(-x))*op)ans=min(ans,c[x]);return ans;}
	int query1(int x){int ans=-inf;for(;x&&x<=len;x-=(x&(-x))*op)ans=max(ans,d[x]);return ans;}
}f,g;int find(int x){return lower_bound(b+1,b+1+len,x)-b;}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i].x >> a[i].y,a[i].id=i,b[++len]=a[i].x,b[++len]=a[i].y;
	sort(b+1,b+1+len);len=unique(b+1,b+1+len)-b-1;
	for(int i = 1;i <= n;i++)a[i].x=find(a[i].x),a[i].y=find(a[i].y);f.clear(),g.clear();f.op=1,g.op=-1;
	sort(a+1,a+1+n,cmp);memset(maxn,0xc0,sizeof(maxn));memset(minn,0x3f,sizeof(minn));
	for(int i = 1;i <= n;i++){
		int id=a[i].id,state=b[a[i].x]+b[a[i].y],state1=b[a[i].x]-b[a[i].y];
		maxn[id]=max(maxn[id],max(state+f.query1(a[i].y),state1+g.query1(a[i].y))); 
		minn[id]=min(minn[id],min(state+f.query(a[i].y),state1+g.query(a[i].y)));
		f.add(a[i].y,-b[a[i].x]-b[a[i].y]),g.add(a[i].y,-b[a[i].x]+b[a[i].y]);
	}
	f.clear(),g.clear();f.op=1,g.op=-1;
	for(int i = n;i >= 1;i--){
		int id=a[i].id,state=-b[a[i].x]+b[a[i].y],state1=-b[a[i].x]-b[a[i].y];
		maxn[id]=max(maxn[id],max(state+f.query1(a[i].y),state1+g.query1(a[i].y))); 
		minn[id]=min(minn[id],min(state+f.query(a[i].y),state1+g.query(a[i].y)));
		f.add(a[i].y,b[a[i].x]-b[a[i].y]),g.add(a[i].y,b[a[i].x]+b[a[i].y]);
	}
	int ans=inf;
	for(int i = 1;i <= n;i++)ans=min(ans,maxn[i]-minn[i]);cout << ans;
	return 0;
}
```
