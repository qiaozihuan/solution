### [SvT](https://www.luogu.com.cn/problem/P7409)

学习了如何建立后缀树，后缀树的本质其实就是压位的 trie，又因为追求极限的压位，可能会把本来的某一个后缀压没，所以对于每一个后缀，都要加一个特殊标识符来确定他的位置。

![](https://cdn.luogu.com.cn/upload/image_hosting/7az962wd.png)

这就是一个后缀树，考虑如何使用 $\text{SAM}$ 来建立他。首先 $\text{SAM}$ 的东西都是从头添加，所以要反过来。

容易发现 $\text{SAM}$ 也是高度压位的，那么对于反过来的 $\text{SAM}$，记录下每一个位置的结束点，那么他包含的字符中一定有原串以此为开始的后缀。

首先，对于每一个点缀一个 $\text{\$}$ 孩子表示它是一个后缀，容易发现原本 $\text{SAM}$ 上一个点对应的是一段长度，不好处理，但是现在，每个节点肯定最多只包含一个终止节点。

又因为 $mx$ 不可能超过以这个节点开始的后缀，因为超过了他们也就不会在同一个 endpos 集合里了。

那么后缀树直接就是此时的 parent tree 了。边权就是连接两点的 $mx$ 之差。

然后简单树形 dp 就可以了。

注意，这道题目有点卡常，建议使用 $O(1) \text{lca}$ 来建立虚树。

```cpp
#include<bits/stdc++.h>
#define N 1000005
using namespace std;
int read()
{
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int n,m,id[N],last=1,tot=1,mx[N],fa[N],ch[N][27];
long long ans;
char c[N];
stack<int> t;
struct fig
{
	struct tree
	{
		int to,next,w;
	}k[N*2];
	int head[N],tot,dep[N],dis[N],cnt,dfn[N],siz[N],num,id[N],fa[N];
	void clear(int n)
	{
		for(int i=1;i<=n;i++)
		{
			head[i]=dep[i]=dis[i]=dfn[i]=siz[i]=0;
			fa[i]=0;
		}
		tot=cnt=num=0;
	}
	int sum=0,u[N*2],kl[N*2];
	struct point
	{
		int u,w;
	}st[N*2][21];
	point mn(point a,point b)
	{
		if(a.w<b.w)return a;
		return b;
	}
	void build()
	{
		for(int i=1;i<=sum;i++)st[i][0]=point{u[i],dep[u[i]]};
		for(int i=1;i<=20;i++)
		{
			for(int j=1;j<=sum;j++)
			st[j][i]=mn(st[j][i-1],st[j+(1<<(i-1))][i-1]);
		}
	}
	void add(int from,int to,int val)
	{
		k[++tot].to=to;
		k[tot].w=val;
		k[tot].next=head[from];
		head[from]=tot;
	}
	void dfs(int now,int f)
	{
		dep[now]=dep[f]+1;dfn[now]=++cnt;
		u[++sum]=now;kl[now]=sum;fa[now]=f;
		for(int i=head[now];i;i=k[i].next)
		{
			if(k[i].to==f)continue;
			dis[k[i].to]=dis[now]+k[i].w;
			dfs(k[i].to,now);
			u[++sum]=now;
		}
	}
	int lca(int a,int b)
	{
		if(kl[a]>kl[b])swap(a,b);
		a=kl[a];b=kl[b];
		int len=__lg(b-a+1);
		return mn(st[a][len],st[b-(1<<len)+1][len]).u;
	}
	int get(int a,int b)
	{
		if(dep[a]<dep[b])swap(a,b);
		return dis[a]-dis[b]; 
	}
	void solve(int now)
	{
		for(int i=head[now];i;i=k[i].next)
		{
			if(k[i].to==fa[now])continue;
			solve(k[i].to);
			ans+=1ll*siz[now]*siz[k[i].to]*dis[now];
			siz[now]+=siz[k[i].to];
		}
	}
}T1,T2;
void Push(int c)
{
	int np=++tot,p=last;last=np;mx[np]=mx[p]+1;
	for(;p&&!ch[p][c];p=fa[p])ch[p][c]=np;
	if(p==0)
	{
		fa[np]=1;
		return ;
	}
	int q=ch[p][c];
	if(mx[q]==mx[p]+1)fa[np]=q;
	else
	{
		int nq=++tot;
		mx[nq]=mx[p]+1;
		fa[nq]=fa[q];
		fa[q]=fa[np]=nq;
		for(int i=1;i<=26;i++)ch[nq][i]=ch[q][i];
		for(;p&&ch[p][c]==q;p=fa[p])ch[p][c]=nq;
	}
}
bool cmp(int a,int b){return T1.dfn[a]<T1.dfn[b];}
signed main()
{
	n=read();m=read();
	scanf("%s",c+1);
	for(int i=n;i>=1;i--)
	{
		Push(c[i]-'a'+1);
		id[i]=last;
	}
	for(int i=2;i<=tot;i++)T1.add(fa[i],i,mx[i]-mx[fa[i]]);
	T1.dfs(1,0);
	T1.build();
	int s,p[N];
	while(m--)
	{
		s=read();ans=0;
		for(int i=1;i<=s;i++)p[i]=id[read()];
		sort(p+1,p+1+s,cmp);
		t.push(1);T2.id[1]=++T2.num;
		for(int i=1;i<=s;i++)
		{
			if(p[i]==1)
			{
				T2.siz[1]=1;
				continue;
			}
			if(p[i]==p[i-1])continue;
			int x=p[i],y=0;
			while(T1.lca(t.top(),x)!=t.top())
			{
				y=t.top();t.pop();
				if(T1.lca(t.top(),x)!=t.top())T2.add(T2.id[t.top()],T2.id[y],T1.get(t.top(),y));
			}
			if(y)
			{
				int z=T1.lca(y,x);
				if(z!=t.top())t.push(z),T2.id[z]=++T2.num;
				T2.add(T2.id[z],T2.id[y],T1.get(z,y));
			}
			T2.id[x]=++T2.num;
			T2.siz[T2.num]=1;
			t.push(x);
		}
		while(t.size()>1)
		{
			int x=t.top();t.pop();
			T2.add(T2.id[t.top()],T2.id[x],T1.get(x,t.top()));
		} 
		T2.dfs(1,0);
		T2.solve(1);
		T2.clear(T2.num);
		cout<<ans<<"\n";
	}
	return 0;
}
```
