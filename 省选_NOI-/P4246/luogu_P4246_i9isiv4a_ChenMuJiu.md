这道题有两种写法，一种可以使用线段树分治离线解决，另一种可以直接使用线段树在线解决。  
使用线段树分治的写法十分简单，基本上就是板子，直接按照时间分治，然后使用可撤销的并查集维护联通性即可。  
但是我们发现这种写法并没有利用只有两行的特性。  
那么直接使用线段树呢？  
我们考虑对于一个区间，维护 $6$ 个值，表示左上，左下，右上，右下四个端点之间的连通性。  
那么合并呢？  
我们这里把合并分为两类，一种是不同列之间从左到右的联通性，另外一种是同一列中从上到下的连通性。  
这里假设合并的两个区间为 $[L_1,R_1]$ 和 $[L_2,R_2]$，并且用 $0$ 和 $1$ 表示第一行和第二行，那么 $(0,L_1)$ 就表示第一个区间的左上位置，其他位置以此类推。  
我们考虑第一种，以 $(0,L_1)$ 到 $(1,R_2)$ 为例。  
有这样两条路线：从 $(0,L_1)$ 到 $(0,R_1)$ 再到 $(0,L_2)$ 最后到 $(1,R_2)$，或者从 $(0,L_1)$ 到 $(1,R_1)$ 再到 $(1,L_2)$ 最后到 $(1,R_2)$。  
不理解可以画图理解一下。  
对于第一条路线，我们发现 $(0,L_1)$ 和 $(0,R_1)$，$(0,L_2)$ 和 $(1,R_2)$ 的连通性我们是直接知道的，缺失的只是 $(0,R_1)$ 和 $(0,L_2)$ 之间的连通性，但是其实 $(0,R_1)$ 和 $(0,L_2)$ 之间只有一条边可以到达，我们直接在线段树外开一个数组记录同一行相邻的两个点是否联通，然后在合并的时候判断一下。  
可能有人觉得，我们可以先从 $(0,R_1)$ 到 $(1,R_1)$ 然后到 $(1,L_2)$ 最后到 $(0,L_2)$，但是，这样要求 $(1,R_1)$ 和 $(1,L_2)$ 联通，假设这是一条可行的路线，那么我们在第二条路线中会考虑到这条路线的。  
现在我们来考虑第二种，以 $(0,L_1)$ 到 $(1,L_1)$ 为例。  
首先，如果这两个点原来就是联通的，那么合并后显然还是联通的。  
如果这两个点不联通呢？  
我们想想怎么可以从 $(0,L_1)$ 通过右边到达 $(1,L_1)$，显然要求 $(0,L_1)$ 和 $(0,R_1)$，$(0,R_1)$ 和 $(0,L_2)$，$(0,L_2)$ 和 $(1,L_2)$，$(1,L_2)$ 和 $(1,R_1)$，$(1,R_1)$ 和 $(1,L_1)$ 互相联通。  
为什么我们不通过右边其他可能上下联通的列来走呢？  
和上面第一种合并的理由类似，如果存在其他合法的路线，等同于 $(0,L_2)$ 和 $(1,L_2)$ 联通。  
那么合并就完成了，我们考虑修改。  
修改同一列上下十分简单，我们直接修改即可。  
问题就在于修改两列之间。  
我们发现修改两列之间其实就是通过修改一条边的存在与否来影响区间的联通与否的，而对于 $x$ 到 $x+1$ 两列之间的边，它影响的最小区间为 $[l,r]$，且满足区间中点为 $x$。  
那么这道题就结束了，吗？  
我们发现，对于 $l,r$ 两列的连通性，不只需要考虑 $[l,r]$ 之间的路径，而需要考虑经过 $[1,C]$ 的所有路径。  
那难道线段树是错的吗？  
显然不是，我们发现 $[1,l]$，$[r,C]$ 之间的路径的贡献就是让这一列原来不联通的上下两个点变得联通了。  
原来如此！  
那我们分别求出三段区间 $[1,l],[l,r],[r,C]$，然后使用高超的条件判断技术讨论一下就可以了。  

