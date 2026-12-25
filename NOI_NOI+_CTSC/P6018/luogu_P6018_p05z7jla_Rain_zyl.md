## 题目大意

给定一颗带点权的树，要求支持以下操作：

- 将与一个点相邻的点的点权加一

- 修改一个点的点权

- 查询与一个点相邻节点的异或和

## 题目分析

与一个点相邻的点是一个反直觉的题设。不过可以很容易想到将其转为儿子加父亲。

而对于异或和来讲，可以用 trie 树维护。这样后两个操作其实都很板，关键在第一个操作。

对于第一个操作，父亲相当于单点修改。而对于儿子则是要全局加 $1$。加一这个东西和二进制结合在一起看起来就很可做了。简单模拟发现，对于一个二进制数，加一相当于将其低位连续的 $1$ 置 $0$，并将从低位起第一个 $0$ 置 $1$，这在 trie 树上是非常好模拟的，每次交换 $0$ 儿子和 $1$ 儿子，然后递归处理 $0$ 儿子即可。

不过这时候修改儿子不能直接修改其点权，导致要查询其点权时有麻烦。但可以发现一个点只有在其父亲要被操作才会出现这种麻烦，用一个懒标记记录即可。复杂度 $O(n\log V)$，其中 $V$ 表示点权可能的最大值。

- 补充

这题虽然没怎么卡常数，但还是可以优化一下自己的代码的。

很多同学都用左右儿子的信息合并成当前节点的信息，根节点的信息就是答案。但可以注意到，对于每个 trie 树，要知道所有元素的异或和，只需要知道每个深度中 $1$ 节点的 siz 之和的奇偶性。所以可以直接统计这个值。但在 $1$ 操作时，我们还要记录两个儿子的 siz，这个用标记永久化可以使得代码效率高很多，这样没有 pushup 的函数调用，代码也更为丝滑，轻松拿到[最优解](https://www.luogu.com.cn/record/132549143)。比第二快了很多。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(int x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =5e5+5;
using namespace std; 
int n=read(),m=read(),tot=n,root[N],laz[N],h[N],a[N],to[N<<1],nxt[N<<1],cnt; 
bool ct[N][21];
inline void add(int a,int b){
	to[++cnt]=b,nxt[cnt]=h[a],h[a]=cnt;
}
struct node{
	int son[2];
	bool siz;
}trie[M]; 
inline void insert(int rt,int x){
	if(!rt)return;
	int pr=rt;
	rep(p,0,19){
		ct[pr][p]^=x&1,trie[rt].siz^=1;
		if(!trie[rt].son[x&1])trie[rt].son[x&1]=++tot;
		rt=trie[rt].son[x&1],x>>=1;
	}
}
inline void Plus(int now,int rt,int p){
	if(!now)return;
	swap(trie[now].son[0],trie[now].son[1]);
	if(trie[trie[now].son[0]].siz^trie[trie[now].son[1]].siz)ct[rt][p]^=1;
	Plus(trie[now].son[0],rt,p+1);
}
inline int query(int x){
	int ans=0;
	rep(i,0,19)ans+=ct[x][i]<<i;
	return ans;
}
int f[N];
inline int got(int x){
	if(!x)return 0;
	return a[x]+laz[f[x]];
}
inline void dfs(int x,int fa){
	root[x]=x,f[x]=fa;
	e(x)if(y^fa)insert(x,a[y]),dfs(y,x);
}
inline void modify(int x,int k){ 
	if(!x)return; 
	insert(f[x],got(x)),a[x]+=k,insert(f[x],got(x));
}
int main(){
    for(int i=1,x,y;i^n;i++)x=read(),y=read(),add(x,y),add(y,x);
	rep(i,1,n)a[i]=read();
	dfs(1,0);
	for(int i=1,opt,x;i<=m;i++){
		opt=read(),x=read();
		if(opt==1)laz[x]++,Plus(x,x,0),modify(f[x],1);
		else if(opt==2)modify(x,-read());	
		else pf(query(x)^got(f[x])),putchar('\n'); 
	}
	return 0;
}
```
