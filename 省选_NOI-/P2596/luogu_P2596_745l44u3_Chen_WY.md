## 前言
本题解使用普通线段树，是目前题解区没有的做法。

我写题解的时候，以总耗时 148ms 的优势在最优解第一页第二个。
## 做法
简单来说，就是开一个长度为 $n+2m$（至于为什么是 $n+2m$，请往下看）的 01-线段树，表示开一个新的表格表示占位情况，其中 $0$ 表示没有数字，$1$ 表示有数字，然后再开两个辅助数组分别表示数字 $s$ 所在的线段树节点（后文的 $ins$），线段树节点所代表的数字（后文的 $rep$）。

接下来，我将具体分析每一步的操作。

### 初始化

将线段树上的区间 $[m+1,n+m]$ 赋值为 $1$，并读入，然后修改 $ins$ 与 $rep$。

具体地：
```cpp
for(int i=1;i<=n;i++){
    int x=read();
    ins[x]=i+m,rep[i+m]=x;
}
```

### ``Bottom`` 和 ``Top`` 操作

其中，线段树区间 $[1,m]$ 表示其操作加入的节点占位情况，维护左指针 $ll\gets m$ 表示其左端可以插入的最大的节点编号。

将原节点所在的线段树节点赋 $0$，将其所在的编号设置为 $ll$，同时修改 $ins$ 与 $rep$，并向左移动左指针。

其中，线段树区间 $[n+m+1,n+2m]$ 表示其操作加入的节点占位情况，维护右指针 $rr\gets n+m+1$ 表示其右端可以插入的最小的节点编号。

将原节点所在的线段树节点赋 $0$，将其所在的编号设置为 $rr$，同时修改 $ins$ 与 $rep$，并向右移动右指针。

具体地：

```cpp
//struct segment{}t;
void out(int s){
	t.modify(ins[s],0),rep[ins[s]]=0,ins[s]=0;
}
void insert(int s,int pos){
	t.modify(pos,1),ins[s]=pos,rep[pos]=s;
}
int ll=m,rr=n+m+1;
if(c=='T') out(x),insert(x,ll--);
if(c=='B') out(x),insert(x,rr++);
```

### ``Insert`` 操作

当 $t\ne 0$ 时，就是修改其相邻两个值所在的线段树节点与线段树节点所代表的值。

具体地：
```cpp
if(c=='I'){
    y=read();
    if(y!=0){
        int pos=ins[x],other=t.query(t.prefix(ins[x])+y);
        swap(ins[rep[pos]],ins[rep[other]]),swap(rep[pos],rep[other]);
    }
}
```

代码中：
```cpp
t.prefix(ins[x])
```
返回书 $x$ 当前从上到下的排名。
```cpp
t.query(k)
```
返回第 $k$ 本书所在的线段树位置。

下同。

### ``Ask`` 操作

由定义，求 $s$ 所在线段树节点的前缀和，然后减 $1$。

具体地：
```cpp
if(c=='A') cout<<t.prefix(ins[x])-1<<"\n";
```

### ``Query`` 操作

由定义，求线段树上前缀和为 $s$ 所代表的数字。

具体地。
```cpp
if(c=='Q') cout<<rep[t.query(x)]<<"\n";
```

## 完整实现

```cpp
#include<iostream>
#include<vector>
using namespace std;
char ch[1<<20],*P,*Q;
#define gc() (((P==Q&&(P=(Q=ch)+fread(ch,1,1<<20,stdin))),P==Q)?EOF:*Q++)
#define id isdigit
#define lson k*2,l,mid
#define rson k*2+1,mid+1,r
inline int read(){
	int res=0;char c=gc();bool sign=false;
	for(;!id(c);c=gc()) if(c=='-') sign=true;
	for(;id(c);c=gc()) res=res*10+c-'0';
	return sign?-res:res;
}
inline char getch(){
	char c=gc();
	for(;c!='T'&&c!='B'&&c!='I'&&c!='A'&&c!='Q';c=gc());
	return c;
}
const int maxn=240005;
int n,m,Ls,ins[maxn],ll,rr,rep[maxn];
struct segment{
	int s[maxn<<2];
	void pushup(int k){
		s[k]=s[k*2]+s[k*2+1];
	}
	void build(int L,int R,int k=1,int l=1,int r=Ls){
		if(l==r){
			if(L<=l&&r<=R) s[k]=1;
			return;
		}
		int mid=(l+r)>>1;
		build(L,R,lson),build(L,R,rson);
		pushup(k);
	}
	void modify(int x,int y,int k=1,int l=1,int r=Ls){
		if(l==r){
			s[k]=y;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid) modify(x,y,lson);
		else modify(x,y,rson);
		pushup(k);
	}
	int query(int ks,int k=1,int l=1,int r=Ls){
		if(l==r) return l;
		int mid=(l+r)>>1,ls=s[k*2];
		if(ls>=ks) return query(ks,lson);
		return query(ks-ls,rson);
	}
	int prefix(int x,int k=1,int l=1,int r=Ls){
		int mid=(l+r)>>1;
		if(x==mid) return s[k*2];
		if(x<mid) return prefix(x,lson);
		return s[k*2]+prefix(x,rson);
	}
}t;
void out(int s){
	t.modify(ins[s],0),rep[ins[s]]=0,ins[s]=0;
}
void insert(int s,int pos){
	t.modify(pos,1),ins[s]=pos,rep[pos]=s;
}
signed main(void){
	ios::sync_with_stdio(0),cin.tie(0);
	n=read(),m=read(),Ls=n+m+m,ll=m,rr=n+m+1;
	t.build(m+1,n+m);
	for(int i=1;i<=n;i++){
		int x=read();
		ins[x]=i+m,rep[i+m]=x;
	}
	while(m--){
		char c=getch();int x=read(),y;
		if(c=='T') out(x),insert(x,ll--);
		if(c=='B') out(x),insert(x,rr++);
		if(c=='I'){
			y=read();
			if(y!=0){
				int pos=ins[x],other=t.query(t.prefix(ins[x])+y);
				swap(ins[rep[pos]],ins[rep[other]]),swap(rep[pos],rep[other]);
			}
		}
		if(c=='A') cout<<t.prefix(ins[x])-1<<"\n";
		if(c=='Q') cout<<rep[t.query(x)]<<"\n";
	}
	return 0;
}
```
