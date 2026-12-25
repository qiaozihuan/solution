相似了。

在校内训练中因为点的下标写错了导致调了两个小时。

题面感觉就很像差分约束，所以我们往这上面想。

这个环非常不好处理，肯定要先断环为链对吧。

首先假设 $dis_i$ 表示 $i$ 到 $0$ 的距离。环的长度为 $x$。

对于第一种边，如果说 $s<t$，没什么好说的，直接连即可。

若 $s>t$，则有 $dis_s-dis_t\le x-L_i$。

同理，第二种边也这么转化下，就可以转化成若干个形如 $dis_x-dis_y\le w$。

然后就可以差分约束了。

但是这题要求 $x$ 的取值个数，显然 $x$ 能取到的数是连续的。

所以可以用二分答案。

现在难点是判断某个数在答案范围左边还是右边还是包含。

首先包含，即连完边后没有负环。简单。

如果有负环呢？看看负环上，有几个边的权值和 $x$ 有关，如果 $x$ 带来的贡献是正的，那么我就要让 $x$ 变大才能消去负环，否则要减小。如果这个负环和 $x$ 无关就是无解。

比较难调，放个代码参考下。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define reg register
#define db double
#define il inline
using namespace std;
void read(int &x){x=0;int f=1;char c=getchar();while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}x*=f;}
void read(ll &x){x=0;int f=1;char c=getchar();while(c>'9'||c<'0'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9'){x=x*10+c-'0';c=getchar();}x*=f;}
const int N=1005;
int n,m1,m2,m;
vector<ll>g[N],w[N],w2[N];
ll u[N*2],v[N*2],ww[N*2];
ll dis[N],dis2[N];
void add(int u,int v,ll ww,ll ww2){
//	if(ww2==0)
//	cout<<u<<' '<<v<<' '<<ww<<endl;//' '<<ww2<<endl;
	g[u].push_back(v);w[u].push_back(ww);w2[u].push_back(ww2);
}
bool vis[N];
int check(ll x){
	for(int i=1;i<=n;i++)add(i,i-1,-1,0);
	for(int i=1;i<=m1;i++){
		if(u[i]<v[i]){
			add(v[i],u[i],-ww[i],0);
		}else{
			add(v[i],u[i],x-ww[i],1);
		}
	}
	for(int i=m1+1;i<=m1+m2;i++){
		if(u[i]<=v[i]){
			add(u[i],v[i],ww[i],0);
		}else{
			add(u[i],v[i],ww[i]-x,-1);
		}
	}
	add(0,n,x,1);
	add(n,0,-x,-1);
	memset(dis,0x3f3f3f3f,sizeof(dis));dis[0]=0;
	memset(dis2,0,sizeof(dis2));memset(vis,0,sizeof(vis));
	queue<int>q;
	q.push(0);vis[0]=1;
	int cnt[N]={0};
	while(!q.empty()){
		int x=q.front();q.pop();
//		cout<<x<<endl;
		vis[x]=0;
		if(cnt[x]>=n+1){
			for(int i=0;i<=n;i++){
				g[i].clear();w[i].clear();w2[i].clear();
			}
			if(dis2[x]==0){
				puts("-1");exit(0);
			}
			return dis2[x];
		}
		for(int i=0;i<g[x].size();i++){
			ll y=g[x][i],ww=w[x][i];
			if(dis[y]>dis[x]+ww){
				dis[y]=dis[x]+ww;dis2[y]=dis2[x]+w2[x][i];
				if(!vis[y]){
					vis[y]=1;q.push(y);cnt[y]++;
				}
			}
		}
	}
	for(int i=0;i<=n;i++){
		g[i].clear();w[i].clear();w2[i].clear();
	}
	return 0;
}
int main(){
	read(n);read(m);
	for(int op,i=1;i<=m;i++){
		read(op);
		if(op==1){
			m1++;
			read(u[m1]);read(v[m1]);read(ww[m1]);
		}else{
			m2++;
			read(u[m-m2+1]);read(v[m-m2+1]);read(ww[m-m2+1]);
		}
	}
//	cout<<check(100)<<endl;
//	for(int i=1;i<=5;i++)cout<<check(1ll*i)<<endl;
//	for(int i=900;i<=4246;i++)cout<<check(i)<<endl;
//	return 0;
	ll l=1,r=1ll*n*1e9,mid,ans1=0,ans2=-2;
	while(l<=r){
		mid=(l+r)/2;
		int c=check(mid);
		if(c<0){
			r=mid-1;
		}else if(c==0){
			r=mid-1;ans1=mid;
		}else{
			l=mid+1;
		}
	}l=1,r=1ll*n*1e9;
	while(l<=r){
		mid=(l+r)/2;
		int c=check(mid);
		if(c>0){
			l=mid+1;
		}else if(c==0){
			ans2=mid;l=mid+1;
		}else{
			r=mid-1;
		}
	}
//	cout<<ans2<<' '<<ans1<<endl;
	if(ans2==1ll*n*1e9)puts("-1");
	else cout<<ans2-ans1+1;
	return 0;
}
```
