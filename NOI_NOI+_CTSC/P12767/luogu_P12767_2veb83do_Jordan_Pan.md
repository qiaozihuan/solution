## 0

直接被常数大手子吓哭了，卡了两天，结果最耗时的是访问 $300\times300\times300$ 的数组。

同类题目推荐：CF1326G。

## 1

最优化的对象是凸包。题目保证了无三点共线，考虑对其进行三角剖分，整个凸包的内部价值和可以拆成所有凸包上的边 $(u,v)$ 与一个凸包上固定的点 $x$ 组成的三角形的内部价值和，记为 $W_{\triangle xuv}$。

如果直接枚举其余点是否在三角形内，复杂度为 $O(n^4)$。但我们可以优化，记原点为 $O$，这个值可以通过预处理所有的 $W_{\triangle Ouv}$，通过简单的分讨，割补得到。

我的割补的具体方法是，先把所有点平移到第一象限，然后随机移动直到没有线经过 $O$，这样就省去了一大堆东西了。然后不妨令三个点按照极角排序依次为 $A,B,C$，判断 $B$ 是否在 $\triangle OAC$ 的外面，如果是，返回 $W_{\triangle OAB}+W_{\triangle OBC}-W_{\triangle OAC}$，否则这里 $B$ 的价值被重复计算，返回 $W_{\triangle OAC}-W_{\triangle OAB}-W_{\triangle OBC}-val_B$。

暴力预处理只需要枚举 $(u,v)$ 和枚举其它所有点是否在三角形内，复杂度为 $O(n^3)$。

考察在单个凸包上，沿着凸包的边缘逆时针走的过程，其邻边与 $x$ 正半轴的夹角（即 atan2 的值）单调不降。

枚举凸包的最高点 $x$，把所有的 $O(n^2)$ 条转移边，按照其 atan 值从小到大排序，依次尝试从 $u$ 转移到 $v$，这样就可以走遍所有凸包。

记 $f_u$ 为当前走到了点 $u$，凸包价值和为 $f_u$，转移为简单的 $f_v\gets f_u+W_{\triangle xuv}$。我使用了 $f_{u,0/1}$ 规避凸包只有两个点的情况。

## 2

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();bool op=0;
	for(;ch<'0'||ch>'9';ch=gc())
		if(ch=='-')op=1;
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
	if(op)x=-x;
}
std::mt19937 Rnd(std::chrono::steady_clock::now().time_since_epoch().count());
int Get(int n){return Rnd()%n+1;}
constexpr int _=305;
void Max(long long &x,long long y){x<y&&(x=y);}
int n;double z[_][_],zz[_];
long long r[_][_];
std::vector<std::pair<int,int> >h;
struct node{int x,y,v;}a[_];
bool chk(int x,int y){
	for(int i=1;i<n;++i)for(int j=i+1;j<=n;++j)
		if(1ll*(a[j].y+y)*(a[i].x+x)==1ll*(a[i].y+y)*(a[j].x+x))return 0;
	return 1;
}
bool b(int i,int j,int k){
	return 1ll*(a[j].y-a[i].y)*(a[k].x-a[i].x)<1ll*(a[j].x-a[i].x)*(a[k].y-a[i].y);
}
long long calc(int i,int j,int k){
	if(zz[i]>zz[j])std::swap(i,j);
	if(zz[j]>zz[k])std::swap(j,k);
	if(zz[i]>zz[j])std::swap(i,j);
	long long val=r[i][j]+r[j][k]-r[i][k];
	if(b(i,k,j))val=-val-a[j].v;
	return val;
}
void init(){
	a[0]={0,0,0};int x=0,y=0;
	for(;!chk(x,y);x=Get(n+n),y=Get(n+n));
	for(int i=1;i<=n;++i)a[i].x+=x,a[i].y+=y;
	for(int i=1;i<=n;++i)zz[i]=atan2(a[i].y,a[i].x);
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)if(i^j){
		z[i][j]=atan2(a[j].y-a[i].y,a[j].x-a[i].x);
		h.push_back({i,j});
	}
	std::sort(h.begin(),h.end(),[](auto A,auto B){
		return z[A.first][A.second]<z[B.first][B.second];
	});
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)if(i^j&&zz[j]>zz[i]){
		for(int k=1;k<=n;++k)if(b(i,j,k)&&zz[k]>zz[i]&&zz[j]>zz[k])r[i][j]+=a[k].v;
		r[j][i]=r[i][j];
	}
}
long long f[_][2],g[_][_],ans;
int main(){
	rd(n);
	int bx=2e9,by=2e9;
	for(int i=1;i<=n;++i){
		rd(a[i].x),rd(a[i].y),rd(a[i].v);
		bx=std::min(bx,a[i].x);
		by=std::min(by,a[i].y);
	}
	for(int i=1;i<=n;++i)a[i].x-=bx-1,a[i].y-=by-1;
	init();
	ans=-1e18;
	for(int i=1;i<=n;++i){
		memset(g,234,sizeof g);
		for(int j=1;j<=n;++j)if(j^i&&a[j].y<=a[i].y){
			for(int k=1;k<=n;++k)if(i^k&&j^k&&a[k].y<=a[i].y&&!b(i,j,k))
				g[k][j]=calc(i,j,k);
		}
		memset(f,234,sizeof f);f[i][0]=0;
		for(auto pr:h){
			int u=pr.first,v=pr.second;
			long long val=a[v].v;
			if(u^i&&v^i)val+=g[u][v];
			if(u==i)Max(f[v][0],val);
			else if(v==i)Max(f[v][1],f[u][1]+val);
			else Max(f[v][1],std::max(f[u][0],f[u][1])+val);
		}
		Max(ans,f[i][1]);
	}
	printf("%lld\n",ans);
	// printf("%d\n",clock());
}
```
:::
