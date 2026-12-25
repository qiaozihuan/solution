# 思路：
由于模板树是固定的，所以每次加入的子树是很容易表示出来，即记一下根节点，然后很容易想到把每次加入的子树缩成一个点加到大树里。

对于询问直接分讨：
- 两个点在大树的同一个点中：直接在原树上求解就行。
- 不在大树的同一个点中，且在大树上一个点所在的点是另一个点所在点的祖先：定义交点表示两个大树上的点的真实接上去的点。在把大树上两个点接起来时，把大树下面的点上记一下接的点在模板树上的对应编号，再倍增一下就能求出大树上有祖先关系的两个点的交点。设查询点对为 $(x,y)$，$u$ 为查询的点对在大树上深度大的点，$v$ 为小的点， 那么答案就为 $x$ 到大树上所在点在模板树上的根的距离，加上 $u$ 到 $v$ 在大树上的距离，在加上模板树上 $u$ 和 $v$ 的交点到 $x$ 的距离。
- 最后一种和第二种类似，即两个点没有祖先管系，只需要在第二种情况的基础上变成两个点分别到两个点 lca 的距离就行。

分讨比较抽象，还有一些开闭区间的细节，建议画个图，然后就很明显了。

题目还要求要维护编号，这个就很简单，只需要记一下每次加入的子树的大小，做一个前缀和，二分一下就能知道一个点在大树上的点是哪一个和是第几个，由于题目钦定了编号的排列顺序，所以要求出这个点是模板树上的哪个点就是求一个原树上子树内的 $k$ 大值，$k$ 为还要在大树的这个点里找几个点，这里我用了个线段树合并，也可以把 dfs 序拍下来用主席树做。

