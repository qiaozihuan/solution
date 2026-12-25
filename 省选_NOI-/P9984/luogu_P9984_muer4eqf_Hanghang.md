牛牛牛题

小 H 在不清醒 3h 后，意识到他会做了，很快地写完了，因为些神秘细节导致最后 ```2s``` 提交，因为 ``define int long long`` 以及不写光速幂，遗憾败北。

回到正题，把标号看成权值，那么我们只会选择最小生成树上的边，原因显然。

注意到维护的这个值就是一个固定 ```base``` 的哈希值，我们转而来维护哈希。

先看到链的部分分，感觉，非常的有趣，这种跟最大最小有关的大概率也就那几种，扫描线+单调栈，最值分治，以及小 H 想了很久才意识到的克鲁斯卡尔重构树。

具体而言，按照权值从小到大加边，每次合并两颗子树，维护每个点实时的哈希值，具体意义为这个点为起点遍历整个连通块的代价。设当前边为 $(x,y)$ ，权值为 $z$ ，我们先将两颗子树末尾加入 $z$ ，然后再互相加即可。

注意：线段树需要支持的是区间哈希值后面叠加哈希，单点查询，单点查询那么也就不需要 ```pushup``` 这样可以预处理 ```10``` 的幂不用写光速幂（不要问我怎么知道的）

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const ll N=4e5+3,H=1e9+7;
int n,m,tim,f[N],val[N],st[N],ed[N],pos[N],dfn[N],ch[N][2];
ll pw[N];
int F(int x){return f[x]==x?x:f[x]=F(f[x]);}
struct Nod{int x,y;}a[N];
void Dfs(int x)
{
	st[x]=tim+1;
	if(!ch[x][0])tim++,pos[x]=tim,dfn[tim]=x;
	else Dfs(ch[x][0]),Dfs(ch[x][1]);
	ed[x]=tim;
}
struct Tree
{
	ll val,len;
	friend Tree operator +(Tree a,Tree b)
	{
		return {(a.val*pw[b.len]+b.val)%H,a.len+b.len};
	}
}tr[N*4],tag[N*4];
struct SegmentTree
{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mi ((l+r)>>1)
	void Up(int p){tr[p]=tr[ls]+tr[rs];}
	void Add(int p,Tree d){tr[p]=tr[p]+d;tag[p]=tag[p]+d;}
	void Down(int p){Add(ls,tag[p]);Add(rs,tag[p]);tag[p].val=tag[p].len=0;}
	void Upd(int L,int R,int p,int l,int r,Tree d)
	{
		if(L<=l&&r<=R){Add(p,d);return;}
		Down(p);
		if(L<=mi)Upd(L,R,ls,l,mi,d);
		if(R>mi)Upd(L,R,rs,mi+1,r,d);
	}
	Tree Ask(int k,int p,int l,int r)
	{
		if(l==r)return tr[p];
		Down(p);
		return k<=mi?Ask(k,ls,l,mi):Ask(k,rs,mi+1,r); 
	}
}T; 
int main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;ll tot=n;pw[0]=1;
	for(int i=1;i<N;i++)pw[i]=pw[i-1]*10%H;
	for(int i=1;i<=2*n;i++)f[i]=i;
	for(int i=1;i<=m;i++)cin>>a[i].x>>a[i].y;
	for(int i=1;i<=m;i++)
	{
		int x=F(a[i].x),y=F(a[i].y);
		if(F(x)==F(y))continue;
		f[x]=f[y]=++tot;val[tot]=i;
		ch[tot][0]=x;ch[tot][1]=y;
	}
	Dfs(tot);
	for(int i=n+1;i<=tot;i++)
	{
		Tree px=T.Ask(pos[a[val[i]].x],1,1,n),py=T.Ask(pos[a[val[i]].y],1,1,n);
		T.Upd(st[i],ed[i],1,1,n,{val[i],1});
		T.Upd(st[ch[i][0]],ed[ch[i][0]],1,1,n,py);
		T.Upd(st[ch[i][1]],ed[ch[i][1]],1,1,n,px);
	}
	for(int i=1;i<=n;i++)cout<<T.Ask(pos[i],1,1,n).val<<'\n'; 
}
```
