~~大佬们要么是动态开点平衡树，要么是动态开点线段树，而我，是动态开点平衡树+动态开点线段树~~

# Solution
首先翻译一下题面：给你一个长度为 $n$ 的序列，让你维护以下操作：
1. 更改序列中的某个值；
2. 将序列中的某个值放到第一位；
3. 将序列中的某个值放到最后一位；
4. 查询序列某个位置的值。

平衡树板子啊，看我切了它！然后发现 $n\le 10^8$。那么这里我们就要用到动态开点平衡树了。

具体的动态开点是这样的：在某一段区间中任何一个数都没有发生变化的情况下，将这段区间记为一个平衡树上的节点，并记录这个区间的左端点和长度；在需要修改或查询这个区间中的某个点时，将此节点裂成三部分，区间中的这个点以前，这个点以后和这个点本身。这个点保留在原节点中，然后再新开两个节点成为其左右儿子，存裂开的另两部分。

动态开点结束，我们再回归原先的操作，这时我们发现了一个问题，就是我们无法直接找到某个值对应的在序列中的排名。那么我们可以记录每个值对应的节点编号，再通过节点编号找排名。那么问题又来了：在裂点的时候，许多值对应的节点编号都发生了变动，范围仍是 $10^8$，怎么处理？回到上面关于动态开点的定义，维护区间的节点所维护的区间，都是没有被改动过的，也就是说是一段连续的值，裂点时裂出去的也是区间，那么这种区间修改就交给线段树了，自然也要动态开点。

