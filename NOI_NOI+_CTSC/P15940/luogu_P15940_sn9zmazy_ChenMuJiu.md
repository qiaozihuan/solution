## 1. Description

JOI 花园是一个矩形，被划分为 $H$ 行 $W$ 列的网格。从上往下数第 $i$ 行、从左往右数第 $j$ 列的单元格被称为单元格 $(i, j)$。

当雨落在一个单元格上时，该单元格的湿度会增加。除了下雨的时候，单元格的湿度永远不会改变。如果一个单元格的湿度达到至少 $X$，该单元格就会变成泥地，这是很危险的。因此，每天早上，JOI 花园的管理员 JOI 君最多可以指定一个矩形的禁区，该禁区包含所有湿度至少为 $X$ 的单元格。更准确地说，JOI 君选择四个整数 $u,d,l,r$（$1 \leq u \leq d \leq H$，$1 \leq l \leq r \leq W$），由所有满足 $u \leq i \leq d$ 和 $l \leq j \leq r$ 的单元格 $(i, j)$ 组成的矩形区域将成为禁区。

初始时，JOI 花园中每个单元格的湿度都为 $0$。

从今天开始，连续 $N$ 天每天傍晚都会下一次雨。在之后的第 $k-1$ 天（$1 \leq k \leq N$）傍晚，雨会落在每一个满足 $U_k \leq i \leq D_k$ 和 $L_k \leq j \leq R_k$ 的单元格 $(i, j)$ 上，每个这样的单元格的湿度会增加 $C_k$。

对于每个 $k=1,2,\dots,N$，编写一个程序计算 JOI 君在之后的第 $k$ 天早上设置的禁区中所包含单元格的最小可能数量。

## 2. Solution

好题，感觉获得了新 trick。  
不难发现，我们需要获得信息为每一次操作后，权值不小于 $x$ 的所有格子横纵坐标的极值。  
由于四个信息显然对称，这里讲解如何求解横坐标的最小值。  
显然先离散化。  
我们发现，随着时间推移，横坐标的最小值一定会越来越小，这很像决策单调性，所以我们考虑对于每一个横坐标，求出他在哪一段时间里是最小值。  
对于单个横坐标是 $W=1$ 的部分分，利用线段树快速维护区间最大值，判断是否不小于 $x$ 即可。  
利用双指针枚举未确定答案的时间 $t$ 和当前行坐标。
从大到小枚举时间 $t$，只加入 $i\le t$，且包含当前行的修改，显然后面的条件可以利用对横坐标扫描线解决，至于前面的条件，利用一个集合记录当前所有加入的操作，然后在缩小 $t$ 的过程中删除过时的操作，直到当前行不满足条件为止。  

