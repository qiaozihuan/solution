Top Tree 维护树上 DDP。

如果还不会静态 Top Tree，非常建议看[楼上的题解](https://www.luogu.com.cn/article/42ajqoux)学习，我们假定已经学会了静态 Top Tree，本文将讲解如何维护本题信息。

我们可以把点权转化成边权，将一个点的点权存储在其父边上。但根节点没有父亲，我们就新建一个虚根，作为根节点的父亲节点。

考虑如何 Rake 和 Compress 两个簇，我们对于一个簇，存储 $f_{0/1,0/1}$ 表示是否选下界点（的父边），是否选上界点（的父边）。

Rake（$y\to x$）（$x,y$ 的上界点重合）：
```cpp
Cluster Rake(Cluster x,Cluster y){
	Cluster c;
	c.sz=x.sz+y.sz;
	c.f[0][0]=x.f[0][0]+max(y.f[0][0],y.f[1][0]);
	c.f[0][1]=x.f[0][1]+max(y.f[0][1],y.f[1][1]);
	c.f[1][0]=x.f[1][0]+max(y.f[0][0],y.f[1][0]);
	c.f[1][1]=x.f[1][1]+max(y.f[0][1],y.f[1][1]);
	return c;
}
```
Compress（$y\to x$）（$x$ 的下界点和 $y$ 的上界点重合）：
```cpp
Cluster Compress(Cluster x,Cluster y){
	Cluster c;
	c.sz=x.sz+y.sz;
	c.f[0][0]=max(x.f[0][0]+y.f[0][0],x.f[1][0]+y.f[0][1]);
	c.f[0][1]=max(x.f[0][1]+y.f[0][0],x.f[1][1]+y.f[0][1]);
	c.f[1][0]=max(x.f[0][0]+y.f[1][0],x.f[1][0]+y.f[1][1]);
	c.f[1][1]=max(x.f[0][1]+y.f[1][0],x.f[1][1]+y.f[1][1]);
	return c;
}
```
查询答案（注意虚根的父边是不能选的）：
```cpp
max(tr[rt].c.f[0][0],tr[rt].c.f[1][0]);
```
总时间复杂度：$O(n+m\log n)$。可能有点卡常，注意使用快读快输，否则可能 TLE on #10。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
struct IO {
#define MAXSIZE (1 << 20)
#define isdigit(x) (x >= '0' && x <= '9')
  char buf[MAXSIZE], *p1, *p2;
  char pbuf[MAXSIZE], *pp;
#if DEBUG
#else
  IO() : p1(buf), p2(buf), pp(pbuf) {}

  ~IO() { fwrite(pbuf, 1, pp - pbuf, stdout); }
#endif
  char gc() {
#if DEBUG  // ??,?????
    return getchar();
#endif
    if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
    return p1 == p2 ? ' ' : *p1++;
  }

  void read(int &x) {
    bool neg = false;
    x = 0;
    char ch = gc();
    for (; !isdigit(ch); ch = gc())
      if (ch == '-') neg = true;
    if (neg)
      for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
    else
      for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
  }

  void read(char *s) {
    char ch = gc();
    for (; isspace(ch); ch = gc());
    for (; !isspace(ch); ch = gc()) *s++ = ch;
    *s = 0;
  }

  void read(char &c) { for (c = gc(); isspace(c); c = gc()); }

  void push(const char &c) {
#if DEBUG  // ??,?????
    putchar(c);
#else
    if (pp - pbuf == MAXSIZE) fwrite(pbuf, 1, MAXSIZE, stdout), pp = pbuf;
    *pp++ = c;
#endif
  }

  void write(long long x) {
    bool neg = false;
    if (x < 0) {
      neg = true;
      push('-');
    }
    static int sta[40];
    int top = 0;
    do {
      sta[top++] = x % 10;
      x /= 10;
    } while (x);
    if (neg)
      while (top) push('0' - sta[--top]);
    else
      while (top) push('0' + sta[--top]);
  }

  void write(long long x, char lastChar) { write(x), push(lastChar); }
} io;
#define MAXN 1000005
#define inf 1000000000
struct Cluster{
	int sz,f[2][2];
	Cluster(){}
	Cluster(int w):sz(1){
		f[0][0]=f[0][1]=0;
		f[1][0]=w;
		f[1][1]=-inf;
	}
};
Cluster Rake(Cluster x,Cluster y){
	Cluster c;
	c.sz=x.sz+y.sz;
	c.f[0][0]=x.f[0][0]+max(y.f[0][0],y.f[1][0]);
	c.f[0][1]=x.f[0][1]+max(y.f[0][1],y.f[1][1]);
	c.f[1][0]=x.f[1][0]+max(y.f[0][0],y.f[1][0]);
	c.f[1][1]=x.f[1][1]+max(y.f[0][1],y.f[1][1]);
	return c;
}
Cluster Compress(Cluster x,Cluster y){
	Cluster c;
	c.sz=x.sz+y.sz;
	c.f[0][0]=max(x.f[0][0]+y.f[0][0],x.f[1][0]+y.f[0][1]);
	c.f[0][1]=max(x.f[0][1]+y.f[0][0],x.f[1][1]+y.f[0][1]);
	c.f[1][0]=max(x.f[0][0]+y.f[1][0],x.f[1][0]+y.f[1][1]);
	c.f[1][1]=max(x.f[0][1]+y.f[1][0],x.f[1][1]+y.f[1][1]);
	return c;
}
int cnt=0,rt;
struct Tree{
	int ls,rs,fa,op;
	Cluster c;
	Tree(){}
	Tree(int ls,int rs,int op):ls(ls),rs(rs),fa(0),op(op),c(){}
}tr[MAXN*2];
int New(int w){
	tr[++cnt].c=Cluster(w);
	return cnt;
}
void Update(int c){
	if(tr[c].op==0) return ;
	tr[c].c=(tr[c].op==1?Rake:Compress)(tr[tr[c].ls].c,tr[tr[c].rs].c);
	tr[tr[c].ls].fa=c;tr[tr[c].rs].fa=c;
}
int Merge(int u,int v,int op){
	tr[++cnt]=Tree(u,v,op);
	Update(cnt);
	return cnt;
}
int n,m,a[MAXN];
vector<int> e[MAXN];
int fa[MAXN],dep[MAXN],sz[MAXN],son[MAXN];
int clu[MAXN];
void dfs1(int u,int f){
	fa[u]=f;dep[u]=dep[f]+1;sz[u]=1;
	for(int v:e[u]){
		if(v!=f){
			clu[v]=New(a[v]);
			dfs1(v,u);
			sz[u]+=sz[v];
			if(sz[v]>sz[son[u]]){
				son[u]=v;
			}
		}
	}
}
int top[MAXN];
void dfs2(int u,int ftop){
	top[u]=ftop;
	if(!son[u]) return ;
	dfs2(son[u],ftop);
	for(int v:e[u]){
		if(v!=fa[u]&&v!=son[u]){
			dfs2(v,v);
		}
	}
}
int DAC(int l,int r,int op,const vector<int> &v){
	if(l==r) return v[l];
	int sum=0;
	For(i,l,r){
		sum+=tr[v[i]].c.sz;
	}
	int now=0,mid=r-1;
	For(i,l,r-1){
		now+=tr[v[i]].c.sz;
		if(now*2>=sum){
			mid=i;
			break;
		}
	}
	return Merge(DAC(l,mid,op,v),DAC(mid+1,r,op,v),op);
}
int Build(int x){
	vector<int> Compress;
	if(clu[x]) Compress.push_back(clu[x]);
	int u=x;
	while(son[u]){
		vector<int> Rake;
		for(int v:e[u]){
			if(v!=fa[u]&&v!=son[u]){
				Rake.push_back(Build(v));
			}
		}
		if(Rake.empty()){
			Compress.push_back(clu[son[u]]);
		}else{
			Compress.push_back(Merge(clu[son[u]],DAC(0,Rake.size()-1,1,Rake),1));
		}
		u=son[u];
	}
	return DAC(0,Compress.size()-1,2,Compress);
}
void modify(int x,int y){
	tr[x].c=Cluster(y);
	while(tr[x].fa){
		Update(tr[x].fa);
		x=tr[x].fa;
	}
}
int main(){
	io.read(n);io.read(m);
	For(i,1,n){
		io.read(a[i]);
	}
	For(i,1,n-1){
		int u,v;
		io.read(u);io.read(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	e[n+1].push_back(1);
	e[1].push_back(n+1);
	dfs1(n+1,0);
	dfs2(n+1,n+1);
	rt=Build(n+1);
	int last=0;
	while(m--){
		int x,y;
		io.read(x);io.read(y);
		x^=last;
		modify(clu[x],y);
		last=max(tr[rt].c.f[0][0],tr[rt].c.f[1][0]);
		io.write(last,'\n');
	}
	return 0;
}
```
:::
