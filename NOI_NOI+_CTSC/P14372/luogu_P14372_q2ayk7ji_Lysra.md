### [P14372 [JOISC 2018] 比太郎的聚会 / Bitaro's Party](https://www.luogu.com.cn/problem/P14372)

**标签：根号分治，堆**

### Solution

注意到 $\sum Y\le N$，考虑根号分治，令阈值为 $B$。

考虑记录下每个点前 $B$ 个最远点，这个是经典前 $k$ 大问题，用堆去维护。

这样对于 $Y<B$ 的询问，我们就可以在这里面暴力查找，时间复杂度 $nB\log B$（注意这里跟 $B$ 比较必须是小于，而不是小于等于）。

对于 $Y\ge B$ 的询问，我们可以暴力在原图上跑 dp，因为这样的询问不会超过 $O(\dfrac{n}{B})$ 个。

总复杂度 $O(nB\log B+\dfrac{n^2}{B})$，取 $B=\sqrt n$ 可以得到近似最优复杂度 $O(n\sqrt n\log \sqrt n)$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define INF 1e18
#define N 100005
namespace IO{
	template<typename T> inline void write(T x){
		if(x<0) putchar_unlocked('-'),x=-x;
		if(x==0){
			putchar_unlocked('0'); return ;
		}
		if(x>9) write(x/10);
		putchar_unlocked(x%10+'0');
		return ;
	}
	template<typename T> inline void read(T &x){
		x=0; int w=1; char ch=getchar_unlocked();
		while(!isdigit(ch)){
			if(ch=='-') w=-1; ch=getchar_unlocked();
		}
		while(isdigit(ch))
			x=(x<<1)+(x<<3)+(ch^48),ch=getchar_unlocked();
		x*=w; return ;
	}
}
using namespace IO;
using namespace std;
const int B=200;
struct star{
	int next,to;
}e[N<<1];
struct node{
	signed id,val;
};
struct nodee{
	int id; node d;
	bool operator<(const nodee& a)const{
		return d.val<a.d.val;
	}
};
int n,m,T,head[N],cnt,idx[N],dp[N],vv[N];
int fnt[N],vis[N],a[N],in[N],tmp[N];
vector<node>vt[N];
queue<int>q;
priority_queue<nodee>pq;
void add(int u,int v){
	e[++cnt].next=head[u];
	head[u]=cnt,e[cnt].to=v;
}
void dfs(int x){
	vv[x]=1;
	for(register int i=head[x];i;i=e[i].next){
		int y=e[i].to;
		if(!vv[y]) dfs(y);
	}
}
inline int Max(int x,int y){
	return x>y?x:y;
}
inline int solve(int x){
	int ans=-1;
	for(register int i=1;i<=n;i++) vv[i]=in[i]=dp[i]=0; dfs(x);
	for(register int i=1;i<=n;i++){
		if(!vv[i]) continue;
		for(register int j=head[i];j;j=e[j].next) in[e[j].to]++;
	}
	while(!q.empty()) q.pop(); q.push(x);
	while(!q.empty()){
		int t=q.front(); q.pop();
		if(!vis[t]) ans=Max(ans,dp[t]);
		for(register int i=head[t];i;i=e[i].next){
			int y=e[i].to; dp[y]=Max(dp[y],dp[t]+1);
			if(!--in[y]) q.push(y);
		}
	}return ans;
}
signed main(){
	read(n),read(m),read(T);
	for(int i=1,u,v;i<=m;i++) read(u),read(v),add(v,u);
	for(int i=1,tot,qwq;i<=n;i++){
		tot=0,qwq=B;
		while(!pq.empty()) pq.pop();
		for(register int j=head[i];j;j=e[j].next) idx[++tot]=e[j].to;
		for(register int j=1;j<=tot;j++) fnt[j]=0,pq.push(nodee{j,vt[idx[j]][fnt[j]]});
		while(qwq--){
			if(pq.empty()){ vt[i].push_back(node{i,0}); break; }
			nodee t=pq.top(); pq.pop();
			if(++fnt[t.id]<vt[idx[t.id]].size()) pq.push(nodee{t.id,vt[idx[t.id]][fnt[t.id]]});
			if(vis[t.d.id]){ qwq++; continue; }
			vis[t.d.id]=1,vt[i].push_back(node{t.d.id,t.d.val+1});
		}
		for(node t:vt[i]) vis[t.id]=0;
	}
	int x,tp;
	while(T--){
		read(x),read(tp);
		for(register int i=1;i<=tp;i++) cin>>a[i],vis[a[i]]=1;
		if(tp<B){
			for(node t:vt[x]) if(!vis[t.id]){ write(t.val),putchar('\n'); goto qwq; }
			write(-1),putchar('\n');
		}else write(solve(x)),putchar('\n');
		qwq:; for(register int i=1;i<=tp;i++) vis[a[i]]=0;
	}
	return 0;
}
```