# Code
```cpp
#include<bits/stdc++.h>
#define N 300005
#define int long long
#define inf 200000000
using namespace std;

int n,m,ans;

struct s_tree{//线段树 
	struct node{int val,tag,ls,rs;}t[N<<3];
	int idcnt=1,rt=1;
	void addtag(int &id,int val){
		if(!id)id=++idcnt;
		t[id].tag=t[id].val=val;
	}
	void pushdown(int id){
		if(t[id].tag){
			addtag(t[id].ls,t[id].tag);
			addtag(t[id].rs,t[id].tag);
			t[id].tag=0;
		}
	}
	void add(int &id,int l,int r,int L,int R,int val){
		if(!id)id=++idcnt;
		if(L<=l&&r<=R){
			addtag(id,val);
			return;
		}
		pushdown(id);
		int mid=(l+r)>>1;
		if(L<=mid)add(t[id].ls,l,mid,L,R,val);
		if(R>mid)add(t[id].rs,mid+1,r,L,R,val);
	}
	int query(int id,int l,int r,int x){
		if(!id)return 0;
		if(l==r)return t[id].val;
		pushdown(id);
		int mid=(l+r)>>1;
		if(x<=mid)return query(t[id].ls,l,mid,x);
		else return query(t[id].rs,mid+1,r,x);
	}
}ts;
struct BIT{
	struct node{int val,siz,len,fa,s[2];}t[N<<1];
	int idx=0,rt=0;
	int stk[N]={},top=0;
	#define fa(x) t[(x)].fa
	#define ls(x) t[(x)].s[0]
	#define rs(x) t[(x)].s[1]
	
	int newpt(int val,int len){int x=(top?stk[top--]:++idx);t[x].val=val,t[x].siz=t[x].len=len;return x;}
	int get(int x){return x==rs(fa(x));}
	void clear(int x){t[x].val=t[x].siz=t[x].len=ls(x)=rs(x)=fa(x)=0;}
	void pushup(int x){t[x].siz=t[ls(x)].siz+t[rs(x)].siz+t[x].len;}
	void rotate(int x){
		int y=fa(x),z=fa(y);
		int c=get(x);
		if(t[x].s[c^1])fa(t[x].s[c^1])=y;
		t[y].s[c]=t[x].s[c^1];
		t[x].s[c^1]=y;
		fa(y)=x,fa(x)=z;
		if(z)t[z].s[y==rs(z)]=x;
		pushup(y);
		pushup(x);
	}
	void splay(int x,int goal){
		for(int f=fa(x);f=fa(x),f!=goal;rotate(x)){
			if(fa(f)!=goal)rotate(get(x)==get(f)?f:x);
		}
		if(!goal)rt=x;
	}
	
	void build(){
		int nw=newpt(1,n);
		rt=nw;
		ts.add(ts.rt,1,inf,1,n,nw);
	}
	void split(int x,int pos){
		int nw=0;
		if(pos>1){//可以分裂出左边
			int l=t[x].val,r=t[x].val+pos-2,lsn=ls(x);
			nw=newpt(l,r-l+1);
			if(lsn)ls(nw)=lsn,fa(lsn)=nw;
			ls(x)=nw,fa(nw)=x;
			ts.add(ts.rt,1,inf,l,r,nw);
			pushup(nw);
		}
		if(pos<t[x].len){//可以分裂出右边 
			int l=t[x].val+pos,r=t[x].val+t[x].len-1,rsn=rs(x);
			nw=newpt(l,r-l+1);
			if(rsn)rs(nw)=rsn,fa(rsn)=nw;
			rs(x)=nw,fa(nw)=x; 
			ts.add(ts.rt,1,inf,l,r,nw);
			pushup(nw);
		}
		t[x].val=t[x].val+pos-1;
		t[x].len=1;
		pushup(x);
	}
	//以下的x保证t[x].len==1
	void del(int x){
		stk[++top]=x;
		splay(x,0);
		int cur=ls(x);
		if(!cur){
			rt=rs(x);
			fa(rs(x))=0;
			clear(x);
			return;
		}
		while(rs(cur))cur=rs(cur);
		rs(cur)=rs(x);
		fa(rs(x))=cur;
		fa(ls(x))=0;
		clear(x);
		pushup(cur);
		splay(cur,0);
	}
	int query_rnk(int x){
		splay(x,0);
		return t[ls(x)].siz+t[x].len;
	}
	void chge_val(int x,int val){
		ts.add(ts.rt,1,inf,t[x].val,t[x].val,0);
		ts.add(ts.rt,1,inf,val,val,x);
		t[x].val=val;
	}
	void chge_pos(int x,int f){//更改x的位置（f为0是放到最前，1放到最后） 
		int nw=newpt(t[x].val,1),p=0;
		ts.add(ts.rt,1,inf,t[x].val,t[x].val,nw);
		del(x);
		p=rt;
		if(!f){//放到最前
			while(ls(p))p=ls(p);
			ls(p)=nw;
			fa(nw)=p;
		}
		else{
			while(rs(p))p=rs(p);
			rs(p)=nw;
			fa(nw)=p;
		}
		splay(nw,0);
	}
	int query_nde(int k){
		int nw=rt;
		while(rt){
			int sizl=t[ls(nw)].siz+1,sizr=t[ls(nw)].siz+t[nw].len;
			if(sizl>k)nw=ls(nw);
			else if(sizl<=k&&k<=sizr)break;
			else k-=sizr,nw=rs(nw);
		}
		if(t[nw].len>1)split(nw,k-t[ls(nw)].siz);
		splay(nw,0);
		return t[nw].val;
	}
}tr;

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	tr.build();
	for(int i=1;i<=m;i++){
		int op,x,y;
		cin>>op;
		if(op==1){
			cin>>x>>y;
			x-=ans,y-=ans;
			int id=ts.query(ts.rt,1,inf,x);
			if(tr.t[id].len>1)tr.split(id,x-tr.t[id].val+1);
			ans=tr.query_rnk(id);
			tr.chge_val(id,y);
		}
		if(op==2){
			cin>>x;
			x-=ans;
			int id=ts.query(ts.rt,1,inf,x);
			if(tr.t[id].len>1)tr.split(id,x-tr.t[id].val+1);
			ans=tr.query_rnk(id);
			tr.chge_pos(id,0);
		}
		if(op==3){
			cin>>x;
			x-=ans;
			int id=ts.query(ts.rt,1,inf,x);
			if(tr.t[id].len>1)tr.split(id,x-tr.t[id].val+1);
			ans=tr.query_rnk(id);
			tr.chge_pos(id,1);
		}
		if(op==4){
			cin>>x;
			x-=ans;
			ans=tr.query_nde(x);
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
