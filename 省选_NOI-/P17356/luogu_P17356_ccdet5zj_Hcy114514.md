由于答案有单调性，所以考虑二分每个球最多能附着的圆片数。

判定使用网络流，对于每条边 $(s_1,s_2,d)$ 新建一个虚点，源点向虚点连容量为 $d$ 的边，虚点向两个球 $s_1,s_2$ 也连容量为 $d$ 的边，然后每个球向汇点连容量为 $mid$ 的边。

这样球向汇点流多少就代表这个球附着了几个圆片，所以如果最大流等于 $n\times mid$ 就说明 $mid$ 可行。

例如样例 $1$ 建的图长这样，其中 $1$ 为源点，$8$ 为汇点，$2,3,4$ 为新建的虚点，$5,6,7$ 为三个球代表的点。

![](https://cdn.luogu.com.cn/upload/image_hosting/avwhxbeo.png)

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,sum;
struct node{
	int x,y,z;
}a[114514];
const int mod=1e9+7;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}
struct wll{
	int tt,st,ed,hd[211451],now[211451],dis[211451],tot;
	queue<int>q;
	struct node{
		int x,v,nxt;
	}b[1114514];
	inline void add(int x,int y,int v){
		b[++tot]={y,v,hd[x]};hd[x]=tot;
		b[++tot]={x,0,hd[y]};hd[y]=tot;
	}
	inline void clr(int mid){
		tot=1;memset(hd,0,8*(tt+1));
		for(int i=1;i<=m;i++)add(1,2+i,a[i].z),add(2+i,2+m+a[i].x,a[i].z),add(2+i,2+m+a[i].y,a[i].z);
		for(int i=1;i<=n;i++)add(2+m+i,2,mid);
	}
	inline void init(){
		n=read();m=read();st=1;ed=2;tt=2+m+n;
		for(int i=1;i<=m;i++)a[i]={read(),read(),read()},sum+=a[i].z;
		int l=0,r=114514,mid,ans=0;
		for(;l<=r;){
			mid=(l+r)>>1;clr(mid);
			if(out(mid))l=mid+1,ans=mid;
			else r=mid-1;
		}
		cout<<sum-ans*n;
	}
	inline bool bfs(){
		memset(dis,127,8*(tt+1));dis[st]=0;q.push(st);
		for(;!q.empty();){
			int p=q.front();q.pop();now[p]=hd[p];
			for(int i=hd[p];i;i=b[i].nxt){
				if(b[i].v&&dis[b[i].x]>mod){
					dis[b[i].x]=dis[p]+1;
					q.push(b[i].x);
				}
			}
		}
		return dis[ed]<mod;
	}
	inline int dfs(int x,int v){
		if(x==ed)return v;
		int ans=0;
		for(int i=now[x];i&&v;i=b[i].nxt){
			now[x]=i;
			if(b[i].v&&dis[b[i].x]==dis[x]+1){
				int p=dfs(b[i].x,min(v,b[i].v));
				if(!p)dis[b[i].x]=mod;
				b[i].v-=p;b[i^1].v+=p;
				ans+=p;v-=p;
			}
		}
		return ans;
	}
	inline bool out(int mid){
		int ans=0;
		for(;bfs();)ans+=dfs(st,mod);
		return ans==n*mid;
	}
}wll;
signed main(){
	wll.init();
    return 0;
}
/*
*/

```
