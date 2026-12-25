第一眼：什么 bfs 板题，这也紫？第二眼：$s$ 是不是有点太大了？

这道题暴力肯定是无法通过的，可以到达的点预计有 $s^2$ 个，直接爆炸。

但是我们发现无论 $s$ 有多大，障碍物的位置始终是比较小的。

那么我们可以先尝试暴力跑出 $-1001\le x\le 1001$，$-1001\le y\le 1001$ 的答案，而我们发现这个矩形边界上是没有障碍的，因此我们尝试直接通过到达边界的距离计算答案。

我们可以把矩形之外的平面分为 $8$ 个部分，和矩形构成一个类似九宫格的图形，其中四个区域和矩形有一条公共边，另外四个没有公共边。

我们先考虑有公共边的区域，以左边的区域举例，假设到达矩形左侧边上 $y$ 坐标为 $i$ 的点的最小距离为 $dis_i$。

我们发现，对于矩形左侧，$y$ 坐标为 $i$ 的点 $(x,i)$，到达原点的最短距离一定为 $dis_i+(1001-x)$，也就是先走到 $(-1001,i)$ 这个点，再走到原点，因此，可以直接计算得到。

再考虑没有公共边的区域，以左上的区域举例。

和到达矩形左侧的点类似的，左上区域的点到达原点的最短路径为先走到 $(-1001,1001)$ 这个点，再走到原点，对于 $(-1001-i,1001+j)$，最小距离为 $i+j+dis$，其中 $dis$ 为到达左上角的最短距离。

这一部分我们可以想到，到达左上角距离为 $x$ 的点有 $x-1$ 个，所以我们直接枚举 $x$，判断 $x+dis$ 的奇偶性，然后统计即可。

最后的时间复杂度为 $O(s)$，可以通过此题。

但是，我们发现其实左上区域也可以 $O(1)$ 求解，对于 $x=2k$ 的情况，$x+dis$ 的奇偶性相同，所以我们可以直接等差数列求和即可，时间复杂度是一个常数的，因此可以写作 $O(1)$，因为 bfs 和统计的时间复杂度都与 $s$ 无关。

