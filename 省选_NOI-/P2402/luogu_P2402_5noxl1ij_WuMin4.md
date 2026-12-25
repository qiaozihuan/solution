## 题意

给出一个边带权无向图，每个点有一些奶牛和一个牛棚，牛棚有最大容量。奶牛可以同时移动，移动时间为边权。问使得每个点的牛棚都能容纳下该点的奶牛的最小时间为多少。

## 思路

最小时间显然考虑二分答案。发现 $n\le 200$，于是我们可以对原图使用 Floyd 求出任意两点之间的最短距离。

若最小时间为 $t$，则点 $i$ 的奶牛可以移动到满足 $dis_{i,j}\le d$ 的所有 $j$ 点。

于是我们建立二分图模型，设左部点 $i$ 为奶牛，右部点 $j$ 为牛棚。建立超级源汇点 $S,T$，将 $S$ 与 $i$ 连边，容量为牛的数量。$j$ 与 $T$ 连边，容量为牛棚容量。将 $dis_{i,j}\le d$ 的点进行连边，容量无限大。当最大流等于牛的数量时，则代表所有牛可以在 $d$ 的时间内躲进牛棚，否则不能。

注意图存在重边，以及牛可以呆在自己的牛棚里，即 $dis_{i,i}=0$。

## 代码

这里只给出关键部分，其中 `mf` 为最大流。

```cpp
struct node{
	int x,y;
}a[1505];
int n,m,dis[205][205],tot;
bool check(int mid){
	mf::init(2*n);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(dis[i][j]<=mid){
				mf::add(i,n+j,mf::INF);
			}
		}
	}
	for(int i=1;i<=n;i++)
		mf::add(mf::S,i,a[i].x),mf::add(i+n,mf::T,a[i].y);
	return mf::isap()==tot;
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>n>>m;
	memset(dis,0x3f,sizeof(dis));
	for(int i=1;i<=n;i++)
		cin>>a[i].x>>a[i].y,dis[i][i]=0,tot+=a[i].x;
	for(int x,y,d,i=1;i<=m;i++)
		cin>>x>>y>>d,dis[x][y]=dis[y][x]=min(dis[x][y],d);
	for(int k=1;k<=n;k++)
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
				dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
	int l=1,r=1e15,mid,res=1e15+1;
	while(l<=r){
		mid=(l+r)/2;
		if(check(mid)) res=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<(res==1e15+1?-1:res);
	return 0;
}
```

[记录](https://www.luogu.com.cn/record/210361796)
