$O(n\log^2n)$ 的做法神了。

由于 $f(i,k)$ 并不是一个区间，也没有什么特别优秀的性质，所以我们只能考虑两两点对的距离。注意本题的特殊性质，就是区间 $(i,v_i)$ 两两要么包含，要么不交。于是我们对这个包含关系建树。

现在在树上刻画 $i,j$ 的距离。你发现从 $i$ 走到 $v_i$，相当于走到 $i$ 的第一个右兄弟（如果没有就找她父节点的右兄弟，以此类推），从 $i$ 走到 $i+1$，相当于走到 $i$ 的第一个儿子。从 $i$ 走到 $j$，大概长这样：
![屏幕截图 2026-11-08 191325.png](https://cdn.luogu.com.cn/upload/image_hosting/1fb4llck.webp)
设 $a_i$ 表示从 $i$ 到根所有点的右儿子数之和，$b_i$ 表示从 $i$ 到根的所有点的左儿子数 $+1$ 之和，$c_i$ 表示从 $i$ 到根的所有点的儿子数之和。显然 $x$ 到 $y$ 的距离是 $a_x+b_y-c_{lca(x,y)}$，可以用树上启发式合并。要用树状数组维护单点加，前缀后缀和，复杂度 $O(n\log^2n)$。
::::info[如何 dsu？]
起点在轻子树的情况可以在合并树状数组的时候直接算出来。对于起点为重子树的情况，可以先存下每个重子树会用到哪些轻节点，然后额外 dfs 一遍就行。
::::
贴代码（借鉴了[这篇](https://www.luogu.com.cn/article/qfnelqm3)）。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=300100;
int n,m,v[N],ans[N],sk[N],top,a[N],b[N],c[N],siz[N],son[N];
vector<int>p[N];
struct BIT{
	int tr[N];
	#define lowbit(x) x&(-x)
	void clear(){for(int i=1;i<=n+2;i++)tr[i]=0;}
	void update(int x,int k){
		++x;
		for(int i=x;i<=n+2;i+=lowbit(i))tr[i]+=k;
	}
	int query(int l,int r){
		++l,++r;
		if(l>r)return 0;
		int ans=0;
		for(int i=r;i>0;i-=lowbit(i))ans+=tr[i];
		for(int i=l-1;i>0;i-=lowbit(i))ans-=tr[i];
		return ans;
	}
}mf,tmp;
void build(){
	sk[top=1]=0;
	for(int i=1;i<=n;i++){
		while(top&&v[sk[top]]<v[i])--top;
		p[sk[top]].push_back(i),sk[++top]=i;
	}
}
void dfs1(int x){
	siz[x]=1;
	for(int i=0;i<p[x].size();i++){
		int y=p[x][i];
		a[y]=a[x]+p[x].size()-i-1,b[y]=b[x]+i+1,c[y]=c[x]+p[y].size();
		dfs1(y),siz[x]+=siz[y];
		if(!son[x]||siz[son[x]]<siz[y])son[x]=y;
	}
}
void clear(int x){
	mf.update(b[x],-1);
	for(int y:p[x])clear(y);
}
vector<int>dot,f[N];
void getdot(int x){
	dot.push_back(x);
	for(int y:p[x])getdot(y);
}
void dfs2(int x){//轻->轻，轻->重 
	if(p[x].empty())return mf.update(b[x],1),void();
	for(int y:p[x])if(y!=son[x])dfs2(y),clear(y);
	if(son[x])dfs2(son[x]);
	int pos=-1;vector<int>tp;
	for(int i=p[x].size()-1;i>=0;i--){
		int y=p[x][i];
		if(y==son[x]){pos=i;break;}
		dot.clear(),getdot(y);
		for(int j:dot)ans[j]+=tmp.query(0,min(m-a[j]+c[x],n+1));
		for(int j:dot)f[son[x]].push_back(m-b[j]+c[x]),tp.push_back(b[j]),tmp.update(b[j],1);
	}
	for(int c:tp)tmp.update(c,-1),mf.update(c,1);
	for(int i=pos-1;i>=0;i--){
		int y=p[x][i];
		dot.clear(),getdot(y);
		for(int j:dot)ans[j]+=mf.query(0,min(m-a[j]+c[x],n+1));
		for(int j:dot)mf.update(b[j],1);
	}
	ans[x]+=mf.query(0,min(m+b[x],n+1));
	assert(0<=b[x]&&b[x]<=n);
	if(x)mf.update(b[x],1);
}
void dfs3(int x){//重->轻 
	for(int c:f[x])if(c>=0)mf.update(min(c,n),1);
	ans[x]+=mf.query(a[x],n);
	for(int y:p[x])dfs3(y);
	for(int c:f[x])if(c>=0)mf.update(min(c,n),-1);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;for(int i=1;i<n;i++)cin>>v[i];
	v[n]=n+1,v[0]=n+2,build(),c[0]=p[0].size();
	dfs1(0),dfs2(0),mf.clear(),dfs3(0);
	for(int i=1;i<=n;i++)cout<<ans[i]+1<<' ';
	return 0;
}
```
