前置：一道思维题。
# 思路解析
这道题如果不考虑每个点的顺序，我们可以很容易发现它是以欧拉序搜索，难点正是按所给顺序搜索。

但我们可以发现：每一次搜索回到以后，它的搜索序列是欧拉序的子序列，且下一次的搜索序列必定包含这次，于是我们可以按每个点所钦定的顺序的父亲的下个点开始搜索，处理欧拉序。处理完后可以将询问离线下来，依靠 bfs 寻找第 $i$ 轮应搜索到的点，依靠线段树处理欧拉序的子序列是否被用到，本题便做完了！

你问我为什么不在线处理询问？~~因为不想打可持久化线段树~~。
# 代码详解

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
    int f=0,t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}inline long long lread(){
	long long f=0;int t=0;
    char c=getchar();
    while(!isdigit(c)) t|=(c=='-'),c=getchar();
    while(isdigit(c)) f=(f<<3)+(f<<1)+c-48,c=getchar();
    return t?-f:f;
}inline void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar('0'+x%10);
}const int N=8e5+5;
int xb[N],olx[N<<1],f[N],fst[N],lst[N],ans[N],cnt,n,Q;
vector<int>s[N];
inline void dfs1(int u,int fa){
	f[u]=fa;
	int sz=s[u].size();
	for(rint i=0;i<sz;i++){
		if(fa==s[u][i])xb[u]=i;
		else dfs1(s[u][i],u);
	}
}inline void dfs(int u){
	if(u!=1)olx[++cnt]=u;
	fst[u]=cnt;lst[u]=cnt;
	int sz=s[u].size(),i=0;
	while(i<sz){
		xb[u]=(xb[u]+1)%sz;i++;
		if(s[u][xb[u]]==f[u])continue;
		dfs(s[u][xb[u]]);
		olx[++cnt]=u;
		lst[u]=cnt;
	}
}struct node{int l,r,sm;}tr[N<<3];
struct edge{int id;long long q;}qr[N];
inline void build(int p,int l,int r){
	tr[p]={l,r,0};
	if(l==r)return;
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}inline void update(int p,int x){
	if(tr[p].l==tr[p].r){
		tr[p].sm=1;
		return;
	}int mid=tr[p].l+tr[p].r>>1;
	if(x<=mid)update(p<<1,x);
	else update(p<<1|1,x);
	tr[p].sm=tr[p<<1].sm+tr[p<<1|1].sm;
}inline int query(int p,int x){
	if(tr[p].l==tr[p].r)return olx[tr[p].l];
	if(tr[p<<1].sm>=x)return query(p<<1,x);
	return query(p<<1|1,x-tr[p<<1].sm);
}inline void bfs(){
	queue<int>q,rs;
	q.push(1);long long sm=0;int now=1;
	while(now<=Q){
		while(!q.empty()){
			int u=q.front();q.pop();
			int sz=s[u].size();
			int i=0,flag=0;
			while(i<sz){
				xb[u]=(xb[u]+1)%sz,i++;
				if(s[u][xb[u]]==f[u]){
					flag=1;
					continue;
				}if(!flag)q.push(s[u][xb[u]]);
				else rs.push(s[u][xb[u]]);
			}update(1,fst[u]);
			if(lst[u]+1<=cnt)update(1,lst[u]+1);
		}if(rs.empty()){
			while(now<=Q)
				ans[qr[now].id]=query(1,(qr[now].q-sm-1)%tr[1].sm+1),now++;
			return;
		}while(qr[now].q-sm<=tr[1].sm&&now<=Q)
			ans[qr[now].id]=query(1,qr[now].q-sm),now++;
		sm+=tr[1].sm;
		while(!rs.empty())q.push(rs.front()),rs.pop();
	}
}inline int cmp(edge x,edge y){return x.q<y.q;}
signed main(){
	n=read(),Q=read();
	for(rint i=1;i<=n;i++){
		int x=read();
		for(rint j=0;j<x;j++)
			s[i].push_back(read());
	}dfs1(1,0),dfs(1),build(1,1,cnt);
	for(rint i=1;i<=Q;i++)qr[i]={i,lread()};
	for(rint i=1;i<=n;i++)xb[i]=0;
	sort(qr+1,qr+Q+1,cmp);bfs();
	for(rint i=1;i<=Q;i++)write(ans[i]),puts("");
	return 0;
}
```
