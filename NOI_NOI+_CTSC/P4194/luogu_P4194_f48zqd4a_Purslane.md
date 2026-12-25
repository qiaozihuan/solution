# Solution

有源汇上下界可行流。

二分答案，转化为：$A_{i,j}$ 有上下界，$\sum_{j=1}^m A_{i,j}$ 有上下界，$\sum_{i=1}^n A_{i,j}$ 有上下界。

建立 $n+m+2$ 个点，左部点表示行，右部点表示列，还有源点汇点。左右连边表示一个数。

跑有源汇上下界可行流即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200+10,MAXV=MAXN*2,MAXE=MAXV*MAXV*2;
struct Edge {
	int to,nxt,w;	
}edge[MAXE];
int n,m,l,r,a[MAXN][MAXN],ot[MAXV],s,t,tot=1,tval[MAXV],hd[MAXV],cur[MAXV],dis[MAXV];
void add_edge(int u,int v,int w) {
	edge[++tot]={v,hd[u],w},hd[u]=tot;
	edge[++tot]={u,hd[v],0},hd[v]=tot;
	return ;
}
int bfs(void) {
	memset(dis,-1,sizeof(dis));
	dis[s]=0; queue<int> q; q.push(s);
	while(!q.empty()) {
		int u=q.front();
		q.pop(),cur[u]=hd[u];
		for(int i=hd[u];i;i=edge[i].nxt) {
			int to=edge[i].to,w=edge[i].w;
			if(!w||dis[to]!=-1) continue ;
			dis[to]=dis[u]+1,q.push(to);
		}
	}
	return dis[t]!=-1;
}
int dinic(int u,int mx) {
	if(u==t) return mx;
	int ans=0;
	for(int i=cur[u];i;i=edge[i].nxt) {
		int to=edge[i].to,w=edge[i].w;
		cur[u]=i;
		if(!w||dis[to]!=dis[u]+1) continue ;
		int tmp=dinic(to,min(mx,w));
		if(tmp) {
			edge[i].w-=tmp,edge[i^1].w+=tmp,ans+=tmp,mx-=tmp;
			if(mx==0) break ;	
		}
	}
	return ans;
}
int check(int lim) {
	s=n+m+2,t=n+m+3;
	tot=1,memset(hd,0,sizeof(hd)),memset(ot,0,sizeof(ot));
	ffor(i,1,n) ffor(j,1,m) ot[i]+=l,ot[j+n]-=l,add_edge(i,j+n,r-l);	
	ffor(i,1,n) {
		int sum=0;
		ffor(j,1,m) sum+=a[i][j];
		int L=max(0ll,sum-lim),R=sum+lim;
		ot[0]+=L,ot[i]-=L,add_edge(0,i,R-L);
	}
	ffor(j,1,m) {
		int sum=0;
		ffor(i,1,n) sum+=a[i][j];
		int L=max(0ll,sum-lim),R=sum+lim;
		ot[n+m+1]-=L,ot[j+n]+=L,add_edge(j+n,n+m+1,R-L);
	}
	add_edge(n+m+1,0,200000000);
	int ans=0,tmp=0;
	ffor(i,0,n+m+1) if(ot[i]>=0) add_edge(i,t,ot[i]); else add_edge(s,i,-ot[i]),ans-=ot[i];
	while(bfs()) while(tmp=dinic(s,200000000)) ans-=tmp;
	return ans==0;
}
int bfind(int l,int r) {
	int ans=-1,mid;
	while(l<=r) {
		mid=l+r>>1;
		if(check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) ffor(j,1,m) cin>>a[i][j]; cin>>l>>r;
	cout<<bfind(0,200000);
	return 0;
}
```
