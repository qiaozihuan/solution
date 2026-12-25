模拟赛 T2。当时获得了 0 分。

---

首先需要枚举凸多边形最下面的点 $O$，然后按照每个点和 $O$ 连线的极角的顺序做 dp，设 $f_{i,j}$ 表示这个点为 $j$，上一个点为 $i$（为了确定 $k$ 的范围），则转移 $f_{i,j}+sum(O,i,j)\to f_{j,k}$，其中$sum$ 为三角形内的点权和。于是做到了 $O(n^4)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/p34ltzt5.png)

然后有一个优化 ：对于每个点 $j$，可以发现若 $k$ 按极角的顺序枚举，$i$ 在极角顺序下是一个前缀。于是可以双指针。复杂度 $O(n^3)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/e3rl4wv2.png)

然后我们就要解决这个问题：统计一个三角形内的点权和 $sum$。

首先，可以先把所有点平移到第一象限。然后需要保证原点不在任意两点的直线上，否则分类讨论很麻烦。这个可以通过枚举 $x$ 坐标的平移量确定，最多平移 $O(n^2)$ 次即可满足要求。

然后预处理 $w(I,K)$ 为 $△IOK$ 内的点的权值和。可以直接枚举 $J$，则 $J$ 一定被夹在 $\angle IOK$ 中，且 $S_{△IOJ}+S_{△JOK}<S_{△IOK}$（任意三点不共线），通过叉积可以判断。这部分复杂度 $O(n^3)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/oi6re4mx.png)

然后一个三角形就可以有两种情况，都分别可以写成 $w$ 的形式：
- 对于左图，$sum(I,J,K)=w(I,K)-w(I,J)-w(J,K)$；
- 对于右图，$sum(I,J,K)=w(I,J)+w(J,K)-w(I,K)$。

需要考虑 $I,J,K$ 三点重复的贡献和被抵消的贡献。

![](https://cdn.luogu.com.cn/upload/image_hosting/lsheg0an.png)

以每个点为原点的极角顺序可以预处理。于是我们就解决了这道题，复杂度 $O(n^3)$。

感觉细节很多。
:::info[代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
struct dat{ll x,y,h;}c[305];
int n,id[305][305],Q,X,Y;
ll f[305][305],w[305][305],ans=-9e18,cha[305][305];
bool cmp(int u,int v){
	if(u==Q||v==Q)return u==Q;
	dat a=c[u],b=c[v];
	if(a.x==X&&a.y<Y)return 1;
	if(b.x==X&&b.y<Y)return 0;
	if((a.x>X)^(b.x>X))return a.x>X;
	return (a.x-X)*(b.y-Y)>=(b.x-X)*(a.y-Y);
}
ll sum(int i,int j,int k){
	#define S(i,j) if(cha[i][j]<0)swap(i,j);
	S(i,j)S(j,k)S(i,j)
	if(cha[i][j]+cha[j][k]<cha[i][k])
		return w[i][k]-w[i][j]-w[j][k]+c[i].h+2*c[j].h+c[k].h;
	return w[i][j]+w[j][k]-w[i][k]+c[i].h-c[j].h+c[k].h;
}
void upd(ll &x,ll y){x=max(x,y);}
int ok[305];
bool ni(int i,int j){//i->j是否为逆时针,不允许相同点
	return i!=j&&(c[i].x-X)*(c[j].y-Y)>=(c[j].x-X)*(c[i].y-Y);}
void chk(){
	memset(f,-0x3f,sizeof f);//f[i][j]:上一个i这个j
	F(i,2,n){ll x=id[Q][i];
		F(j,i+1,n)f[x][id[Q][j]]=sum(Q,x,id[Q][j]);
	}
	memset(ok,0,sizeof ok);F(i,1,n)if(i!=Q&&c[i].x>=X)ok[i]=1;
	F(jx,2,n){
		ll j=id[Q][jx];
		if(!ok[j])continue;ok[j]=2;
		vector<int> a,b;//a->b
		int p=2;while(id[j][p]!=Q)p++;
		#define I {ll i=id[j][ix];\
			if(ok[i]==2)a.push_back(i);if(ok[i]==1)b.push_back(i);}
		F(ix,p+1,n)I F(ix,2,p-1)I
		p=0;ll w=-9e18;
		X=c[j].x,Y=c[j].y;
		for(ll k:b){
			while(p<a.size()&&ni(k,a[p]))upd(w,f[a[p]][j]),p++;
			f[j][k]=max(f[j][k],w+sum(Q,j,k)-c[j].h-c[Q].h);
		}
	}F(i,1,n)F(j,1,n)ans=max(ans,f[i][j]);
}
void init(){
	while(1){
		F(i,1,n)F(j,1,n)
			if(i!=j&&c[i].x*c[j].y==c[i].y*c[j].x)goto Z;
		return;
		Z:;
		F(i,1,n)c[i].x++;
	}
}
int main(){
	cin>>n;F(i,1,n)cin>>c[i].x>>c[i].y>>c[i].h,c[i].x+=1e9+1,c[i].y+=1e9+1;
	init();
	F(i,1,n)F(j,1,n)cha[i][j]=c[i].x*c[j].y-c[j].x*c[i].y;
	F(i,1,n)F(j,1,n)F(k,1,n){//j->(i,k)
		ll x=cha[i][j],y=cha[j][k],z=cha[i][k];
		if(x>=0&&y>=0&&x+y<=z)
			if(x||y||c[j].x<=max(c[i].x,c[k].x))
				w[i][k]+=c[j].h;
	}F(i,1,n){
		F(j,1,n)id[i][j]=j;
		Q=i,X=c[i].x,Y=c[i].y;sort(id[i]+1,id[i]+n+1,cmp);
	}
	F(i,1,n)Q=i,X=c[i].x,Y=c[i].y,chk();
	cout<<ans;return 0;
}
```
:::
