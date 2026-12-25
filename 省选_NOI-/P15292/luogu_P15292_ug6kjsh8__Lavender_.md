注意到每个任务完成后必定有一个人位于 $t_i$ 处，我们称这个人为**固定人**，另一个人为**非固定人**。

考虑 DP，记录当前完成到哪个任务以及非固定人的位置 $f_{i,j}$。则转移分为两种：
- 上个任务的固定人去 $t_i$

  此时这个任务的非固定人一定还在上一个任务非固定人的位置，则有转移

  $$
  f_{i,j}=f_{i-1,j}+|t_i-t_{i-1}|
  $$
  
- 上个任务的非固定人去 $t_i$

  则这个任务的非固定人一定是上一个任务的固定人，即 $j=t_{i-1}$ 时才有这个转移，易得
  $$
  f_{i,j}=\min_{pre\in t} f_{i-1,pre}+|t_i-pre|
  $$
  去绝对值得
  $$
  f_{i,j}=\begin{cases}f_{i-1,pre}-pre+t_i&,pre\leq t_i\\f_{i-1,pre}+pre-t_i&,\text{otherwise}\end{cases}
  $$
  于是有 $\mathcal{O}(n^3)$ 朴素 DP。
```cpp line-numbers
#include<iostream>
#include<cstring>
#include<cmath>
#include<map>
#define int long long
using namespace std;
const int N=3e3+5,inf=0x3f3f3f3f3f3f3f3f;
int n,a,b,t[N];
int f[N][N];
int lsh;
map<int,int>to,bck;
signed main(){
	cin>>n>>a>>b;
	for(int i=1;i<=n;i++)	cin>>t[i];
	for(int i=1;i<=n;i++)	to[t[i]]=true;
	to[a]=to[b]=true;
	for(pair<int,int>i:to)	to[i.first]=++lsh;
	for(pair<int,int>i:to)	bck[i.second]=i.first;
	memset(f,0x3f,sizeof(f));
	f[0][to[a]]=0;
	t[0]=b;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=lsh;j++){
			if(j==to[t[i-1]]){
				int minn=inf;
				for(int k=1;k<=to[t[i]];k++)	minn=min(minn,f[i-1][k]-bck[k]);
				f[i][j]=minn+t[i];
				minn=inf;
				for(int k=to[t[i]];k<=lsh;k++)	minn=min(minn,f[i-1][k]+bck[k]);
				f[i][j]=min(f[i][j],minn-t[i]); 
			}
			else	f[i][j]=f[i-1][j]+abs(t[i]-t[i-1]);
		}
	}
	int ans=inf;
	for(int i=1;i<=lsh;i++)	ans=min(ans,f[n][i]);
	cout<<ans;
	return 0;
}
```
可以拿到 27 分，滚动数组后有 39 分。

滚动数组后考虑整体 DP，注意到除了 $j=t_i$ 时都是全局加，维护一个偏移量 $\delta$ 即可。$j=t_i$ 时使用线段树维护 $f_j-j$ 和 $f_j+j$ 的区间最小值，单点修改区间查询。时间复杂度 $\mathcal{O}(n\log n)$。
```cpp line-numbers
#include<iostream>
#include<cstring>
#include<cmath>
#include<map>
#define ls (p<<1)
#define rs (p<<1|1)
#define mid (l+r>>1)
#define int long long
using namespace std;
const int N=3e5+5,inf=0x3f3f3f3f3f3f3f3f;
int n,a,b,t[N];
int f[N],delta;
int lsh;
map<int,int>to,bck;
struct node{
	int l,r;
	int add;
	int sub;
}tree[N<<2];
void push_up(int p){
	tree[p].add=min(tree[ls].add,tree[rs].add);
	tree[p].sub=min(tree[ls].sub,tree[rs].sub);
}
void build(int p,int l,int r){
	tree[p].l=l,tree[p].r=r;
	if(l==r){
		if(l==to[a]){
			tree[p].add=bck[l];
			tree[p].sub=-bck[l];
		}
		else	tree[p].add=tree[p].sub=inf;
		return;
	}
	build(ls,l,mid);
	build(rs,mid+1,r);
	push_up(p);
}
void update(int p,int x,int v){
	int l=tree[p].l,r=tree[p].r;
	if(l==r){
		tree[p].add=v+bck[l];
		tree[p].sub=v-bck[l];
		return;
	}
	if(x<=mid)	update(ls,x,v);
	else	update(rs,x,v);
	push_up(p);
}
int query(int p,int ql,int qr,bool f){
	int l=tree[p].l,r=tree[p].r;
	if(ql<=l&&r<=qr){
		if(f)	return tree[p].add;
		else	return tree[p].sub;
	}
	int ret=inf;
	if(ql<=mid)	ret=min(ret,query(ls,ql,qr,f));
	if(mid<qr)	ret=min(ret,query(rs,ql,qr,f));
	return ret;
}
signed main(){
	cin>>n>>a>>b;
	for(int i=1;i<=n;i++)	cin>>t[i];
	for(int i=1;i<=n;i++)	to[t[i]]=true;
	to[a]=to[b]=true;
	for(pair<int,int>i:to)	to[i.first]=++lsh;
	for(pair<int,int>i:to)	bck[i.second]=i.first;
	t[0]=b;
	build(1,1,lsh);
	for(int i=1;i<=n;i++){
		f[to[t[i-1]]]=min(query(1,1,to[t[i]],false)+delta+t[i],query(1,to[t[i]]+1,lsh,true)+delta-t[i]);
		delta+=abs(t[i]-t[i-1]);
		f[to[t[i-1]]]-=delta;
		update(1,to[t[i-1]],f[to[t[i-1]]]);
	}
	int ans=inf;
	for(int i=1;i<=lsh;i++)	ans=min(ans,f[i]+delta);
	cout<<ans;
	return 0;
}
```
