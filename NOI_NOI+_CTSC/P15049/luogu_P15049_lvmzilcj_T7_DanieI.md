你说得对，但是珂朵莉可爱。

---

需要支持回溯，不强制在线，考虑建出操作树。

所以我们现在需要支持合并、撤销、查询区间第 $k$ 小。

这道题要维护连通性，考虑使用可撤销并查集。

$n$ 是 $5 \times 10^5$ 量级的，看起来查询像是根号算法，考虑对值域分块。

这样可以保证每一块最多有 $B$ 个数，其中 $B$ 是块长。

考虑开一个 $sum_{x,block}$ 代表以 $x$ 为根的连通块第 $block$ 块中有多少个数，这个数组可以开 short 减少内存。

这样的话，我们可以按照如下的方法查询：

- 找到第 $k$ 小属于哪一块，这一步是 $O(\frac n B)$ 的。

- 枚举当前块的每一个数，找到对应点，这一步是 $B \log n$ 的。

合并直接维护一个并查集并累计对应的 $sum_{x,block}$ 就好，这一步是 $O(\log n+\frac n B)$ 的。

显然主要复杂度在于查询上，对其平衡一下复杂度，$\frac n B=B \log n$，得到 $B=\sqrt{\frac {n}{\log n}}$。

但是我们的内存是 $O(\frac {n^2}{B})$ 的，所以稍微开大一点，我这里开 $1000$ 跑的还是挺快的。

值域分块和可撤销并查集是封装起来的，因为写在一起觉得不是很好看。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5e5+5;
struct node{int x,id;}a[N];
int ans[N];vector<int> v[N];
struct edge{int op,x,y;}b[N];
struct Union_Find{//并查集 Uni
	int fa[N],h[N];//并查集 
	int st_x[N],st_y[N],st_h[N],top;//写一个栈记录变化 
	
	inline void init(int n){
		for(int i=1;i<=n;i++) fa[i]=i,h[i]=1;
	}
	
	inline int get(int x){
		if(x==fa[x]) return x;
		return get(fa[x]);
	}
	
	inline void merge(int x,int y){//合并 x 和 y
		st_x[++top]=x,st_y[top]=y,st_h[top]=h[x];
		fa[y]=x;h[x]+=(h[x]==h[y]);
	}
	
	inline void del(int x,int y,int hx){//撤销一次合并 
		fa[y]=y;h[x]=hx;top--;
	}
}Uni;
struct Val_Block{//值域分块 Block
	static const int P=505;
	int st[P],ed[P];short sum[N][P],block,num;
	#define belong(i) (i/block)
	
	inline void init(int n){
		block=1000,num=n/block;//记录块长和块的数量 
		for(int i=1;i<=n;i++){//记录从属，得到 st 和 ed 
			ed[belong(i)]=i;
			if(st[belong(i)]==0) st[belong(i)]=i;
		} 
		for(int i=1;i<=n;i++) sum[a[i].id][belong(i)]++;//每一个点在自己的位置有一个 
	}
	
	inline void merge(int x,int y){//合并 x 和 y 
		for(int i=0;i<=num;i++) sum[x][i]+=sum[y][i];
	}
	
	inline void del(int x,int y){//撤销 x 和 y 的合并 
		for(int i=0;i<=num;i++) sum[x][i]-=sum[y][i];
	}
	
	inline int ask(int x,int k){//查询 x 的第 k 小，返回对应值 
		x=Uni.get(x);int tmp=-1;
		for(int i=0;i<=num;i++){//找到第 k 小的对应块 
			if(k>sum[x][i]) k-=sum[x][i];
			else{tmp=i;break;}
		}
		if(tmp==-1) return -1;
		for(int i=st[tmp];i<=ed[tmp];i++){
			if(Uni.get(a[i].id)==x) k--;
			if(k==0) return a[i].x;
		}
	}
}Block;
/*
v 是操作树
b 中记录当前操作 
若 b[i].op==3，ans[i] 记录答案 
sum[i][j] 代表 i 的连通块中第 j 块有多少数 
每一块的出现次数都比较少，开 short 卡空间 
*/

inline int read(){
	int s=0;char ch=getchar();
	while(!isdigit(ch)) ch=getchar();
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s;
}

inline void write(int x){
	if(x>9) write(x/10);
	putchar(x%10+'0');
}

inline bool operator < (node x,node y){return x.x<y.x;}

inline void dfs(int id){
	bool tag=0;//记录是否发生了更改
	if(b[id].op==2){//合并 
		int x=Uni.get(b[id].x),y=Uni.get(b[id].y);
		if(x!=y){
			if(Uni.h[x]<Uni.h[y]) swap(x,y);//查询是谁合并到谁上 
			Uni.merge(x,y);Block.merge(x,y);tag=1;//合并 
		}
	}else if(b[id].op==1) ans[id]=Block.ask(b[id].x,b[id].y);//查询
	for(int i=0;i<v[id].size();i++) dfs(v[id][i]);
	if(tag){//撤销一次删除 
		int x=Uni.st_x[Uni.top];
		int y=Uni.st_y[Uni.top];
		int hx=Uni.st_h[Uni.top]; 
		Block.del(x,y);Uni.del(x,y,hx);
	}
}

signed main(){
	int n,m;cin>>n>>m;
	int gunmu=read();//这个 g 是滚木 
	for(int i=1;i<=n;i++) a[i]={i,i};
	sort(a+1,a+n+1);Block.init(n);Uni.init(n);//初始化值域分块、并查集 
	for(int i=1;i<=m;i++){//建立操作树 
		b[i].op=read();
		if(b[i].op==1){
			b[i].x=read(),b[i].y=read();
			v[i-1].push_back(i);
		}else if(b[i].op==2){
			b[i].x=read(),b[i].y=read();
			v[i-1].push_back(i);
		}else{
			b[i].x=read();
			v[b[i].x].push_back(i);
		}
	}dfs(0);
	for(int i=1;i<=m;i++){
		if(b[i].op==1){
			if(ans[i]==-1) puts("-1");
			else write(ans[i]),puts("");
		}
	}
	return 0;
}
```
:::

为啥说这题卡常啊？感觉调一下块长挺好过的吧。
