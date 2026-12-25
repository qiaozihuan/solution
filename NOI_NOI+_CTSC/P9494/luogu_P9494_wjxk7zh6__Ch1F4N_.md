这个询问显然是有可差分性的，把走区间 $[1,l-1]$ 产生的代币消耗 $y$ 计算出来，那么答案显然等于 $q(1,r,x+y) - q(1,l-1,x+y)$。

那么考虑依次加入所有操作。

不难发现两类操作的本质是全局大于 $x$ 的数减去 $x$ 与区间加。

我们可以这么做：

每次全局大于 $x$ 的数减去 $x$ 时，将剩余代币按值域分裂成 $[1,l-1]$ $[l,2 \times l - 1]$ $[2 \times l,top]$ 三个部分，显然可以第一部分和第二部分可以直接打标记，中间这个部分因为打完标记之后值域会与第一个部分相交，所以考虑暴力取出所有数暴力修改。

下面说说复杂度：

假若一个数被暴力修改，那么它满足 $l \leq x < 2 \times l$，修改后它减少了 $l$ 或者说它至少减少了一半，因此一个数最多被暴力修改 $\log w$ 次。

用 FHQtreap 维护上述操作即可做到 $O(n \log n \log w)$。

需要注意的是我们将一个数暴力插入新的平衡树时需要重新赋一个随机权值以保证没有把这个数原来所在平衡树的结构（树高）复制过来。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define ls(cur) treap[cur].ls
#define rs(cur) treap[cur].rs
#define tag1(cur) treap[cur].tag1
#define tag2(cur) treap[cur].tag2
namespace IO{
	const int SIZE=1<<21;
	static char ibuf[SIZE],obuf[SIZE],*iS,*iT,*oS=obuf,*oT=oS+SIZE-1;
    int qr;
    char qu[55],c;
    bool f;
	#define getchar() (IO::iS==IO::iT?(IO::iT=(IO::iS=IO::ibuf)+fread(IO::ibuf,1,IO::SIZE,stdin),(IO::iS==IO::iT?EOF:*IO::iS++)):*IO::iS++)
	#define putchar(x) *IO::oS++=x,IO::oS==IO::oT?flush():0
	#define flush() fwrite(IO::obuf,1,IO::oS-IO::obuf,stdout),IO::oS=IO::obuf
	#define puts(x) IO::Puts(x)
	template<typename T>
    inline void read(T&x){
    	for(f=1,c=getchar();c<48||c>57;c=getchar())f^=c=='-';
    	for(x=0;c<=57&&c>=48;c=getchar()) x=(x<<1)+(x<<3)+(c&15); 
    	x=f?x:-x;
    }
    template<typename T>
    inline void write(T x){
        if(!x) putchar(48); if(x<0) putchar('-'),x=-x;
        while(x) qu[++qr]=x%10^48,x/=10;
        while(qr) putchar(qu[qr--]);
    }
    inline void Puts(const char*s){
    	for(int i=0;s[i];i++)
			putchar(s[i]);
		putchar('\n');
	}
	struct Flusher_{~Flusher_(){flush();}}io_flusher_;
}
using IO::read;
using IO::write;
using namespace std;
const int maxn = 2e5+114;
int tot,rt;
struct Node_treap{
	int val;//随机权值
	int ls,rs;
	long long a,b,c;//(a,b,c) 初始代币数量为 a 当前代币数量为 b 获得的愉悦值为 c 
	long long tag1;//子树加 
	long long tag2;//子树下标减 
	int fa;//父亲节点 
}treap[maxn];
__gnu_pbds::gp_hash_table <long long,int> chifan;
long long answer[maxn];
inline int clone(long long a,long long b,long long c){
	treap[++tot].a=a,treap[tot].b=b,treap[tot].c=c;
	treap[tot].val=rand();
	treap[tot].fa=0;
	chifan[a]=tot; 
	return tot;	
}
inline void pushdown(int cur){
	if(ls(cur)!=0) treap[ls(cur)].c+=tag1(cur),treap[ls(cur)].tag1+=tag1(cur),treap[ls(cur)].b-=tag2(cur),treap[ls(cur)].tag2+=tag2(cur);
	if(rs(cur)!=0) treap[rs(cur)].c+=tag1(cur),treap[rs(cur)].tag1+=tag1(cur),treap[rs(cur)].b-=tag2(cur),treap[rs(cur)].tag2+=tag2(cur);
	treap[cur].tag1=treap[cur].tag2=0;
}
inline int merge(int x,int y){
	pushdown(x);
	pushdown(y);
    if (!x||!y) return x+y;
    if (treap[x].val<treap[y].val){
        treap[x].rs=merge(treap[x].rs,y);
        treap[rs(x)].fa=x;
        return x;
    }
    else{
        treap[y].ls=merge(x,treap[y].ls);
        treap[ls(y)].fa=y;
        return y;
    }
}
inline void split(int cur,long long x,int &l,int &r){
	pushdown(cur);
	if(cur==0){
		l=r=0;
		return ;
	}
	if(treap[cur].b>x){
		r=cur;
		split(treap[cur].ls,x,l,treap[cur].ls);
		treap[ls(cur)].fa=cur;
	}
	else{
		l=cur;
		split(treap[cur].rs,x,treap[cur].rs,r);
		treap[rs(cur)].fa=cur;
	}
}
inline void insert(int &cur,long long a,long long b,long long c){
	int x=0,y=0,z=0;
	y=clone(a,b,c);
	split(cur,b,x,z);
	cur=merge(x,merge(y,z));
	treap[cur].fa=0;
}
inline void add(int l,int r,long long v){
	int x=0,y=0,z=0;
	split(rt,l-1,x,y);
	split(y,r,y,z);
	treap[y].c+=v;
	treap[y].tag1+=v;
	rt=merge(x,merge(y,z));
	treap[rt].fa=0;
}
inline void cost(long long l,long long v){
	int x=0,y=0,z=0;
	split(rt,l,x,y);
	split(y,2*l,y,z);
	treap[z].c+=v;
	treap[z].tag1+=v;
	treap[z].b-=l;
	treap[z].tag2+=l;
	queue<int> q;
	q.push(y); 
	while(q.size()>0){
		int s=q.front();
		q.pop();
		if(s==0) continue;
		pushdown(s);
		if(treap[s].ls!=0) q.push(treap[s].ls);
		if(treap[s].rs!=0) q.push(treap[s].rs);
		treap[s].b-=l,treap[s].c+=v;
		treap[s].fa=treap[s].ls=treap[s].rs=0;
		treap[s].val=rand();
		int f=0,g=0;
		split(x,treap[s].b,f,g);
		x=merge(f,merge(s,g));
	} 
	rt=merge(x,z);
	treap[rt].fa=0;
}
inline long long query(long long x){
	int now=chifan[x];
	int res=now;
	stack<int> s;
	while(now!=0){
		s.push(now);
		now=treap[now].fa;
	} 
	while(s.size()>0){
		pushdown(s.top());
		s.pop();
	}
	return treap[res].c;
}
struct Node{
	long long k,id,op;
};
vector<Node> q[maxn];
struct node{
	int l,r;
	long long v;
};
node A[maxn];
long long pre[maxn];
int n,m;
signed main(){
	srand(time(0));
	read(n);
	read(m);
	for(int i=1;i<=n;++i){
		int l,r;
		long long v;
		read(l);
		read(r);
		read(v);
		pre[i]=pre[i-1];
		if(r==-1) pre[i]+=l;
		A[i]=node{l,r,v};
	} 
	for(int i=1;i<=m;++i){
		int l,r;
		long long x;
		read(l);
		read(r);
		read(x);
		q[l-1].push_back(Node{x+pre[l-1],i*1ll,-1*1ll});
		q[r].push_back(Node{x+pre[l-1],i*1ll,1*1ll});
		if(chifan[x+pre[l-1]]==0){
			insert(rt,x+pre[l-1],x+pre[l-1],0);
		}
	}
	for(int i=1;i<=n;++i){
		if(A[i].r==-1){
			cost(A[i].l,A[i].v);
		}
		else{
			add(A[i].l,A[i].r,A[i].v);
		}
		for(int j=0;j<q[i].size();++j){
			answer[q[i][j].id]+=q[i][j].op*query(q[i][j].k);
		}
	}
	for(int i=1;i<=m;++i) write(answer[i]),putchar('\n');
}
```
