## 前言

此人非常懒，本不想写这题，但 ~~这出题团竟然有福瑞哎！~~ 为准备杂题，怒冲一个晚上和一个早上，故有此题解。

## 题意

给定一棵 $n$ 个节点的树，有 $q$ 个询问，第 $i$ 个询问求 $[l_i,r_i]$ 区间中选 $k$ 个节点，求这 $k$ 个节点所有可能的 LCA 中最大的深度。

## 切入题目

首先单单从 LCA 考虑这题是很难做的，不妨先看看数据范围。

$n≤10^5,q≤10^5,1<k≤n$，时限 $7$ 秒。

问题涉及区间问题，再加上 $n$ 的范围并不大，启发我们从莫队入手这个问题，先套上个 $O(n \sqrt n)$ 的复杂度，再考虑 $7$ 秒时限，大概率要再套个 $O(\log n)$ 的数据结构优化，整体时间复杂度大概在 $O(n \sqrt n \log n)$ 的范围。

##### 注：这里因为 $n,q$ 同阶所以时间复杂度不区分 $n,q$。

## 实现

发现 LCA 比较难做，可以稍加转换。如果一个节点可以作为公共 LCA，其子树内必然包含 $[l_i,r_i]$ 中的 $k$ 个节点，而且如果一个节点的子树中包含 $[l_i,r_i]$ 中的 $k$ 个节点，其必然是一个公共 LCA 为起点到根节点的路径上的点。

举个例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/8eafs248.png)

假设 $D$ 是一个公共 LCA，则 $A,B$ 两个节点也满足其子树中包含 $[l_i,r_i]$ 中的 $k$ 个结点。

我们设子树 $u$ 中包含 $[l_i,r_i]$ 中的节点个数为 $sum_u$ 个，明显一条从叶子节点到根节点的路径上 $sum$ 具有单调性（如上图，有 $sum_H≤sum_D≤sum_B≤sum_A$）。这个性质待会有用。

考虑莫队过程中加点过程，加入一个节点后其只会对这个节点到根节点的路径上的点的 $sum$ 值产生 $+1$ 的贡献，而且如果会更新答案，更优的公共 LCA 也只会在这条路径上。

所以加入一个点后，先对其到根节点的路径上的所有点 $sum$ 值全 $+1$，然后找到最深的节点满足 $sum_u≥k$ ，更新答案。

如果这样暴力做最坏是会到 $O(n)$ 的，就算我们更新 $sum$ 值时用 dfs 序和数据结构维护将更新减到 $O(\log n)$，查询答案还是会超时，这时就需要用到刚才的性质。由于我们查询答案的路径上的 $sum$ 值具有单调性，所以可以树上倍增求出该路径上深度最小且满足 $sum$ 值 $<k$ 的节点，其父亲节点的深度就是我们需要找的答案（这个节点不一定是公共 LCA，但一定满足作为公共 LCA 的所有条件），最后和将先前答案和这个答案取个最大值即可。

#### 实现这个倍增的代码：
```c++
int solve(int u){ //dfn[u]是dfs序，BIT是数据结构（树状数组）
	if(BIT.query(dfn[u]+siz[u]-1)-BIT.query(dfn[u]-1)>=k) return u;
	for(int i=17;~i;i--){
		if(fa[u][i]&&BIT.query(dfn[fa[u][i]]+siz[fa[u][i]]-1)-BIT.query(dfn[fa[u][i]]-1)<k) u=fa[u][i];
	}
	return fa[u][0];
}
```

接下来考虑删除一个点，发现删除掉这个点后更新答案很困难，所以直接上回滚莫队。

但是聪明的你发现莫队、数据结构、倍增，加起来时间复杂度到 $O(n \sqrt n \log^2 n)$ 的时间复杂度，只能拿 $80$ pts，但我尝试交了一份直接 AC 了（

### Code($80$ pts)：

