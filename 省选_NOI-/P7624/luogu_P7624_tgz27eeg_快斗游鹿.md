设 $d_i$ 表示顺时针点 $1$ 到点 $i$ 的长度，那么题目中的限制可以改写成：

- 若 $S_i<T_i$，$d_{T_i}-d_{S_i}\ge L$，否则 $X-(d_{S_i}-d_{T_i})\ge L$，其中 $X$ 是总长度。

- 若 $S_i<T_i$，$d_{T_i}-d_{S_i}\le L$，否则 $X-(d_{S_i}-d_{T_i})\le L$，其中 $X$ 是总长度。

除了上述限制，**相邻点之间也有限制**，$\forall i<n,d_{i+1}-d_{i}\ge 1$，同时 $X-(d_{n}-d_{1})\ge 1$。

注意到限制与总长度有关系，所以可以直接枚举总长度 $X$ 并判断是否合法（有无负环）。但这样太慢了。注意到合法答案取值一定连续，因此考虑二分出答案左右端点 $l,r$。以二分 $r$ 为例，如果此时图中没负环，那上界可能可以再大一点，否则随便拎一个负环出来，它的边权和必然可以表示成 $kX+w$ 的形式，如果 $k<0$，$X$ 肯定要更小，如果 $k>0$，$X$ 肯定要更大，$k=0$ 则无解（不会出现）。

最后就是如何拎出一个负环，如果到某个点最短路径边数超过 $n$，意味着这条路径上**一定出现了负环，但这个点未必在负环上**，所以只需从这个点往回搜，直到出现环即可。

```cpp
#include<bits/stdc++.h>
#include <iostream>
#include <string.h>
#include <stdio.h>
#include <vector>
#include <map>
#include <queue>
#include <algorithm>
#include <math.h>
#include <cstdio>
#define int long long
using namespace std;
const int inf=1e16;
const int N=2e3+5;
struct Node{
	int op,s,t,l;
}a[N];
struct edge{
	int to,u,nxt,num,w;
}e[N<<1];
int n,m,cnt,head[N],lst[N];
int dis[N],num[N],id[N],d[N];
bool flag[N],vis[N]; 
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
void add(int u,int v,int num,int w){
	e[++cnt].to=v;e[cnt].nxt=head[u];e[cnt].u=u;e[cnt].w=w;e[cnt].num=num;
	head[u]=cnt;
}
bool find(int u){
	int x=u,sum=0;int ccc=0;
	while(1){
		d[++ccc]=x;
		if(vis[x]){
			break;
		}
		vis[x]=1;x=e[lst[x]].u;
		//cout<<x<<endl;
	}
	for(int i=ccc-1;i>=1;i--){
		sum+=e[lst[d[i]]].num;
		if(d[i]==d[ccc])break;
	}
	//cout<<"!"<<sum<<endl;
	return (sum>0?1:0);
}
bool check(int x,int op){
	for(int i=0;i<=n;i++)dis[i]=inf,flag[i]=0,num[i]=0,lst[i]=0,vis[i]=0;
	queue<int>q;q.push(0);dis[0]=0;
	while(!q.empty()){
		int u=q.front();q.pop();flag[u]=0;
		for(int i=head[u];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].w+e[i].num*x;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;num[v]=num[u]+1;lst[v]=i;
				if(num[v]>n){
					return find(v);
				}
				if(!flag[v])flag[v]=1,q.push(v);
			}
		}
	}
	//cout<<"!!!"<<endl;
	return op;
}
signed main(){
	//freopen("subway3.in","r",stdin);
	//ios::sync_with_stdio(0);cin.tie(NULL);cout.tie(NULL);
	n=read();m=read();
	for(int i=1;i<=n;i++)id[i]=i;
	random_shuffle(id+1,id+1+n);
	for(int i=1;i<=n;i++)add(0,id[i],0,0);
	for(int i=1;i<n;i++)add(i+1,i,0,-1);//i<=i+1-1
	add(1,n,1,-1);//1<=n-1
	for(int i=1;i<=m;i++){
		int op,s,t,l;op=read();s=read();t=read();l=read();
		if(op==1){//t-s>=l
			if(s<=t)add(t,s,0,-l);//s<=t-l
			else add(t,s,1,-l);//x-(s-t)>=l x-s+t>=l s<=t+x-l
		}
		else{//t-s<=l
			if(s<=t)add(s,t,0,l);//t<=s+l
			else add(s,t,-1,l);//x-(s-t)<=l x-s+t<=l t<=s+l-x
		}
	}
	int l=1,r=1e12,L=0,R=-1;
	while(l<=r){
		int mid=(l+r)>>1;
		//cout<<"?"<<mid<<endl;
		if(check(mid,1))R=mid,l=mid+1;
		else r=mid-1;
	}
	if(R==1e12){
		puts("-1");return 0;
	}
	//cout<<"******"<<R<<endl;
	l=1,r=1e12;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid,0))L=mid,l=mid+1;
		else r=mid-1;
	}
	//cout<<"!"<<L<<" "<<R<<endl;
	cout<<R-L;
	return 0;
}

```
