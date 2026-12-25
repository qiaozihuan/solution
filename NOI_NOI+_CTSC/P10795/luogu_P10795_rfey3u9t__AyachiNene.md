# 思路：
由于 $t$ 的限制较弱，所以先只考虑 $v$ 的限制。发现枚举题目给的式子中的 $i$ 或 $j$ 是难以计算所有路径的贡献的，假设枚举 $i$，那么 $j$ 和 $x$ 会构成偏序关系难以维护。考虑枚举 $x$，发现这时答案就很好维护，假设 $v_x$ 是全局的最小值，那么只用找比 $v_x$ 小的点的个数和比 $v_x$ 大的个数乘起来，还有相反的路径也算上就行了。现在考虑 $t$ 的限制，由于要找最小的 $t$，想到 Kruskal，令一条边 $(x,y)$ 的边权为 $\min(t_x,t_y)$。发现只建最大生成树难以维护，想到建重构树，这样路径问题就转化为子树问题，随便什么算法都能做，这里就不讲了。
# Code:
用的线段树合并。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
struct node
{
	int nxt,to;
}e[200005];
int head[200005],cnt_edge;
void add_edge(int u,int v)
{
	e[++cnt_edge].to=v;
	e[cnt_edge].nxt=head[u];
	head[u]=cnt_edge;
}
int n;
int a[200005],b[200005];
struct edge
{
	int u,v,w;
	bool operator<(const edge &x)const{return a[w]>a[x.w];}
}edge[200005];
int cnt;
namespace Nene
{
	int f[200005];
	int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
}
namespace Elaina
{
	struct segt
	{
		int l,r,val;
	}t[1000005<<3];
	int cnt,rt[200005];
	#define mid (l+r>>1)
	void update(int root){t[root].val=t[t[root].l].val+t[t[root].r].val;}
	void insert(int x,int v,int &root,int l=1,int r=1e9)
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
	void merge(int &x,int y,int l=1,int r=1e9)
	{
		if(!x||!y){x=(x|y);return;}
		if(l==r)
		{
			t[x].val+=t[y].val;
			return;
		}
		merge(t[x].l,t[y].l,l,mid);merge(t[x].r,t[y].r,mid+1,r);
		update(x);
	}
	int query(int x,int y,int root,int l=1,int r=1e9)
	{
		if(!root) return 0;
		if(l>=x&&r<=y) return t[root].val;
		int res=0;
		if(x<=mid) res+=query(x,y,t[root].l,l,mid);
		if(y>mid) res+=query(x,y,t[root].r,mid+1,r);
		return res;
	}
}using Elaina::insert;using Elaina::query;using Elaina::merge;using Elaina::rt;
int ans;
int w[200005];
void dfs(int u)
{
	if(u<=n) insert(b[u],1,rt[u]);
	for(int i=head[u];i;i=e[i].nxt)
	{
		int v=e[i].to;
		dfs(v);	
		int wu1=query(1,b[w[u]],rt[u]),wu2=query(b[w[u]],1e9,rt[u]);
		int wv1=query(1,b[w[u]],rt[v]),wv2=query(b[w[u]],1e9,rt[v]);
		ans+=(wu1*wv2+wu2*wv1)*w[u];
//		cout<<u<<" "<<wu1<<" "<<wu2<<" "<<wu3<<endl;
//		cout<<v<<" "<<wv1<<" "<<wv2<<" "<<wv3<<" "<<(wu1*wv2+wu2*wv1-wu3*wv3)*w[u]<<endl<<endl;
		merge(rt[u],rt[v]);
	}
}
signed main()
{
	read(n);cnt=n;
	for(int i=1;i<=n;i++) read(a[i]);
	for(int i=1;i<=n;i++) read(b[i]);
	for(int i=1;i<=2*n;i++) Nene::f[i]=i;
	for(int i=1;i<n;i++) read(edge[i].u,edge[i].v),edge[i].w=a[edge[i].u]<a[edge[i].v]?edge[i].u:edge[i].v;
	sort(edge+1,edge+n);
	for(int i=1;i<=n;i++) ans+=i;
	for(int i=1;i<n;i++)
	{
		int fx=Nene::find(edge[i].u),fy=Nene::find(edge[i].v);
		if(fx==fy) continue;
		++cnt;
		Nene::f[fx]=Nene::f[fy]=cnt;
		w[cnt]=edge[i].w;
//		cout<<cnt<<' '<<fx<<" "<<edge[i].w<<"\n"<<cnt<<" "<<fy<<" "<<edge[i].w<<endl;
		add_edge(cnt,fx);add_edge(cnt,fy);
	}
	dfs(cnt);
	write(ans);
	flush();
}
```