# Code：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'A'||ch>'Z')ch=getch();while(ch>='A'&&ch<='Z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n,m,q;
namespace Elaina
{
	struct segt
	{
		int l,r,val;
	}t[1000005<<3];
	int rt[100005<<1],cnt;
	#define mid (l+r>>1)
	inline void update(int root){t[root].val=t[t[root].l].val+t[t[root].r].val;}
	void insert(int x,int v,int &root,int l=1,int r=n)
	{
		if(!root) root=++cnt;
		if(l==r)
		{
			t[root].val+=v;
			return;
		}
		if(x<=mid) insert(x,v,t[root].l,l,mid);
		else insert(x,v,t[root].r,mid+1,r);
		update(root);
	}
	int merge(int x,int y,int l=1,int r=n)
	{
		if(!x||!y) return x|y;
		int cur=++cnt;
		if(l==r)
		{
			t[cur].val=t[x].val+t[y].val;
			return cur;
		}
		t[cur].l=merge(t[x].l,t[y].l,l,mid);t[cur].r=merge(t[x].r,t[y].r,mid+1,r);
		update(cur);
		return cur;
	}
	int query(int k,int root,int l=1,int r=n)
	{
		if(!root) return 0;
		if(l==r) return l; 
		if(t[t[root].l].val<k) return query(k-t[t[root].l].val,t[root].r,mid+1,r);
		return query(k,t[root].l,l,mid);
	}
	#undef mid
}
struct tree
{
	struct node
	{
		int nxt,to,val;
	}e[114514<<1];
	int head[114514],cnt_edge;
	void add_edge(int u,int v,int w)
	{
		e[++cnt_edge].to=v;
		e[cnt_edge].nxt=head[u];
		e[cnt_edge].val=w;
		head[u]=cnt_edge;
	}
	int f[114514],top[114514],dep[114514],dis[114514],siz[114514],son[114514];
	void dfs1(int u,int fa,int op)
	{
		f[u]=fa;
		dep[u]=dep[fa]+1;
		siz[u]=1;
		if(op) Elaina::insert(u,1,Elaina::rt[u]);
		for(int i=head[u];i;i=e[i].nxt)
		{
			int v=e[i].to;
			if(v==fa) continue;
			dis[v]=dis[u]+e[i].val;
			dfs1(v,u,op);
			if(op) Elaina::rt[u]=Elaina::merge(Elaina::rt[u],Elaina::rt[v]);
			siz[u]+=siz[v];
			if(siz[v]>siz[son[u]]) son[u]=v;
		}
	}
	void dfs2(int u,int t)
	{
		top[u]=t;
		if(son[u]) dfs2(son[u],t);
		for(int i=head[u];i;i=e[i].nxt)
		{
			int v=e[i].to;
			if(v==f[u]||v==son[u]) continue;
			dfs2(v,v); 
		}
	}
	int lca(int x,int y)
	{
		while(top[x]!=top[y])
		{
			if(dep[top[x]]<dep[top[y]]) swap(x,y);
			x=f[top[x]];
		}
		return dep[x]<dep[y]?x:y;
	}
	int calc(int x,int y){return dis[x]+dis[y]-2*dis[lca(x,y)];}
}t[2];
int sum[114514],cnt;
int p[114514],rt[114514];
int f[114514][20];
pair<int,int>find(int id)
{
	int l=1,r=cnt;
	int res=0;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(sum[mid]<id) res=mid,l=mid+1;
		else r=mid-1; 
	}
	++res;
	return {res,Elaina::query(id-sum[res-1],Elaina::rt[rt[res]])};
}
int findp(int x,int y){for(int i=19;~i;i--)if(t[1].dep[f[x][i]]>t[1].dep[y]) x=f[x][i];return x;}
signed main()
{
	read(n,m,q);
	for(int i=1;i<n;i++)
	{
		int u,v;
		read(u,v);
		t[0].add_edge(u,v,1);t[0].add_edge(v,u,1);
	}
	t[0].dfs1(1,0,1);t[0].dfs2(1,1);
	sum[++cnt]=n;rt[1]=1;
	for(int i=1;i<=m;i++)
	{
		int a,b;
		read(a,b);
		pair<int,int>tmp=find(b);
		++cnt;
		rt[cnt]=a;p[cnt]=tmp.second;f[cnt][0]=tmp.first;
		int w=t[0].dis[tmp.second]-t[0].dis[rt[tmp.first]]+1;
		t[1].add_edge(tmp.first,cnt,w);t[1].add_edge(cnt,tmp.first,w);
//		cout<<tmp.first<<" "<<cnt<<" "<<w<<endl;
		sum[cnt]=sum[cnt-1]+t[0].siz[a];
		for(int j=1;j<20;j++) f[cnt][j]=f[f[cnt][j-1]][j-1];
	}
	t[1].dfs1(1,0,0);t[1].dfs2(1,1);
	while(q--)
	{
		int x,y;
		read(x,y);
		pair<int,int>u=find(x),v=find(y);
//		cout<<u.first<<" "<<u.second<<" "<<v.first<<" "<<v.second<<endl;
		if(u.first==v.first)
		{
			write(t[0].calc(u.second,v.second));putch('\n');
			continue;
		}
		if(t[1].lca(u.first,v.first)==v.first) swap(u,v);
		int ans=0;
		if(t[1].lca(u.first,v.first)==u.first)
		{
			ans+=t[0].dis[v.second]-t[0].dis[rt[v.first]];
			ans+=t[1].calc(v.first,findp(v.first,u.first))+1;
			ans+=t[0].calc(p[findp(v.first,u.first)],u.second);
		}
		else
		{
			ans+=t[0].dis[u.second]-t[0].dis[rt[u.first]]+t[0].dis[v.second]-t[0].dis[rt[v.first]];
			int tmp=t[1].lca(u.first,v.first);
			ans+=t[1].calc(u.first,findp(u.first,tmp))+t[1].calc(v.first,findp(v.first,tmp))+2;
			ans+=t[0].calc(p[findp(u.first,tmp)],p[findp(v.first,tmp)]);
		}
		write(ans),putch('\n');
	}
	flush();
}
```
