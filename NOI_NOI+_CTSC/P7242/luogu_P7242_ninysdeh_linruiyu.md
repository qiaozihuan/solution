首先看到路径的异或和，简单地想到把其转换为从根到某个 $x$ 的异或和 $val$，则 $x$ 到 $y$ 的路径的异或和等于 $val_x\oplus val_y$。所以由此，题目所要求的就转换为了
$$
\max_{c\in subtree(b)}(val_a \oplus val_c)
$$
的答案。因为要求一坨数与一个数异或的最大值，能很快想到用 Trie 树来维护。因为要求子树中所有数与其的异或最大值，所以可以把每一个节点的儿子的 Trie 上的信息合并到父亲上，查询就是把要查位置上的数在当前 Trie 树上得到的最大值就好了。

但是如果直接合并的话，复杂度可能会爆炸，所以可以用启发式合并，先把重儿子的答案交换到当前节点，合并时再把儿子的答案都合并到当前节点，因为已经把答案离线到每个查询的点上，所以在交换儿子和父亲时，儿子的答案以及经处理完了，所以可行。
```cpp
#include<bits/stdc++.h>
// #define int long long
#define ull unsigned long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
// #define faster 1
#define pl p<<1
#define pr p<<1|1
using namespace std;
constexpr int N=200000+10,M=10000000+10,inf=0x3f3f3f3f;
int q,n;
int rt[N];
int tr[M],son[M][2],tot;
struct ques{
	int opt,x,y,tim;
}Q[N];
inline void insert(int &p,int x,int d,int tim){
	int t=(x>>d)&1;
	if(!p) p=++tot,tr[p]=inf;
	tr[p]=min(tr[p],tim);
	if(d<0) return;
	insert(son[p][t],x,d-1,tim);
}
inline void merge(int p1,int p2,int d){
	if(!p2) return;
	tr[p1]=min(tr[p1],tr[p2]);
	if(d<0) return;// 这个不要写错位置了，不然会导致答案差1
	if(son[p1][0]&&son[p2][0]) merge(son[p1][0],son[p2][0],d-1);
	else if(son[p2][0]) son[p1][0]=son[p2][0];
	if(son[p1][1]&&son[p2][1]) merge(son[p1][1],son[p2][1],d-1);
	else if(son[p2][1]) son[p1][1]=son[p2][1];
}
inline int query(int p,int x,int d,int tim){
	if(d<0) return 0;
	int t=(x>>d)&1;
	if(son[p][!t]&&tr[son[p][!t]]<tim) return query(son[p][!t],x,d-1,tim)+(1<<d);
	return query(son[p][t],x,d-1,tim);
}
vector<int> G[N],p[N];
int hson[N],sz[N],ans[N],a[N];
inline void dfs(int x,int f){
	sz[x]=1;
	for(int y:G[x]){
		if(y==f) continue;
		dfs(y,x);
		sz[x]+=sz[y];
		if(sz[y]>sz[hson[x]]) hson[x]=y;
	}
	if(hson[x]) swap(rt[x],rt[hson[x]]);
	for(int y:G[x]){
		if(y==f) continue;
		merge(rt[x],rt[y],30);
	}
	for(int i:p[x])  ans[Q[i].tim]=query(rt[x],Q[i].y,30,Q[i].tim);
}
signed main(){
	cin>>q;
	insert(rt[1],0,30,0);
	n=1;
	for(int i=1;i<=q;i++){
		string s; int x,y;
		cin>>s>>x>>y;
		if(s=="Add"){
			n++;
			a[n]=(a[x]^y);
			G[x].push_back(n);
			insert(rt[n],a[n],30,i);
		}else{
			Q[i]={1,0,a[x],i};
			p[y].push_back(i);
		}
	}
	dfs(1,0);
	for(int i=1;i<=q;i++) if(Q[i].opt) cout<<ans[i]<<endl;;
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
