## 建模分析

这个地方写的是长度为 $l_i$ 的区间的增加或减少，且存在费用，看到费用可以想到费用流。但是发现对于 $l_i$ 区间修改还是太复杂了，所以我们可以想到差分，这样子就可以把原来的 $l_i$ 的修改通过差分变成两次修改，而且这里我们会发现修改的这两个数是一个 $+1$ 一个 $-1$ 所以我们可以理解为一处的流量流向了另一处，最后要做到的就是差分数组里的数全部非负。

## 建模

首先将 $h_i$ 差分一遍，变成差分数组 $b_i$。

如果 $b_i$ 大于零，原点 $S$ 向它连一条流量为 $b_i$， 费用为 $0$ 的边。

如果 $b_i$ 小于零，它向源点 $T$ 连一条流量为 $b_i$， 费用为 $0$ 的边。

枚举修改区间，$-1$ 向 $+1$ 连一条流量为 $inf$，费用为 $1$ 的边。

## 细节

正 $b_i$ 不可能变负，负 $b_i$ 不可能减少，因为这不优，所以 $h_i$ 不可能变负。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define PII pair<ll,ll>
#define endl  '\n'
#define inf 0x3f3f3f3f3f3f3f3f
using namespace std;
const ll N=1e6+5;
ll n,m,h[N],b[N],l[N],c[N],s,t,pre[5005],ppre[5005],dis[5005],ans,ans1,vis[5005],tot=1,head[500005],bian[2][N],p[N];
char w[N];
struct node{ll to,net,x,xx;}e[500005];
void add(ll u,ll v,ll w,ll ww){
	e[++tot].to=v,e[tot].x=w,e[tot].xx=ww,e[tot].net=head[u],head[u]=tot;
	e[++tot].to=u,e[tot].x=0,e[tot].xx=-ww,e[tot].net=head[v],head[v]=tot;	
}
bool spfa(ll s,ll t){
	queue<ll> q;
	q.push(s);
	memset(dis,0x3f,sizeof(dis));
	dis[s]=0;
	memset(pre,0,sizeof(pre));
	memset(vis,0,sizeof(vis));
	memset(ppre,0,sizeof(ppre));
	while(q.size()){
		ll p=q.front();q.pop();vis[p]=0;
		for(int i=head[p];i;i=e[i].net){
			if(e[i].x>0&&dis[e[i].to]>dis[p]+e[i].xx){		
				dis[e[i].to]=dis[p]+e[i].xx;
				pre[e[i].to]=p;ppre[e[i].to]=i;
				if(vis[e[i].to]==0) q.push(e[i].to),vis[e[i].to]=1;				
			}
		}
	}
	if(dis[t]==0x3f3f3f3f3f3f3f3f) return 0;
	else return 1;
}
void ek(ll s,ll t){
	while(spfa(s,t)){
		ll d=1e18;
		for(int i=t;i!=s;i=pre[i]) d=min(d,e[ppre[i]].x);
		ans+=d*dis[t];ans1+=d;
		for(int i=t;i!=s;i=pre[i]) e[ppre[i]].x-=d,e[ppre[i]^1].x+=d;
	}	
	return;
}
int main(){
	ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>h[i],b[i]=h[i]-h[i-1];
	s=0,t=n+2;
	memset(bian,0x3f,sizeof(bian));
	for(int i=1;i<=m;i++){
		cin>>w[i]>>l[i]>>c[i];
		if(w[i]=='+') bian[0][l[i]]=min(bian[0][l[i]],c[i]);
		else bian[1][l[i]]=min(bian[1][l[i]],c[i]); 
	}
	for(int i=1;i<=n;i++){
		if(bian[0][i]!=1e18) for(int j=1;j+i-1<=n;j++) add(j+i,j,inf,bian[0][i]);	
		if(bian[1][i]!=1e18) for(int j=1;j+i-1<=n;j++) add(j,j+i,inf,bian[1][i]);
	}
	add(s,n+1,inf,0);
	for(int i=1;i<=n;i++) if(b[i]<0) add(i,t,abs(b[i]),0),p[i]=tot-1;
	for(int i=1;i<=n;i++) if(b[i]>=0) add(s,i,b[i],0);
	ek(s,t);
	for(int i=1;i<=n;i++)
		if(b[i]<0&&e[p[i]].x!=0) cout<<-1,exit(0);
	cout<<ans<<endl;
	return 0;
}
        

```
