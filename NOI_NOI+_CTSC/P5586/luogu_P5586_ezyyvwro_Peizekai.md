这里给出一种比较依赖于空间大小但十分好懂的做法

首先，除去 `5` 以后这题就是一个文艺平衡树板子，那么就只需考虑 `5` 的实现。

事实上，相同段的内容我们完全可以通过指向同一个位置来做到复制，但是当平衡树的统一性遭到破坏时，我们直接走向该位置有会出现一些问题。但是，我们发现这本质上算是在修改点值的同时允许我们保留原值，显然可以用可持久化做到。

使用 FHQ Treap 实现可持久化，当我们要将区间 $[l_1,r_1]$ 复制到 $[l_2,r_2]$ 时，我们只需 `split` 出 $[l_1,r_1]$ 和 $[l_2,r_2]$，并将 $[l_1,r_1]$ 位置处的换成 $[l_2,r_2]$ 就行了

此时为什么其他操作不会影响到复制出去的区间呢？因为我们的每一步操作，都会新建出一个新的节点，不会影响到原区间，但同时暴露了这个做法的一个最大的问题：空间消耗大，我们可以通过定期的线性重构来缩小空间的依赖，但是还是无法避免。当然，此题不卡空间，但是这种做法如果放到原题就得卡一下时间了。

这里有一个细节，因为一个节点可能经过复制，所以当两个平衡树合并时，我们难以通过初始设定的键值来维护 FHQ,毕竟你复制节点再改键值会破坏堆性质，所以说我们需要一个更好的做法，这里我用的是在合并时决定当前点键值，键值的上限依赖于子树的大小，此处有点像启发式合并，再通过随机防止被卡。

