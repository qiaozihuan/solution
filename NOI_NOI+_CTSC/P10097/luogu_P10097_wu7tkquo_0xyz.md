在模拟赛上场切了，但是这题居然没有题解，所以我写一个。

这题可以分成两个部分。我们先推导出 $(i,j)$ 排序后的第 $t$ 个 $w_{i,j}$，再将状态 $(i,j)$ 看成点，向 $(j,w_{i,j})$ 连边，然后就建好了一个 $n^2-n$ 个点的内向基环树森林，同时可以用拓扑排序求出所有环。不难发现 $i$ 是绿点当且仅当存在 $j$ 使 $(i,j)$ 的后继的环上有点 $(i,k)$；$i$ 是蓝点当且仅当所有 $j$ 使 $(i,j)$ 的后继的环上都没有有点 $(i,k)$ 且存在 $j$ 使 $(i,j)$ 的后继有点 $(i,k)$；其余情况 $i$ 是红点。所以，我们建出反图，对每个环用 `bitset` 存储环上的 $i$，从每个环开始向外 dfs，同时给每个点维护一个 `bitset` 表示它后继有哪些 $i$。这两类 `bitset` 综合判断一下就可以求出答案。

接下来是建图。对于固定的 $j$，我们先将其它所有点相对于它逆时针排序，放在 $p,q$ 里。对于不同的 $i$，我们把它到 $j$ 的向量在 $p,q$ 内二分它的位置即可。

时间复杂度 $O(n^2\log n+\frac{n^3}{w})$，空间复杂度 $O(\frac{n^2}{w})$。 

```cpp
#include<bits/stdc++.h>
#define cmp [&](ll u,ll v){return (a[u].y-y)*(a[v].x-x)==(a[v].y-y)*(a[u].x-x)?abs(a[u].x-x)+abs(a[u].y-y)<abs(a[v].x-x)+abs(a[v].y-y):(a[u].y-y)*(a[v].x-x)<(a[v].y-y)*(a[u].x-x);}
using namespace std;
typedef long long ll;
const ll _=1005;
struct o{ll x,y;}a[_];
ll n,t,w[_][_],h[_],v[_*_],d[_*_],op,f[_*_];
vector<ll>e[_*_];
queue<ll>q;
bitset<_>b[_],g[_*_];
void dfs(ll x,ll cl){
	if(b[cl][x/n])h[x/n]|=2;
	if(g[x][x/n])h[x/n]|=1;
	g[x][x/n]=1;
	for(auto y:e[x])
		if(!v[y])g[y]=g[x],dfs(y,cl);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>t;
	for(ll i=1;i<=n;i++)cin>>a[i].x>>a[i].y;
	for(ll i=1;i<=n;i++){
		vector<ll>p,q;
		ll x=a[i].x,y=a[i].y;
		for(ll j=1;j<=n;j++)
			if(j!=i){
				if(a[j].x<a[i].x||a[j].x==a[i].x&&a[j].y<a[i].y)p.push_back(j);
				else q.push_back(j);
			}
		sort(p.begin(),p.end(),cmp);
		sort(q.begin(),q.end(),cmp);
		for(ll j=1,l,r,s;j<=n;j++)
			if(j!=i){
				if(a[j].x<a[i].x||a[j].x==a[i].x&&a[j].y<a[i].y){
					for(l=0,r=q.size()-1,s=q.size();l<=r;){
						ll z=l+r>>1;
						if((a[i].x-a[j].x)*(a[q[z]].y-a[i].y)>=(a[i].y-a[j].y)*(a[q[z]].x-a[i].x))s=z,r=z-1;
						else l=z+1;
					}
					if(s+t<=q.size())w[j][i]=q[s+t-1];
					else if(s+t<n)w[j][i]=p[s+t-1-q.size()];
					else w[j][i]=q[s+t-n];
				}else{
					for(l=0,r=p.size()-1,s=p.size();l<=r;){
						ll z=l+r>>1;
						if((a[i].x-a[j].x)*(a[p[z]].y-a[i].y)>=(a[i].y-a[j].y)*(a[p[z]].x-a[i].x))s=z,r=z-1;
						else l=z+1;
					}
					if(s+t<=p.size())w[j][i]=p[s+t-1];
					else if(s+t<n)w[j][i]=q[s+t-1-p.size()];
					else w[j][i]=p[s+t-n];
				}
				e[(i-1)*n+w[j][i]-1].push_back((j-1)*n+i-1);
				f[(j-1)*n+i-1]=(i-1)*n+w[j][i]-1;d[(i-1)*n+w[j][i]-1]++;
			}
	}
	for(ll i=0;i<n*n;i++)
		if(i/n!=i%n&&!d[i])q.push(i);
	while(q.size()){
		ll x=q.front();q.pop();
		if(!--d[f[x]])q.push(f[x]);
	}
	for(ll i=0;i<n*n;i++)
		if(i/n!=i%n&&d[i]&&!v[i]){
			op++;
			for(ll j=i;!v[j];j=f[j])v[j]=op,b[op][j/n]=1;
		}
	for(ll i=0;i<n*n;i++)
		if(i/n!=i%n&&v[i])g[i]=b[v[i]],dfs(i,v[i]);
	for(ll i=0;i<n;i++)
		if(h[i]>1)cout<<'G';
		else if(h[i])cout<<'B';
		else cout<<'R';
	return 0;
}
```