```c++
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
char buf[1<<25],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
template<class T>
T read(T&x){
	x=0;bool f=false;char ch=getchar();
	while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;return x;
}
int reads(char*s){
	char ch=getchar();int len=0;
	while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
	while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
	s[len]='\0';return len;
}
template<class T>
void write(T x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
template<class T>
inline void writes(T x,int l,int r){for(int i=l;i<=r;i++) putchar(x[i]);}
template<class T>
inline void write(T x,char ch){write(x),putchar(ch);}
const int N=1e5+10,M=21;
struct chain_forward_star{int nxt,to;}edge[N<<1];
struct Que{int l,r,id;}furry[N];
struct fenwick_tree{
	int tree[N],n;
	inline void size(int x){n=x;}
	void update(int x,int val){for(int i=x;i<=n;i+=lowbit(i)) tree[i]+=val;}
	int query(int x){int res=0;for(int i=x;i;i-=lowbit(i)) res+=tree[i];return res;}
}BIT;
int fa[N][M],head[N],bl[N],br[N],id[N],ans[N],dfn[N],siz[N],dep[N],len,n,k,q,cnt,dcnt,ecnt;
inline void add(int u,int v){edge[++ecnt]={head[u],v},head[u]=ecnt;}
inline bool cmp(Que x,Que y){return id[x.l]==id[y.l]?x.r<y.r:id[x.l]<id[y.l];}
void dfs(int u,int pre){
	fa[u][0]=pre,dfn[u]=++dcnt,dep[u]=dep[pre]+1,siz[u]=1;
	for(int i=1;i<18;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v!=pre) dfs(v,u),siz[u]+=siz[v];
	}
}
int solve(int u){
	if(BIT.query(dfn[u]+siz[u]-1)-BIT.query(dfn[u]-1)>=k) return u;
	for(int i=17;~i;i--){
		if(fa[u][i]&&BIT.query(dfn[fa[u][i]]+siz[fa[u][i]]-1)-BIT.query(dfn[fa[u][i]]-1)<k) u=fa[u][i];
	}
	return fa[u][0];
}
int main(){
	read(n),read(q),read(k),len=sqrt(n);
	for(int x,y,t=n;--t;){
		read(x),read(y);
		add(x,y),add(y,x);
	}
	for(int i=1;i<=n;i++) id[i]=(i-1)/len+1;
	cnt=id[n];
	for(int i=1;i<=cnt;i++) bl[i]=br[i-1]+1,br[i]=(i==cnt?n:i*len);
	for(int i=1;i<=q;i++) read(furry[i].l),read(furry[i].r),furry[i].id=i;
	sort(furry+1,furry+q+1,cmp),dfs(1,0),BIT.size(n);
	int l=1,r=0,res=0,cur=0;
	for(int i=1;i<=q;i++){
		if(id[furry[i].l]==id[furry[i].r]){
			res=0;
			for(int j=l;j<=r;j++) BIT.update(dfn[j],-1);
			l=1,r=0;
			for(int j=furry[i].l;j<=furry[i].r;j++) BIT.update(dfn[j],1);
			for(int j=furry[i].l;j<=furry[i].r;j++){
				int p=solve(j);
				if(dep[res]<dep[p]) res=p;
			}
			for(int j=furry[i].l;j<=furry[i].r;j++) BIT.update(dfn[j],-1);
			ans[furry[i].id]=dep[res];continue;
		}
		int now=id[furry[i].l];
		if(now!=cur){
			res=0;
			for(int j=l;j<=r;j++) BIT.update(dfn[j],-1);
			l=br[now],r=l-1,cur=now;
		}
		while(r<furry[i].r){
			r++,BIT.update(dfn[r],1);
			int p=solve(r);
			if(dep[res]<dep[p]) res=p;
		}
		int pos=l,tmp=0;
		while(furry[i].l<pos){
			pos--,BIT.update(dfn[pos],1);
			int p=solve(pos);
			if(dep[tmp]<dep[p]) tmp=p;
		}
		while(pos<l) BIT.update(dfn[pos],-1),pos++;
		ans[furry[i].id]=max(dep[res],dep[tmp]);
	}
	for(int i=1;i<=q;i++) write(ans[i],'\n');
	return 0;
}
```

卡掉这份代码的数据也十分好造，只要让倍增每次都跑满 $17$ 次就可以了，大概就是搞一条链出来然后卡询问区间在一个块内，之后每次询问新加点答案都是当前这个点的父亲节点的深度。

~~然后这题就做完了xwx~~

完结撒花~

## 优化

作为一名好学生，当然不能因为代码没被卡就当过了，一定要把那只多出来的 $\log n$ 踹掉！

分析时间复杂度发现，瓶颈在于每次查询答案都需要 $O(\log n)$ 去得到 $sum$ 值，倍增与莫队方面都比较难入手，至于数据结构......

我们树状数组有一个叫 **二进制查询优化** 的东西：

```c++
int find_nxt(int n,int k){ //tree是树状数组
	int res=0,pos=0;
	for(int i=17;~i;i--){
		int p=pos+(1<<i);
		if(p<=n&&res+tree[p]<k) pos=p,res+=tree[p];
	}
	return pos;
}
```

这段代码实现了 $O(\log n)$ 求最大的 $pos$ 满足 $pos$ 的前缀和 $<k$，且 $pos≤n$。

如果稍加修改：

