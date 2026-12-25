**Qtree4 毒瘤树剖解法。**

题意：求带修点颜色下最远白点距离。

路径信息，考虑在 **LCA** 处求解，通过**拼接**快速求解所有可能路径。

由于带修，所以需要将所有节点作为 **LCA** 时的答案存放在一个全局堆里维护。

但是修改一个节点会导致他的多个**祖先结点**的答案发生变化，这样的话空间时间复杂度都是 $O(n^2)$。

考虑优化。

显然以每个点作为 LCA 处统计最大值会储存过多的信息，于是可以在一条**重链**上统计以重链上每个点作为 LCA 时的最大值。

设所有可能路径 $(x,y)$ 满足 $LCA(x,y)=z$ 时，此时有两种情况：

 - 若路径 $(x,y)$ 不经过 $z$ 所在重链，则 $x,y$ 到 $z$ 的的祖先链分别位于 $z$ 的两个**不同**轻子树上，如图：![](https://cdn.luogu.com.cn/upload/image_hosting/ow96a9g0.png)
 - 若若路径 $(x,y)$ 经过 $z$ 所在重链，那么 $x,y$ 到 $z$ 的祖先链分别位于 $z$ 的一棵重子树和 $z$ 的一棵轻子树上，如图：![](https://cdn.luogu.com.cn/upload/image_hosting/rhjzslsl.png)
综上，树链全局最优解可以**以重链为单位整体维护存储**，即**链分治**。

再来看到重链上子树内部**最远白点的拼接**的情况：

由于是拼接操作，很自然地想到用线段树维护，例如最大子段和问题。

设 $z=LCA(x,y)$，$(x,y)$ 相当于所有白点拼接的情况。
 - 维护答案时的操作
	 - 若路径 $(x,y)$ 不经过 $z$ 所在重链：在线段树上区间 $[z,z]$ 这个叶节点上维护它轻子树上的最远与次远白点距离。**注意：这两个点不能在同一颗轻子树！**
	 - 若路径 $(x,y)$ 经过 $z$ 所在重链，那就只需在线段树上维护两个在重链上的点的轻子树内最远白点的距离再拼接起来即可。
- 修改操作的影响：
	- 线段树上的信息仅受子树内白点信息影响，考虑修改一个点 $x$。
	- 这个点会在线段树上影响自己，每条 $x$ 的祖先链上的答案，祖先链链头的父亲的轻子树最大次大值。所以可以依次查找 $x$ 的祖先重链，用链头处的后缀最远白点更新链头父亲的信息。
	 - 首先需要更新一个节点子树中最远+次远白点信息。
	   -  带修，所以需要维护轻子树半群信息，因此不能仅仅维护最大值和次大值，还需用数据结构去维护最值。
	   - **注意：虽然这里说是轻子树半群信息，然而一个节点子树中最远+次远白点信息其实还包含他本身，所以也需维护它自己。**
	   - 可以使用手写堆（由于要删除值）或 STL 里的 multiset 来维护一个节点子树中最远+次远白点信息。
	 - 其次，维护每条 $x$ 的祖先链上的答案，这个在线段树 Pushup 时已经处理好了。
- 查询操作：
	- 需要动态查询所有重链信息的最大值，因此将每条重链的最大值扔进全局最值数据结构里查询。
	- 同样的，这里也用手写堆或 multiset。
	
最后是时间复杂度：显然重剖有一只 $\log$，线段树搭配重剖有一只 $\log$，堆或者 multiset 搭配重剖有一只 $\log$。

所以总时间复杂度为 $O(q\log^2n)$

但是由于我懒，用的 STL，所以常数稍微有点大。

代码：

upd on 2026.2.4：

**不建议学习我的代码**，当年写这个题思路极其不清晰。

```cpp
#include <bits/stdc++.h>
#define int long long
#define maxm 2000005
#define maxn 1005
#define inf 0x3f3f3f3f3f3f3f3f
using namespace std;
int n,m,Sum,st1,st2,flagg;
int a[maxm],b[maxm];
struct node{
	int to,nxt,data;
}e[maxm];
int cnt,h[maxm];
void add(int x,int y,int z){
	e[++cnt]=(node){y,h[x],z};
	h[x]=cnt;
}
int fa[maxm],son[maxm],depth[maxm],sz[maxm];
void Dfs1(int x,int fath){
	fa[x]=fath;
	depth[x]=depth[fath]+1;
	sz[x]=1;
	for(int i=h[x];i;i=e[i].nxt){
		int y=e[i].to,z=e[i].data;
		if(y==fath)continue;
		Dfs1(y,x);
		sz[x]+=sz[y];
		a[y]=z;
		if(sz[son[x]]<sz[y])son[x]=y; 
	}
}
int dfn,top[maxm],st[maxm],ed[maxm];
void Dfs2(int x,int tp){
	top[x]=tp;
	st[x]=++dfn;
	if(son[x])Dfs2(son[x],tp);
	for(int i=h[x];i;i=e[i].nxt){
		int y=e[i].to;
		if(y==fa[x]||y==son[x])continue;
		Dfs2(y,y);
	}
	if(!son[x])ed[tp]=st[x]; 
}
//重链剖分
struct Seg{
	int l,r,sum,lmx,rmx,mx;
}t[maxm],Ans;
bool flag[maxm];
#define lc k<<1
#define rc k<<1|1
void Pushup(int k){
	t[k].sum=t[lc].sum+t[rc].sum;
	t[k].lmx=max(t[lc].lmx,t[rc].lmx+t[lc].sum);
	t[k].rmx=max(t[rc].rmx,t[rc].sum+t[lc].rmx);
	t[k].mx=max(t[lc].mx,t[rc].mx);
	t[k].mx=max(t[k].mx,t[lc].rmx+t[rc].lmx);
}
void Build(int k,int l,int r){
	t[k]=(Seg){l,r,0,-inf,-inf,-inf};
	if(l==r){
		t[k].sum=b[l];
		return;
	}
	int mid=(l+r)>>1;
	Build(lc,l,mid);
	Build(rc,mid+1,r);
	Pushup(k);
}
void Set(int k,int x){
	if(t[k].l>x||t[k].r<x)return;
	if(t[k].l==t[k].r){
		t[k].lmx=st1+t[k].sum;
		t[k].rmx=st1;
		t[k].mx=st2;
		return;
	}
	Set(lc,x);
	Set(rc,x);
	Pushup(k);
}
void Askmx(int k,int l,int r){
	if(t[k].l>r||t[k].r<l)return;
	//cout<<t[k].l<<" "<<t[k].r<<" "<<t[k].lmx<<" "<<t[k].rmx<<" "<<t[k].mx<<" "<<t[k].sum<<"\n";
	if(t[k].l>=l&&t[k].r<=r){
		Ans.mx=max(Ans.mx,t[k].mx);
		Ans.mx=max(Ans.rmx+t[k].lmx,Ans.mx);
		Ans.rmx=max(t[k].rmx,t[k].sum+Ans.rmx);
		Ans.lmx=max(Ans.lmx,t[k].lmx+Ans.sum); 
		Ans.sum+=t[k].sum;
		return;
	}
	Askmx(lc,l,r);
	Askmx(rc,l,r);
}
struct cmp{
	bool operator ()(const int &x,const int &y)const{
		return x>y;
	}
};
multiset<int,cmp>q[maxm],ans;
void Solve(int x){
	int fx=top[x],xx=x,Ansmx,Anslmx=-inf;
	int f=flag[x];
	flag[x]^=1;Sum=0;Ans=(Seg){0,0,0,-inf,-inf,-inf};
	if(!f)q[x].insert(0),flagg++;
	else q[x].erase(q[x].find(0)),flagg--;
	while(x!=0){
		//cout<<"X:"<<x<<" fx:"<<fx<<"\n";
		if(Anslmx>=-1145141919)q[x].erase(q[x].find(Anslmx));
		if(Ans.lmx>=-1145141919)q[x].insert(Ans.lmx);
	//	cout<<"轻子树"<<Anslmx<<" "<<Ans.lmx<<"\n";
		Ans=(Seg){0,0,0,-inf,-inf,-inf};
		if(fx)Askmx(1,st[fx],ed[fx]);
		else Askmx(1,st[1],ed[0]);
		//cout<<"删了的最大值："<<Ans.mx<<"\n";
		Ansmx=Ans.mx,Anslmx=Ans.lmx;
		if(q[x].empty())st1=st2=-inf;//轻子树啥一个白点都没有，显然轻子树最大值为-inf 
		else{
			st1=*q[x].begin();	
			q[x].erase(q[x].find(st1));
			if(q[x].empty())st2=0;
			else st2=*q[x].begin()+st1;
			q[x].insert(st1);
		}
	//	cout<<"St1:"<<st1<<" st2:"<<st2<<"\n";
		Set(1,st[x]);
//		cout<<"x"<<st[xx]<<"\n";
//		Check(1);
		Ans=(Seg){0,0,0,-inf,-inf,-inf};
		//cout<<"询问"<<st[fx]<<" "<<ed[fx]<<"\n";
		if(fx)Askmx(1,st[fx],ed[fx]);
		else Askmx(1,st[1],ed[0]);
		x=fa[fx],fx=top[x];
		//cout<<"删："<<Ansmx<<" 加："<<Ans.mx<<"删："<<Anslmx<<" 加："<<Ans.lmx<<"\n";
		if(ans.find(Ansmx)!=ans.end())ans.erase(ans.find(Ansmx));
		if(Ans.mx>=-1145141919)ans.insert(Ans.mx);
	}
//	cout<<"-------------------------------------------\n";
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n;
    for(int i=1;i<n;i++){
    	int x,y,z;
    	cin>>x>>y>>z;
    	add(x,y,z);
    	add(y,x,z);
	}
	Dfs1(1,1);
	Dfs2(1,0);
//	for(int i=1;i<=n;i++)cout<<st[i]<<" ";
//	cout<<"\n";
//	for(int i=0;i<=n;i++)cout<<ed[i]<<" ";
//	cout<<"\n";
	for(int i=1;i<=n;i++)b[st[i]]=a[i];
	Build(1,1,n);
	for(int i=1;i<=n;i++)Solve(i);
	cin>>m;
	while(m--){
		char op;
		int x;
		cin>>op;
		if(op=='A'){
			if(flagg==1)cout<<"0\n";
			else if(!ans.empty())cout<<*ans.begin()<<"\n";
			else cout<<"They have disappeared.\n";
		}
		else{
			cin>>x;
			Solve(x);	
		}
	}
    return 0;
}
```

最后给一个对拍代码吧：

```cpp
#include <bits/stdc++.h>
#define int long long
#define maxm 500005
#define maxn 1005
#define inf 0x3f3f3f3f3f3f
using namespace std;
int t,n,m,sum;
int fa[maxm];
void init(){
	for(int i=1;i<=n;i++)fa[i]=i;
}
int Getfa(int x){
	if(fa[x]==x)return x;
	return fa[x]=Getfa(fa[x]);
}
bool Check(int x,int y){
	int fx=Getfa(fa[x]),fy=Getfa(fa[y]);
	return fx==fy;
}
void Merge(int x,int y){
	int fx=Getfa(fa[x]),fy=Getfa(fa[y]);
	fa[fx]=fy;
}
signed main(){
	freopen("in.in","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	n=6,m=10;
	init();
	srand(time(0));
	cout<<n<<"\n";
	for(int i=1;i<n;i++){
		while(1){
			int x=rand()%n+1,y=rand()%n+1,z=rand()%2000-1000;
			if(Check(x,y))continue;
			Merge(x,y);
			cout<<x<<" "<<y<<" "<<z<<"\n";
			break;
		}
	}
	cout<<m<<"\n"; 
	for(int i=1;i<=m;i++){
		int rk=rand()%2;
		if(rk)cout<<"A\n";
		else{
			cout<<"C ";
			int x=rand()%n+1;
			cout<<x<<"\n";
		}
	}
    return 0;
}
```