## 3. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
const int N=2e5+5;
int H,W,n,X;
int totx,toty;
int tmpx[N<<1],tmpy[N<<1];
int xmi[N],xmx[N],ymi[N],ymx[N];
vector<int>insert[N<<1],erase[N<<1];
struct Modify{
	int u,d,l,r,c;
}b[N];
struct Node{
	int mx,pos;
	Node(int _mx=0,int _pos=0){
		mx=_mx,pos=_pos;
	}
	Node operator +(const Node &T)const{
		return mx>T.mx?*this:T;
	}
	Node& operator +=(const int &T){
		mx+=T;
		return *this;
	}
};
struct Segment_tree{
	Node mx[N<<3];
	int tag[N<<3];
	#define ls p<<1
	#define rs p<<1|1
	#define mid (l+r>>1)
	void pushup(int p){
		mx[p]=mx[ls]+mx[rs];
	}
	void Tag(int p,int v){
		tag[p]+=v;
		mx[p]+=v;
	}
	void pushdown(int p){
		Tag(ls,tag[p]);
		Tag(rs,tag[p]);
		tag[p]=0;
	}
	void build(int p,int l,int r){
		if(l==r){
			mx[p]=Node(0,l);
			return ;
		}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
	void change(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R)return Tag(p,v);
		pushdown(p);
		if(mid>=L)change(ls,l,mid,L,R,v);
		if(mid<R)change(rs,mid+1,r,L,R,v);
		pushup(p);
	}
	#undef ls
	#undef rs
	#undef mid
}Set;
void solve1(){//求出 x 坐标的最小值  
	Set.build(1,1,toty-1);
	for(int i=0;i<=totx;i++)
		insert[i].clear(),erase[i].clear();
	
	for(int i=1;i<=n;i++){
		insert[b[i].u].push_back(i);
		erase[b[i].d].push_back(i);
	}
	
	set<int>st;
	int j=n;
	for(int i=1;i<=totx;i++){
		for(auto x:insert[i]){
			if(x>j)continue;
			st.insert(x);
			Set.change(1,1,toty-1,b[x].l,b[x].r,b[x].c);
		}
		while(j&&Set.mx[1].mx>=X){
			xmi[j]=tmpx[i];
			j--;
			while(!st.empty()&&*st.rbegin()>j){
				int x=*st.rbegin();
				Set.change(1,1,toty-1,b[x].l,b[x].r,-b[x].c);
				st.erase(x);
			}
		}
		for(auto x:erase[i]){
			if(x>j)continue;
			st.erase(x);
			Set.change(1,1,toty-1,b[x].l,b[x].r,-b[x].c);
		}
	}
	while(j)
		xmi[j--]=W+1;
}
void solve2(){//求出 x 坐标的最大值  
	Set.build(1,1,toty-1);
	for(int i=0;i<=totx;i++)
		insert[i].clear(),erase[i].clear();
	
	for(int i=1;i<=n;i++){
		insert[b[i].d].push_back(i);
		erase[b[i].u].push_back(i);
	}
	
	set<int>st;
	int j=n;
	for(int i=totx;i>=1;i--){
		for(auto x:insert[i]){
			if(x>j)continue;
			st.insert(x);
			Set.change(1,1,toty-1,b[x].l,b[x].r,b[x].c);
		}
		
		while(j&&Set.mx[1].mx>=X){
			xmx[j]=tmpx[i+1]-1;
			j--;
			while(!st.empty()&&*st.rbegin()>j){
				int x=*st.rbegin();
				Set.change(1,1,toty-1,b[x].l,b[x].r,-b[x].c);
				st.erase(x);
			}
		}
		
		for(auto x:erase[i]){
			if(x>j)continue;
			st.erase(x);
			Set.change(1,1,toty-1,b[x].l,b[x].r,-b[x].c);
		}
	}
	while(j)
		xmx[j--]=0;
}
void solve3(){//求出 y 坐标的最小值  
	Set.build(1,1,totx-1);
	for(int i=0;i<=toty;i++)
		insert[i].clear(),erase[i].clear();
	
	for(int i=1;i<=n;i++){
		insert[b[i].l].push_back(i);
		erase[b[i].r].push_back(i);
	}
	
	set<int>st;
	int j=n;
	for(int i=1;i<=toty;i++){
		for(auto x:insert[i]){
			if(x>j)continue;
			st.insert(x);
			Set.change(1,1,totx-1,b[x].u,b[x].d,b[x].c);
		}
		
		while(j&&Set.mx[1].mx>=X){
			ymi[j]=tmpy[i];
			j--;
			while(!st.empty()&&*st.rbegin()>j){
				int x=*st.rbegin();
				Set.change(1,1,totx-1,b[x].u,b[x].d,-b[x].c);
				st.erase(x);
			}
		}
		
		for(auto x:erase[i]){
			if(x>j)continue;
			st.erase(x);
			Set.change(1,1,totx-1,b[x].u,b[x].d,-b[x].c);
		}
	}
	while(j)
		ymi[j--]=H+1;
}
void solve4(){//求出 y 坐标的最大值  
	Set.build(1,1,totx-1);
	for(int i=0;i<=toty;i++)
		insert[i].clear(),erase[i].clear();
	
	for(int i=1;i<=n;i++){
		insert[b[i].r].push_back(i);
		erase[b[i].l].push_back(i);
	}
	
	set<int>st;
	int j=n;
	for(int i=toty;i>=1;i--){
		for(auto x:insert[i]){
			if(x>j)continue;
			st.insert(x);
			Set.change(1,1,totx-1,b[x].u,b[x].d,b[x].c);
		}
		
		while(j&&Set.mx[1].mx>=X){
			ymx[j]=tmpy[i+1]-1;
			j--;
			while(!st.empty()&&*st.rbegin()>j){
				int x=*st.rbegin();
				Set.change(1,1,totx-1,b[x].u,b[x].d,-b[x].c);
				st.erase(x);
			}
		}
		
		for(auto x:erase[i]){
			if(x>j)continue;
			st.erase(x);
			Set.change(1,1,totx-1,b[x].u,b[x].d,-b[x].c);
		}
	}
	while(j)
		ymx[j--]=0;
}
signed main(){
	read(H),read(W),read(n),read(X);
	for(int i=1;i<=n;i++){
		read(b[i].u),read(b[i].d),read(b[i].l),read(b[i].r),read(b[i].c);
		tmpx[++totx]=b[i].u;
		tmpx[++totx]=b[i].d+1;
		tmpy[++toty]=b[i].l;
		tmpy[++toty]=b[i].r+1;
	}
	
	sort(tmpx+1,tmpx+totx+1);
	totx=unique(tmpx+1,tmpx+totx+1)-tmpx-1;
	sort(tmpy+1,tmpy+toty+1);
	toty=unique(tmpy+1,tmpy+toty+1)-tmpy-1;
	
	for(int i=1;i<=n;i++){
		b[i].u=lower_bound(tmpx+1,tmpx+totx+1,b[i].u)-tmpx;
		b[i].d=lower_bound(tmpx+1,tmpx+totx+1,b[i].d+1)-tmpx-1;
		
		b[i].l=lower_bound(tmpy+1,tmpy+toty+1,b[i].l)-tmpy;
		b[i].r=lower_bound(tmpy+1,tmpy+toty+1,b[i].r+1)-tmpy-1;
	}
	
	solve1();
	solve2();
	solve3();
	solve4();

	for(int i=1;i<=n;i++){
		if(xmi[i]>xmx[i]||ymi[i]>ymx[i])puts("0");
		else write((xmx[i]-xmi[i]+1)*(ymx[i]-ymi[i]+1)),Nxt;
	}
}
```