下面是代码
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ll;
typedef unsigned int ui;
const ui N=5e6+10,lim=30000,P=1e9+7,tt=1<<16;
mt19937 rnd(P*2+1);
ui lstans; 
struct Node{
	ui value;
	ui tagcover,tagadd,siz,sum;
	bool tagrev;
	ui lc,rc;
	inline Node(){tagcover=-1,tagadd=tagrev=siz=lc=rc=0;sum=value=0;}
	inline void reset(){
		*this=Node();
	}
	inline void operator=(Node y){
		sum=y.sum;
		value=y.value;
		tagcover=y.tagcover;
		tagadd=y.tagadd;
		tagrev=y.tagrev;
		siz=y.siz;
		lc=y.lc;
		rc=y.rc;
	}
	inline void operator=(ui k){
		tagadd=0;
		tagcover=k,value=k;
		tagrev=0;
		sum=(long long)k*ll(siz)%P;
	}
	inline void operator+=(ui k){
		(sum+=(long long)k*ll(siz)%P)%=P;
		(value+=ll(k))%=P;
		if(tagcover!=-1)
			(tagcover+=k)%=P;
		else
			(tagadd+=k)%=P;
	}
	inline void operator~(){
		swap(lc,rc);
		tagrev=!tagrev;
	}
	inline bool down(){
		if(tagcover!=-1||tagadd||tagrev)
			return 1;
		else
			return 0;
	}
	ui key(){
		return rnd()%(siz*4);
	}
};
class FHQ_Treap{
	Node w[N];
	ui stack[N],vis[N],cls,root,siz;
	__inline void visit(ui p){
		if(!p||vis[p]==cls)
			return ;
		vis[p]=cls;
		visit(w[p].lc);
		visit(w[p].rc);
	}
	inline void reset(){
		cls++;
		visit(root);
		siz=0;
		for(ui i=1;i<=N-10;i++)
			if(vis[i]!=cls){
				stack[++siz]=i;
				if(!w[i].siz)
					w[i].reset();
			}
	}
	inline ui newnode(){
		return stack[siz--];
	}
	inline void pushdown(ui p){
		if(!w[p].down()) return ;
		if(w[p].lc){
			ui lc=newnode();
			w[lc]=w[w[p].lc];
			w[p].lc=lc;
		}
		if(w[p].rc){
			ui rc=newnode();
			w[rc]=w[w[p].rc];
			w[p].rc=rc;
		}
		if(w[p].tagcover!=-1){
			if(w[p].lc)
				w[w[p].lc]=w[p].tagcover;
			if(w[p].rc)
				w[w[p].rc]=w[p].tagcover;
			w[p].tagcover=-1;
		}
		if(w[p].tagadd){
			if(w[p].lc)
				w[w[p].lc]+=w[p].tagadd;
			if(w[p].rc)
				w[w[p].rc]+=w[p].tagadd;
			w[p].tagadd=0;
		}
		if(w[p].tagrev){
			if(w[p].lc)
				~w[w[p].lc];
			if(w[p].rc)
				~w[w[p].rc];
			w[p].tagrev=0;
		}
	}
	inline void pushup(ui p){
		w[p].siz=w[w[p].lc].siz+1+w[w[p].rc].siz;
		w[p].sum=((w[w[p].lc].sum+w[p].value)%P+w[w[p].rc].sum)%P;
	}
	inline void split(ui p,ui x,ui&A,ui&B){
		if(!p) return A=B=0,void();
		ui now=newnode();
		w[now]=w[p];
		pushdown(now);
		if(w[w[now].lc].siz+1<=x)
			A=now,
			split(w[now].rc,x-w[w[now].lc].siz-1,w[now].rc,B);
		else
			B=now,
			split(w[now].lc,x,A,w[now].lc);
		pushup(now);
	}
	inline ui merge(ui a,ui b){
		ui now=newnode();
		if(!a||!b){
			if(!a&&!b) return 0;
			w[now]=w[a|b];
		}
		else{
			if(w[a].key()>w[b].key())
				w[now]=w[a],pushdown(now),
				w[now].rc=merge(w[now].rc,b);
			else
				w[now]=w[b],pushdown(now),
				w[now].lc=merge(a,w[now].lc);
			pushup(now);
		}
		return now;
	}
	inline void print(ui p){
		if(!p) return ;
		pushdown(p);
		print(w[p].lc);
		cout<<w[p].value<<' ';
		print(w[p].rc);
	}
	inline void maintain(){
		if(siz<lim)
			reset();
	}
	inline void mt(ui t1,ui t2,ui t3,ui t4,ui t5){
		if(siz>lim*2)
			return ;
		cls++;
		visit(t1);
		visit(t2);
		visit(t3);
		visit(t4);
		visit(t5);
		siz=0;
		for(ui i=1;i<=N-10;i++)
			if(vis[i]!=cls){
				stack[++siz]=i;
				if(!w[i].siz)
					w[i].reset();
			}
	}
public:
	inline void print(){
		print(root);
	}
	FHQ_Treap(){
		siz=N-10;
		for(ui i=1;i<=N-10;i++)
			stack[i]=i,vis[i]=0;
		root=cls=0;
	}
	inline void insert(ui x){
		maintain();
		ui t=newnode();
		w[t].reset();
		w[t].siz=1;
		w[t]=x;
		root=merge(root,t);
//		maintain();
	}
	inline ui query(ui l,ui r){
		maintain();
		ui T1,T2,T3;
		split(root,r,T2,T3);
		split(T2,l-1,T1,T2);
		mt(T1,T2,T3,0,0);
		ui res=w[T2].sum;
		root=merge(merge(T1,T2),T3);
//		maintain();
		return res;
	}
	inline void add(ui l,ui r,ui k){
		maintain();
		ui T1,T2,T3;
		split(root,r,T2,T3);
		split(T2,l-1,T1,T2);
		w[T2]+=k;
		root=merge(merge(T1,T2),T3);
	}
	inline void cover(ui l,ui r,ui k){
		maintain();
		ui T1,T2,T3;
		split(root,r,T2,T3);
		split(T2,l-1,T1,T2);
		w[T2]=k;
		root=merge(merge(T1,T2),T3);
	}
	inline void reverse(ui l,ui r){
		maintain();
		ui T1,T2,T3;
		split(root,r,T2,T3);
		split(T2,l-1,T1,T2);
		~w[T2];
		root=merge(merge(T1,T2),T3);
	}
	inline void copy(ui l,ui r,ui x,ui y){
		maintain();
		bool flag=0;
		if(l>x) std::swap(l,x),std::swap(r,y),flag=1;
		ui T1,T2,T3,T4,T5;
		split(root,y,T4,T5);
		split(T4,x-1,T3,T4);
		split(T3,r,T2,T3);
		split(T2,l-1,T1,T2);
		if(!flag)
			T4=newnode(),w[T4]=w[T2];
		else
			T2=newnode(),w[T2]=w[T4];
		mt(T1,T2,T3,T4,T5);
		root=merge(merge(merge(merge(T1,T2),T3),T4),T5);
	}
	inline void swap(ui l,ui r,ui x,ui y){
		maintain();
		if(l>x) std::swap(l,x),std::swap(r,y);
		ui T1,T2,T3,T4,T5;
		split(root,y,T4,T5);
		split(T4,x-1,T3,T4);
		split(T3,r,T2,T3);
		split(T2,l-1,T1,T2);
		std::swap(T4,T2);
		mt(T1,T2,T3,T4,T5);
		root=merge(merge(merge(merge(T1,T2),T3),T4),T5);
	}
}treap;
ui n,m,x;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(ui i=1;i<=n;i++)
		cin>>x,treap.insert(x);
	while(m--){
		ui l,r,x,y,op;
		cin>>op>>l>>r;
		l^=lstans;r^=lstans;
		if(op==1)
			cout<<(lstans=treap.query(l,r))<<'\n';
		else if(op==2)
			cin>>x,x^=lstans,treap.cover(l,r,x);
		else if(op==3)
			cin>>x,x^=lstans,treap.add(l,r,x);
		else if(op==4)
			cin>>x>>y,x^=lstans,y^=lstans,treap.copy(l,r,x,y);
		else if(op==5)
			cin>>x>>y,x^=lstans,y^=lstans,treap.swap(l,r,x,y);
		else
			treap.reverse(l,r);
	}
	treap.print();
	return 0;
}
```
:::