```c++
/*by qwer6*/
#include<bits/stdc++.h>
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("------------------------------")
namespace FastIO{
	inline int read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a=a*f;
	}
	inline int read(){
		char c=getchar();
		int f=1,a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a*f;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		std::stack<int>st;
		do{
		   st.push(x%10);
		   x/=10;
		}while(x);
		while(!st.empty())putchar(st.top()+'0'),st.pop();
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int N=1e5+5,inf=0x3f3f3f3f;
int C,r1,r2,c1,c2;
char opt[15];
bool Road[2][N];
//Road[0/1][i] 表示 (0/1,i) 和 (0/1 i+1) 是否联通 
struct Node{
	int L,R;
	bool l,r;
	//l 表示左上 <-> 左下是否联通  
	//r 表示右上 <-> 右下是否联通 
	bool flag[2][2];
	Node(int _L=0,int _R=0){
		L=_L,R=_R;
		flag[0][0]=flag[1][0]=flag[0][1]=flag[1][1]=l=r=0;
	}
	Node friend operator +(Node a,Node b){
		Node res=Node(a.L,b.R);
		res.flag[0][0]=(a.flag[0][0]&b.flag[0][0]&Road[0][a.R])|(a.flag[0][1]&b.flag[1][0]&Road[1][a.R]);
		res.flag[0][1]=(a.flag[0][0]&b.flag[0][1]&Road[0][a.R])|(a.flag[0][1]&b.flag[1][1]&Road[1][a.R]);
		res.flag[1][0]=(a.flag[1][0]&b.flag[0][0]&Road[0][a.R])|(a.flag[1][1]&b.flag[1][0]&Road[1][a.R]);
		res.flag[1][1]=(a.flag[1][0]&b.flag[0][1]&Road[0][a.R])|(a.flag[1][1]&b.flag[1][1]&Road[1][a.R]);
		res.l=a.l|(a.flag[0][0]&a.flag[1][1]&b.l&Road[0][a.R]&Road[1][a.R]);
		res.r=b.r|(b.flag[0][0]&b.flag[1][1]&a.r&Road[0][a.R]&Road[1][a.R]);
		return res;
	}
};
struct Segment_tree{
	Node c[N<<2];
	#define ls p<<1
	#define rs p<<1|1
	#define mid (l+r>>1)
	void pushup(int p){c[p]=c[ls]+c[rs];}
	void build(int p,int l,int r){
		if(l==r){
			c[p]=Node(l,r);
			c[p].flag[0][0]=c[p].flag[1][1]=1;
			return ;
		}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
	void change_Line(int p,int l,int r,int x,bool val){//改变一列上下的连通性 
		if(l==r){
			c[p].l=c[p].r=c[p].flag[1][0]=c[p].flag[0][1]=val;
			return ;
		}
		if(mid>=x)change_Line(ls,l,mid,x,val);
		else change_Line(rs,mid+1,r,x,val);
		pushup(p);
	} 
	void change_Row(int p,int l,int r,int x,int id,int val){//改变两列之间的道路状态 
		if(mid==x){
			Road[id][x]=val;
			return pushup(p);
		}
		if(mid>=x)change_Row(ls,l,mid,x,id,val);
		else change_Row(rs,mid+1,r,x,id,val);
		pushup(p);
	}
	Node query(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return c[p];
		if(mid>=L&&mid<R)return query(ls,l,mid,L,R)+query(rs,mid+1,r,L,R);
		if(mid>=L)return query(ls,l,mid,L,R);
		return query(rs,mid+1,r,L,R);
	}
}Set;
signed main(){
	read(C);
	Set.build(1,1,C);
	while(1){
		scanf("%s",opt+1);
		if(opt[1]=='E')break;
		read(r1),read(c1),read(r2),read(c2);
		r1--,r2--;
		if(opt[1]=='A'){
			if(c1>c2)swap(c1,c2),swap(r1,r2);
			Node L=Set.query(1,1,C,1,c1),R=Set.query(1,1,C,c2,C),tmp=Set.query(1,1,C,c1,c2);
			bool ans,l=L.r|tmp.l,r=R.l|tmp.r;
			if(c1==c2)ans=l|r;
			else if(l&&r)ans=tmp.flag[0][0]|tmp.flag[0][1]|tmp.flag[1][0]|tmp.flag[1][1];
			else if(l)ans=tmp.flag[0][r2]|tmp.flag[1][r2];
			else if(r)ans=tmp.flag[r1][0]|tmp.flag[r1][1];
			else ans=tmp.flag[r1][r2];
			puts(ans?"Y":"N");
		}else{
			if(c1==c2)Set.change_Line(1,1,C,c1,opt[1]=='O');
			else Set.change_Row(1,1,C,min(c1,c2),r1,opt[1]=='O');
		}
	}
}
```