```c++
struct fenwick_tree{
	int tree[N],n;
	inline void size(int x){n=x;}
	void update(int x,int val){for(int i=x;i<=n;i+=lowbit(i)) tree[i]+=val;}
	int query(int x){int res=0;for(int i=x;i;i-=lowbit(i)) res+=tree[i];return res;}
	int find_nxt(int x,int limit,int k){ //x是左端点，limit是右端点。
		int res=-query(x-1),pos=0;
		for(int i=17;~i;i--){
			int p=pos+(1<<i);
			if(p<=limit&&res+tree[p]<k) pos=p,res+=tree[p];
		}
		return pos;
	}
}BIT;
```

这就可以求出一条 $[l,r]$ 中最大的 $pos$ 满足 $l≤pos≤r$ 且 $l$ 到 $r$ 的前缀和 $<k$。

有了这么一个东西，我们自然希望查询答案时那条路径上的 dfs 序是连续的，希望是美好的，现实根本做不到，怎么办呢？

我们可以将时间复杂度均摊一下，进行树链剖分，对于每条链记录其链顶节点的 $sum$ 值，记为 $C$，加入点后每次暴力从下往上跳更新每条链的 $C$ 值，若遇到第一条链的 $C$ 值 $≥k$，则根据前面单调性的性质，答案一定在这条链上。

大概是这样：
```c++
void update(int u,int&res){
	int idx=u;
	BIT.update(dfn[u],1);
	while(u){
		C[top[u]]++; //top[u]就是链顶节点
		if(C[top[u]]>=k){query(top[u],res),u=fa[top[u]];break;}
		u=fa[top[u]];
	}
	delp[idx]=u; //用于之后删点操作
}
```

这样，我们既可以满足在 $O(\log n)$ 时间内找到对应的链，也可以满足那条链上的点可以满足连续的性质。

但是如果按正常的树剖标 dfs 序，一个点的 $sum$ 值是 ```BIT.query(dfn[u]+siz[u]-1)-BIT.query(dfn[u]-1)```，很难满足连续，所以就要用到官解的神秘的树剖标 dfs 序方法。

先从一个子树的重儿子那棵子树开始标，然后再到其他轻儿子，最后到当前节点。

这样做的好处就是同一条树剖出的链上的节点是从下往上递增的，且满足 $sum$ 的值就是 ```BIT.query(dfn[u])-BIT.query(dfn[v]-1)```，其中 $u$ 为链上节点，$v$ 为链上最深的点。

因为这个点所在的树链的链尾一定是这个点子树中 dfs 序最小的，而这个点子树中的点 dfs 序都比这个点小，所以他子树中的点给的贡献这个点都能吃满。

还有细节！设一条剖出来的树链最深的节点为 $v$，链顶为 $u$，则在这条链上做二进制查询优化后得到的 dfs 序不一定是这条树链上的 dfs 序，但是没有关系，假设二进制查询优化得到的答案为 $dfn_{pos}$（注意 $pos$ 是一个节点），则在树链上找到最接近且 dfs 序不小于 $dfn_{pos}$ 的节点，设这个节点为 $p$，这个可以二分，$p$ 的深度就是我们要的答案。

为什么是对的？因为虽然可能 $sum_p$ 的值并非一定小于链上的 dfs 序比他大的点（可能是兄弟），但是我们在树状数组上得到的 ```BIT.query(dfn[u])``` 是具有单调性的，而我们减去的都是 ```BIT.query(dfn[v]-1)``` 这个值，所以整体而言满足单调性。

大概是这样实现的：
```c++
int find_pos(int x,int val){ //num[x]记录的是链顶为x的树链上的所有点的dfs序，是个pair类型，第一个值是dfs序，第二个是节点
	int l=0,r=num[x].size()-1,res=num[x].size();
	while(l<=r){
		int mid=(l+r)>>1;
		if(num[x][mid].fir>=val) res=mid,r=mid-1;
		else l=mid+1;
	}
	return num[x][res].sec;
} 
inline void query(int u,int&res){ //st[u],ed[u]是链顶为u的树链上的dfs序的起点和终点，即上文所说的dfn[v]和dfn[u]，res是要被更新的答案。
	int p=BIT.find_nxt(st[u],ed[u]-1,k);
	if(!p) p=st[u]-1;
	p=find_pos(u,p+1),res=max(res,dep[p]);
}
```

然后？然后就没有然后了，这种做法时间复杂度 $O(n \sqrt n \log n)$，代码细节可能有点多。

