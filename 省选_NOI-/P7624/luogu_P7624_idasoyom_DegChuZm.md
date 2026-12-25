邪恶 wx 关我电脑，害的今天才能写完这题。
### sol
不大于不小于直接前缀和完转化成差分约束。

设 $d_1=0$，环的长度为 $x$。

那么就有如下关系式：

$d_{i+1}-d_i \geq 1$

$d_n \leq x-1 \to d_n-d_1 \leq x-1$

不小于：

$s<t$ 时有 $d_t-d_s \geq l$

$s>t$ 时有 $d_t-d_s \geq l-x$

不大于：

$s<t$ 时有 $d_t-d_s \leq l$

$s>t$ 时有 $d_t-d_s \leq l-x$

现在可以差分约束建个边，然后现在你会发现我们要求得就是 $x$ 的取值范围。

考虑二分 $x$ 的取值端点，带进去跑的话没负环肯定就是一组解，这个时候根据你现在跑的是左右端点跳就完了。 

有负环的话，根据我们前文的式子肯定会得到负环上的边权和长这样一个形式：

$k \cdot mid + b < 0$ 其中 $k$ 和 $b$ 都是常数，$mid$ 是你二分的长度。

$k<0$ 时 $mid$ 要更小才可能使 $k \cdot mid + b > 0$。

$k>0$ 时 $mid$ 要更大才可能使 $k \cdot mid + b > 0$。 

$k=0$ 就无解了，但题目保证了没有无解。  

注意建超级源点，没保证联通。

以及你跑出来负环后往回跳可能要跳一会才到负环上，所以跑出负环后要先找一下负环，不然 t 飞了。

### code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,head[1001],dis[1001],vis[1001],lst[1001],tot[1001],bk[1001],opt,x,y,z,st,cnt;
struct dcz{
	int nex,to,val1,val2; 
}a[10001];
void add(int x,int y,int z1,int z2){
	a[++cnt].nex=head[x];
	a[cnt].to=y;
	a[cnt].val1=z1;
	a[cnt].val2=z2;
	head[x]=cnt;
}
int dfs(int x){
	int u=x,val=0;
	memset(vis,0,sizeof vis);
	do{
		vis[u]=1;
		u=lst[u];
	}while(!vis[u]);
	x=u;
	do{
		val+=bk[u];
		u=lst[u];
	}while(u!=x);
	return val>0?1:-1;
}
int solve(int mid){
	queue<int> q;
	for(int i=1;i<=n+1;i++) dis[i]=0x3f3f3f3f3f3f3f3f,vis[i]=lst[i]=tot[i]=0;
	dis[st]=0,tot[st]=vis[st]=1;q.push(st);
	while(q.size()){
		int u=q.front();q.pop();
		vis[u]=0;
		for(int i=head[u];i;i=a[i].nex){
			int v=a[i].to,w1=a[i].val1,w2=a[i].val2;
			if(dis[v]>dis[u]+w1+w2*mid){
				dis[v]=dis[u]+w1+w2*mid;
				lst[v]=u,bk[v]=w2;
				if(!vis[v]){
					vis[v]=1,tot[v]++,q.push(v);
					if(tot[v]>n+1) return dfs(v);
				}
			}
		}
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen("subway3.in","r",stdin);
	cin>>n>>m;
	st=n+1;
	for(int i=1;i<=n;i++){
		add(i+1,i,-1,0);
		add(st,i,0,0);
	}
	add(1,n,-1,1);
	for(int i=1;i<=m;i++){
		cin>>opt>>x>>y>>z;
		if(opt==1){
			if(x<y) add(y,x,-z,0);
			else add(y,x,-z,1);
		}
		else{
			if(x<y) add(x,y,z,0);
			else add(x,y,z,-1);
		}
	}
	int ansl=0,ansr=0;
	int l=1,r=1e13;
	while(l<=r){
		int mid=l+r>>1,f=solve(mid);
		if(!f) ansl=mid,r=mid-1;
		else if(f==1) l=mid+1;
		else r=mid-1;
	}
	l=1,r=1e13;
	while(l<=r){
		int mid=l+r>>1,f=solve(mid);
		if(!f) ansr=mid,l=mid+1;
		else if(f==1) l=mid+1;
		else r=mid-1;
	}
	if(ansr>=(long long)1e13-10) cout<<-1,exit(0);
	cout<<ansr-ansl+1;
	return 0;
}
```
