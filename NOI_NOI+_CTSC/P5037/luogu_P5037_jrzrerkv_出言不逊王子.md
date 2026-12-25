因为你不能同时出现在两个相同数的倍数的房间，所以你每次移动到的房间编号必须和你当前所在的房间编号互质。

所以我们如果建图，那么每个点只能往与其编号互质的点连边。

建完边跑一趟最短路就好。

但是注意到边权是点权，所以我们考虑把点权加到每个点的状态里面，每次选择当前时间最短的点进行松弛即可。

```cpp
#include<bits/stdc++.h>
#define fs(i,x,y,z) for(int i=x;i<=y;i+=z)
#define ft(i,x,y,z) for(int i=x;i>=y;i+=z)
#define ll long long
#define ull unsigned long long
#define db double
#define ms(a,b) memset(a,b,sizeof(a))
#define sz(a) sizeof(a)
#define pii pair<int,int>
using namespace std;
const int rw[]={-1,0,1,0,-1,1,-1,1},cl[]={0,1,0,-1,-1,1,1,-1};
const int N=4505,inf=0x3f3f3f3f;
inline int read(){
	int date=0,w=1;char c=0;
	while(c<'0'||c>'9'){if(c=='-')w=-1;c=getchar();}
	while(c>='0'&&c<='9'){date=date*10+c-'0';c=getchar();}
	return date*w;
}
vector<int> e[N]; 
int t,n,a[N],dis[N],s,p;
priority_queue<pii,vector<pii>,greater<pii>> q;
void mian(){
	s=read(),p=read();
	fs(i,1,n,1) a[i]=read();
	ms(dis,0x3f);dis[s]=0;
	q.push({a[s],s});while(!q.empty()){
		pii now=q.top();q.pop();
		int u=now.second,dist=now.first;
		if(dist-a[u]!=dis[u]) continue;
		for(auto v:e[u]){
			if(dis[v]>dist){
				dis[v]=dist;
				if(v==p) return void(printf("%d\n",dis[v]));
				q.push({dis[v]+a[v],v}); 
			}
		} 
	}
}
signed main(){
	t=read(),n=read();
	fs(i,2,n-1,1) fs(j,i+1,n,1) if(__gcd(i,j)==1) e[i].push_back(j),e[j].push_back(i);
	while(t--) mian();
	return 0;
}
//每个点的点权+1是边权 
```