### Code($100$pts)
```
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
char buf[1<<25],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
template<class T>
T read(T&x){
	x=0;bool f=false;char ch=getchar();
	while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;return x;
}
int reads(char*s){
	char ch=getchar();int len=0;
	while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
	while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
	s[len]='\0';return len;
}
template<class T>
void write(T x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
template<class T>
inline void writes(T x,int l,int r){for(int i=l;i<=r;i++) putchar(x[i]);}
template<class T>
inline void write(T x,char ch){write(x),putchar(ch);}
const int N=1e5+10,M=21;
struct chain_forward_star{int nxt,to;}edge[N<<1];
struct Que{int l,r,id;}furry[N];
struct fenwick_tree{
	int tree[N],n;
	inline void size(int x){n=x;}
	void update(int x,int val){for(int i=x;i<=n;i+=lowbit(i)) tree[i]+=val;}
	int query(int x){int res=0;for(int i=x;i;i-=lowbit(i)) res+=tree[i];return res;}
	int find_nxt(int x,int limit,int k){
		int res=-query(x-1),pos=0;
		for(int i=17;~i;i--){
			int p=pos+(1<<i);
			if(p<=limit&&res+tree[p]<k) pos=p,res+=tree[p];
		}
		return pos;
	}
}BIT;
int fa[N],dfn[N],dep[N],siz[N],son[N],top[N],C[N],st[N],ed[N],dcnt;
int head[N],ecnt;
int bl[N],br[N],id[N],len,cnt;
int ans[N],delp[N],n,q,k;
vector<pii>num[N];
inline void add(int u,int v){edge[++ecnt]={head[u],v},head[u]=ecnt;}
inline bool cmp(Que x,Que y){return id[x.l]==id[y.l]?x.r<y.r:id[x.l]<id[y.l];}
void dfs1(int u,int pre){
	dep[u]=dep[pre]+1,siz[u]=1,fa[u]=pre;
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v==pre) continue;
		dfs1(v,u),siz[u]+=siz[v];
		if(siz[son[u]]<siz[v]) son[u]=v;
	}
}
void dfs2(int u,int id){
	top[u]=id;
	if(son[u]) dfs2(son[u],id);
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
	}
	dfn[u]=++dcnt,st[id]=min(st[id],dcnt),ed[id]=max(ed[id],dcnt);
}
int find_pos(int x,int val){
	int l=0,r=num[x].size()-1,res=num[x].size();
	while(l<=r){
		int mid=(l+r)>>1;
		if(num[x][mid].fir>=val) res=mid,r=mid-1;
		else l=mid+1;
	}
	return num[x][res].sec;
} 
inline void query(int u,int&res){
	int p=BIT.find_nxt(st[u],ed[u]-1,k);
	if(!p) p=st[u]-1;
	p=find_pos(u,p+1),res=max(res,dep[p]);
}
void update(int u,int&res){
	int idx=u;
	BIT.update(dfn[u],1);
	while(u){
		C[top[u]]++;
		if(C[top[u]]>=k){query(top[u],res),u=fa[top[u]];break;}
		u=fa[top[u]];
	}
	delp[idx]=u;
}
void restore(int u){
	int idx=u;
	BIT.update(dfn[u],-1);
	while(u!=delp[idx]) C[top[u]]--,u=fa[top[u]];
}
int main(){
	read(n),read(q),read(k),len=sqrt(n);
	for(int x,y,t=n;--t;){
		read(x),read(y);
		add(x,y),add(y,x);
	}
	for(int i=1;i<=n;i++) id[i]=(i-1)/len+1,st[i]=n+1;
	cnt=id[n];
	for(int i=1;i<=cnt;i++) bl[i]=br[i-1]+1,br[i]=(i==cnt?n:i*len);
	for(int i=1;i<=q;i++) read(furry[i].l),read(furry[i].r),furry[i].id=i;
	sort(furry+1,furry+q+1,cmp),BIT.size(n),dfs1(1,0),dfs2(1,1);
	for(int i=1;i<=n;i++) num[top[i]].emplace_back(make_pair(dfn[i],i));
	for(int i=1;i<=n;i++) sort(num[i].begin(),num[i].end());
	int l=1,r=0,res=0,cur=0;
	for(int i=1;i<=q;i++){
		if(id[furry[i].l]==id[furry[i].r]){
			for(int j=l;j<=r;j++) restore(j);
			l=1,r=0,res=0;
			for(int j=furry[i].l;j<=furry[i].r;j++) update(j,res);
			ans[furry[i].id]=res;
			for(int j=furry[i].l;j<=furry[i].r;j++) restore(j);
			continue;
		}
		int now=id[furry[i].l];
		if(now!=cur){
			for(int j=l;j<=r;j++) restore(j);
			l=br[now],r=l-1,cur=now,res=0;
		}
		while(r<furry[i].r) update(++r,res);
		int pos=l,tmp=0;
		while(furry[i].l<pos) update(--pos,tmp);
		ans[furry[i].id]=max(res,tmp);
		while(pos<l) restore(pos++);
	}
	for(int i=1;i<=q;i++) write(ans[i],'\n');
	return 0;
}
```

但是我惊奇地发现这之比我两只 $\log$ 快 $1$ 秒！ qwq

## 后记

这题的树链剖分方法是一大亮点，值得一做。
