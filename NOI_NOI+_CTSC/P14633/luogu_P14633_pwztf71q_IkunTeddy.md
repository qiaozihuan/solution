# 题目分析

感觉上就和[[八省联考 2018] 林克卡特树](https://www.luogu.com.cn/problem/P4383)非常像啊。

我们就很能感觉到这个东西有凸性，证明应该也比较简单，可以自己尝试证一下。

那么我们直接考虑 wqs 二分即可，二分出斜率以后，我们就可以做树上最大匹配即可，这个也不难，同时记录一下选的边个数。

由于这个题是不完全凸性，也就是 $f''(x)$ 有可能等于 0。所以根据二分实现的不同，在保证权值最大的情况下，也需要保证边数最大/最小。

时间复杂度 $O(n\log n)$。常数有点大，注意 INF 记得开的大一点。

# Code

贴一下代码吧。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=3e5+10;
const ll INF=1e12;
const ll INFL=1e18;
int n,k;
struct Edge{int v,w,next;}edge[maxn<<1];
int head[maxn],tot;
void add_edge(int u,int v,int w){
	edge[++tot]={v,w,head[u]};
	head[u]=tot;
}
struct node{
	ll mx;int cnt;
	inline bool operator < (const node &it)const{
		if(mx!=it.mx)return mx<it.mx;
		else return cnt<it.cnt;
	}
	inline node operator + (const node &it){return {mx+it.mx,cnt+it.cnt};}
}f[maxn][2];
void dfs(int u,int fa,ll mid){
	f[u][0]={0,0},f[u][1]={-INFL,0};
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;ll w=edge[i].w+mid;
		if(v==fa)continue ;
		dfs(v,u,mid);
		f[u][1]=max(f[u][1]+max(f[v][0],f[v][1]),f[u][0]+f[v][0]+(node){w,1});
		f[u][0]=f[u][0]+max(f[v][0],f[v][1]);
	}
}
inline ll check(ll mid,int type){
	dfs(1,0,mid);
	node ans=max(f[1][0],f[1][1]);
	return !type?ans.cnt:ans.mx-mid*k;
}
int main(){
	cin>>n>>k;
	for(int i=1,u,v,w;i<n;i++){
		cin>>u>>v>>w;
		add_edge(u,v,w),add_edge(v,u,w);
	}
	ll l=-INF,r=INF,res=0;
	while(l<=r){
		ll mid=(l+r)>>1;
		if(check(mid,0)>=k)res=mid,r=mid-1;
		else l=mid+1;
	}
	if(check(res,0)<k)cout<<"Impossible\n";
	else cout<<check(res,1)<<'\n';
	
	return 0;
}
```
