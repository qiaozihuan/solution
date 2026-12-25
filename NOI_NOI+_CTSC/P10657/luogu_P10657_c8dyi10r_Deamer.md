考虑用 LCT 维护。

主要看第二个操作。

发现第二个操作其实就是求边双点的个数。

然后维护缩边双是 LCT 的经典操作。

我们并不是把边双真的缩起来，而是用并查集维护，一个点双的点的祖先指向这个点双的代表节点。

发现我们出现点双时，这个点双的所有点构成一个 Splay。所以为了方便采用根节点为代表节点。然后断掉根节点与子树的边，并把子树内的所有点的父亲指向根节点。

然后实现：

```cpp
void Del(int x,int y){
	if(!x) return ;
	h[x]=y;
	val[y]+=val[x];
	Del(lc,y); Del(rc,y);
}

void Link(int x,int y){
	if(x==y) return ;
	Makeroot(x);
	if(Findroot(y)!=x){
		f[x]=y;
		return ;
	}
	Del(rc,x); rc=0;
	Push_up(x);
}
```

然后有个细节需要注意，就是在操作时，不要用原点，而是用它的代表节点。

所以 Access 函数需要改成这样：

```cpp
void Access(int x){
	for(int y=0;x;y=x,x=f[y]=find(f[x])) { Splay(x); rc=y; Push_up(x); }
}
```

然后再维护一下 size 就做完了。

###  _Code:_ 

```cpp
#include<bits/stdc++.h>
using namespace std;
#define lc c[x][0]
#define rc c[x][1]
const int N=3e5+10;
int n,m,C;
int a[N],b[N];
int c[N][2],f[N],V[N],tag[N],st[N];
int siz[N];
struct E {
	int u,v;
	bool operator < (const E &a) const {
		if(u!=a.u) return u<a.u;
		return v<a.v;
	}
}G[N];
int vis[N],h[N],ans[N],op[N];

int find(int x) { return h[x]==x ? x : h[x]=find(h[x]) ; }

bool nroot(int x) { return c[f[x]][0]==x || c[f[x]][1]==x ; }

void Push_up(int x) { V[x]=V[lc]+V[rc]+1; }

void Push_r(int x) { int t=lc;lc=rc;rc=t;tag[x]^=1; }

void Push_down(int x){
	if(tag[x]){
		if(lc) Push_r(lc);
		if(rc) Push_r(rc);
		tag[x]=0;
	}
}

void Rotate(int x){
	int y=f[x],z=f[y],cur=c[y][1]==x,t=c[x][!cur];
	if(nroot(y)) c[z][c[z][1]==y]=x; c[x][!cur]=y; c[y][cur]=t;
	if(t) f[t]=y;
	f[y]=x; f[x]=z;
	Push_up(y);
}

void Splay(int x){
	int y=x,z=0,top=0;
	st[++top]=y;
	while(nroot(y)) st[++top]=y=f[y];
	while(top) Push_down(st[top--]);
	while(nroot(x)){
		y=f[x]; z=f[y];
		if(nroot(y)) Rotate((c[y][0]==x)^(c[z][0]==y) ? x : y);
		Rotate(x); 
	}
	Push_up(x);
}

void Access(int x){
	for(int y=0;x;y=x,x=f[y]=find(f[x])) { Splay(x); rc=y; Push_up(x); }
}

void Makeroot(int x) { Access(x); Splay(x); Push_r(x); }

int Findroot(int x){
	Access(x); Splay(x);
	Push_down(x);
	while(lc) { Push_down(x=lc);  }
	Splay(x);
	return x;
}

void Split(int x,int y){ Makeroot(x); Access(y); Splay(y); }

void Del(int x,int y){
	if(!x) return ;
	h[x]=y;
	siz[y]+=siz[x];
	Del(lc,y); Del(rc,y);
}

void Link(int x,int y){
	if(x==y) return ;
	Makeroot(x);
	if(Findroot(y)!=x){
		f[x]=y;
		return ;
	}
	Del(rc,x); rc=0;
	Push_up(x);
}

int main(){
	scanf("%d%d%d",&n,&m,&C);
	for(int i=1;i<=n;i++) { h[i]=i; V[i]=siz[i]=1; }
	int u,v;
	for(int i=1;i<=m;i++){
		scanf("%d%d",&u,&v);
		Link(find(u),find(v));
	}
	for(int i=1;i<=C;i++){
		scanf("%d%d",&u,&v);
		Link(find(u),find(v));
		int x=find(u),y=find(v);
		if(x!=y){
			printf("No\n");
			continue;
		}
		printf("%d\n",siz[x]);
	}
	return 0;
}
```

然后这个推荐两个可以用 LCT 缩边双的题：

[P2542 [AHOI2005] 航线规划](https://www.luogu.com.cn/problem/P2542)

[P10658 BZOJ2959 长跑](https://www.luogu.com.cn/problem/P10658)
