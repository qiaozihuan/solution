~~整个机房讨论了一节课。~~

第一步二分是显然的，然后考虑后面的步骤。记现在要判定的距离为 $x$。

根据抽屉原理容易发现对于一个点数 $\ge K$ 的连通块，一定存在权值和为 $K$ 的倍数的子集。

于是和一个点连的边数 $\le K$。那么如何找到这些点呢？

注意到这个范围形成了一个半径为 $x$ 的圆。我们将范围扩大到边长为 $2x$ 的正方形。

这个正方形内的点数不一定 $\le K$，但是我们依旧可以暴力枚举正方形内的点并判断，因为正方形内点的上界为 $5K$：

![](https://cdn.luogu.com.cn/upload/image_hosting/nefqg02q.webp?x-oss-process=image/resize,m_lfit,h_270)

具体找到正方形内的点可以 $x$ 方向做一遍扫描线，然后按 $y$ 维护一个 set。

然后我们就找到了**所有**的边。对每个连通块判断一下即可。

具体的判断方法可以看成一个背包，每次加入一个数。而 $K\le 30$，我们可以用**位运算** $O(1)$ 转移 `f|=f<<x`

复杂度 $O(N(K+\log N)\log V)$，其中 $V=2\times 10^{16}$，因为我们可以二分距离的平方。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll rd(){ll x=0;char c=getchar();while(!isdigit(c))c=getchar();
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x;}
struct dat{ll id,x,y,w;}a[50005];
bool operator<(dat u,dat v){return u.y<v.y;}
ll n,m,now;
multiset<dat> se; 
vector<ll> e[50005];
bool vis[50005];
void dfs(ll u){
	vis[u]=1,now|=now<<a[u].w,now|=now>>m;
	for(ll v:e[u])if(!vis[v])dfs(v);
}
bool chk(ll d){ll sq=sqrt(d),p=1;
	se.clear();F(i,1,n)e[i].clear();
	F(i,1,n){
		while(p<=n&&a[p].x<=a[i].x+sq)se.insert(a[p++]);
		se.erase(se.lower_bound(a[i]));
		auto it=se.lower_bound({0,0,a[i].y-sq,0});
		ll cnt=0;
		while(it!=se.end()&&(*it).y<=a[i].y+sq){
			ll j=(*it).id;
			if((a[i].x-a[j].x)*(a[i].x-a[j].x)+(a[i].y-a[j].y)*(a[i].y-a[j].y)<=d){
				cnt++;if(cnt>=m)return 1;
				e[i].push_back(j),e[j].push_back(i);
			}it++;
		}
	}memset(vis,0,sizeof vis);
	F(i,1,n)if(!vis[i]){
		now=1,dfs(i);
		if(now>>m&1)return 1;
	}return 0;
}
int main(){
	n=rd(),m=rd();
	F(i,1,n)a[i].x=rd(),a[i].y=rd(),a[i].w=rd()%m;
	sort(a+1,a+n+1,[](dat a,dat b){return a.x<b.x;});
	F(i,1,n)a[i].id=i;
	ll ql=0,qr=2e16,f=qr;
	while(ql<=qr){
		ll mid=ql+qr>>1;
		if(chk(mid))qr=mid-1,f=mid;else ql=mid+1;
	}
	printf("%.3lf",sqrt(f));return 0;
}
```