```c++
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("------------------------------")
namespace FastIO{
	inline int read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a=a*f;
	}
	inline int read(){
		char c=getchar();
		int f=1,a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a*f;
	}
	inline void write(ll x){
		if(x<0)putchar('-'),x=-x;
		std::stack<int>st;
		do{
		   st.push(x%10);
		   x/=10;
		}while(x);
		while(!st.empty())putchar(st.top()+'0'),st.pop();
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int tag=1001,inf=0x3f3f3f3f,dx[]={1,-1,0,0},dy[]={0,0,1,-1};
int b,s,x;
ll ans1,ans2;
int dis[2005][2005];
bool mp[2005][2005],vis[2005][2005];
queue<pii>q;
signed main(){
	read(b),read(s);
	for(int i=1,x,y;i<=b;i++){
		read(x),read(y);
		mp[x+tag][y+tag]=1;
	}
	q.push({tag,tag});
	memset(dis,0x3f,sizeof(dis));
	dis[tag][tag]=0;
	while(!q.empty()){
		pii tmp=q.front();
		q.pop();
		if(vis[tmp.fi][tmp.se])continue;
		vis[tmp.fi][tmp.se]=1;
		if(dis[tmp.fi][tmp.se]==s)continue;
		for(int i=0,xx,yy;i<4;i++){
			xx=tmp.fi+dx[i];
			yy=tmp.se+dy[i];
			if(xx<0||xx>2000)continue;
			if(yy<0||yy>2000)continue;
			if(mp[xx][yy])continue;
			if(vis[xx][yy])continue;
			dis[xx][yy]=dis[tmp.fi][tmp.se]+1;
			q.push({xx,yy});
		}
	}
	for(int i=0;i<=2000;i++){
		for(int j=0;j<=2000;j++){
			if(dis[i][j]>s)continue;
			if(dis[i][j]&1)ans1++;
			else ans2++;
		}
	}

	for(int i=0;i<=2000;i++){
		if(dis[0][i]>s)continue;
		ll x=s-dis[0][i];
		ans1+=x/2;
		ans2+=x/2;
		if(dis[0][i]&1){
			//偶/奇/偶......
			if(x&1)ans2++;
		}else{
			//奇/偶/奇......
			if(x&1)ans1++;
		}
	}	
	for(int i=0;i<=2000;i++){
		if(dis[2000][i]>s)continue;
		ll x=s-dis[2000][i];
		ans1+=x/2;
		ans2+=x/2;
		if(dis[2000][i]&1){
			//偶/奇/偶......
			if(x&1)ans2++;
		}else{
			//奇/偶/奇......
			if(x&1)ans1++;
		}
	}	
	for(int i=0;i<=2000;i++){
		if(dis[i][0]>s)continue;
		ll x=s-dis[i][0];
		ans1+=x/2;
		ans2+=x/2;
		if(dis[i][0]&1){
			//偶/奇/偶......
			if(x&1)ans2++;
		}else{
			//奇/偶/奇......
			if(x&1)ans1++;
		}
	}
	for(int i=0;i<=2000;i++){
		if(dis[i][2000]>s)continue;
		ll x=s-dis[i][2000];
		ans1+=x/2;
		ans2+=x/2;
		if(dis[i][2000]&1){
			//偶/奇/偶......
			if(x&1)ans2++;
		}else{
			//奇/偶/奇......
			if(x&1)ans1++;
		}
	}
	//dis[0][0]
	//dis[0][4000]
	//dis[4000][0]
	//dis[4000][4000]
	if(dis[0][0]<s){
		ll x=s-dis[0][0];
		if(x&1){
			if(dis[0][0]&1){
				ans1+=(x-1)*(x-1)/4;
				ans2+=(x+1)*(x-1)/4;
			}else{
				ans1+=(x+1)*(x-1)/4;
				ans2+=(x-1)*(x-1)/4;
			}
		}else{
			if(dis[0][0]&1){
				ans1+=x*x/4;
				ans2+=x*(x-2)/4; 
			}else{
				ans1+=x*(x-2)/4;
				ans2+=x*x/4; 
			}
		}
	}
	if(dis[0][2000]<s){
		ll x=s-dis[0][2000];	
		if(x&1){
			if(dis[0][2000]&1){
				ans1+=(x-1)*(x-1)/4;
				ans2+=(x+1)*(x-1)/4;
			}else{
				ans1+=(x+1)*(x-1)/4;
				ans2+=(x-1)*(x-1)/4;
			}
		}else{
			if(dis[0][2000]&1){
				ans1+=x*x/4;
				ans2+=x*(x-2)/4; 
			}else{
				ans1+=x*(x-2)/4;
				ans2+=x*x/4; 
			}
		}
	}
	if(dis[2000][0]<s){
		ll x=s-dis[2000][0];
		if(x&1){
			if(dis[2000][0]&1){
				ans1+=(x-1)*(x-1)/4;
				ans2+=(x+1)*(x-1)/4;
			}else{
				ans1+=(x+1)*(x-1)/4;
				ans2+=(x-1)*(x-1)/4;
			}
		}else{
			if(dis[2000][0]&1){
				ans1+=x*x/4;
				ans2+=x*(x-2)/4; 
			}else{
				ans1+=x*(x-2)/4;
				ans2+=x*x/4; 
			}
		}
	}
	if(dis[2000][2000]<s){
		ll x=s-dis[2000][2000];
		if(x&1){
			if(dis[2000][2000]&1){
				ans1+=(x-1)*(x-1)/4;
				ans2+=(x+1)*(x-1)/4;
			}else{
				ans1+=(x+1)*(x-1)/4;
				ans2+=(x-1)*(x-1)/4;
			}
		}else{
			if(dis[2000][2000]&1){
				ans1+=x*x/4;
				ans2+=x*(x-2)/4; 
			}else{
				ans1+=x*(x-2)/4;
				ans2+=x*x/4; 
			}
		}
	}
	write(ans2),Spa,write(ans1);
}
```
