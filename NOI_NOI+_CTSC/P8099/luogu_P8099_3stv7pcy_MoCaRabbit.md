我们可以类似插入排序，来做此题。

从前到后枚举 $i$，设前 $i-1$ 个字典序已经最小，对于一个数 $a_i$，我们找到一个位置 $t$，使 $a_t>a_i$，且区间 $[t,i]$ 的所有数都与相差不超过 $K$。

每次就将 $a_i$ 插入到 $a_t$ 前面一定最优。

那我们可以建立区间平衡树。

对每个平衡树节点多一个子树内的最大值与最小值。

然后再平衡树二分两次找到 $t$。

第一次是找区间 $[p,i]$ 的所有数都与相差不超过 $K$。

第二次直接在 $[p,i]$ 里找 $t$。

写个 FHQ 就可以实现向前插入的过程。

代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,a[100010];
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}
struct node{
	node *l,*r;
	int val,data;
	int siz,mx,mn,lazy;
};
struct fhq{
	node *root,*null;
	inline fhq(){
		null=new node;
		null->l=null->r=null;
		null->val=null->data=null->siz=0;
		null->lazy=0,null->mx=-1e9,null->mn=1e9;
		root=null;
	}
	inline node *new_node(int x){
		node *p=new node;
		p->l=p->r=null;
		p->val=x;
		p->data=rand();
		p->siz=1;
		p->lazy=0,p->mx=-1e9,p->mn=1e9;
		return p;
	}
	inline void update(node *p){
		if(p==null) return;
		p->siz=p->l->siz+p->r->siz+1;
		p->mx=max(max(p->l->mx,p->r->mx),p->val);
		p->mn=min(min(p->l->mn,p->r->mn),p->val);
	}
	inline void pushdown(node *p){
		if(p->lazy==0) return;
		swap(p->l,p->r);
		p->lazy=0;
		p->l->lazy^=1,p->r->lazy^=1;
	}
	inline void split(node *p,int k,node *&x,node *&y){
		if(p==null){
			x=y=null;
			return;
		}
		pushdown(p);
		if(p->l->siz<k) x=p,split(p->r,k-p->l->siz-1,p->r,y);
		else y=p,split(p->l,k,x,p->l);
		update(p);
	}
	inline node *merge(node *p,node *q){
		if(p==null) return q;
		if(q==null) return p;
		if(p->data>q->data){
			pushdown(p);
			p->r=merge(p->r,q);
			update(p);
			return p;
		}
		else{
			pushdown(q);
			q->l=merge(p,q->l);
			update(q);
			return q;
		}
	}
	inline void insert(int x){
		node *p=new_node(x);
		root=merge(root,p);
	}
	inline int ask_min(int l,int r){
		node *p=null,*q=null,*d=null;
		split(root,l-1,p,q);
		split(q,r-l+1,d,q);
		int t=d->mn;
		root=merge(merge(p,d),q);
		return t;
	}
	inline int ask_max(int l,int r){
		node *p=null,*q=null,*d=null;
		split(root,l-1,p,q);
		split(q,r-l+1,d,q);
		int t=d->mx;
		root=merge(merge(p,d),q);
		return t;
	}
	inline void dfs(node *p){
		if(p==null) return;
		pushdown(p);
		dfs(p->l);
		printf("%d\n",p->val);
		dfs(p->r);
	}
	inline void look_in_my_eyes_tell_me_why(int i){
		node *p=null,*q=null,*d=null,*t=null,*r=null,*u=null,*v=null,*w=null;
		split(root,i-1,p,q),d=p;
		int ps=0;
		while(d!=null){
			int mn=min(d->val,d->r->mn),mx=max(d->val,d->r->mx);
			if(abs(mn-a[i])<=k && abs(mx-a[i])<=k) d=d->l;
			else ps+=d->l->siz+1,d=d->r;
		}
//		cout<<ps<<"\n";
		split(p,ps,d,t),r=t;
		int pos=0;
		while(r!=null){
			int mx=max(r->val,r->l->mx);
//			cout<<r->val<<" "<<r->l->mx<<'\n';
			if(mx>a[i]) r=r->l;
			else pos+=r->l->siz+1,r=r->r;
		}
//		cout<<pos<<"\n";
		split(t,pos,r,u);
		split(q,1,v,w);
		root=merge(d,merge(merge(r,v),merge(u,w)));
	}
}s;
int main() {
	srand(time(0));
	n=read(),k=read();
	for(int i=1;i<=n;i++) a[i]=read(),s.insert(a[i]);
	for(int i=1;i<=n;i++){
		s.look_in_my_eyes_tell_me_why(i);
//		int p=i;
//		for(int j=20;j>=0;j--){
//			if(p-(1<<j)<=0) continue;
//			if(abs(s.ask_min(p-(1<<j),i)-a[i])<=k && abs(s.ask_max(p-(1<<j),i)-a[i])<=k) p-=(1<<j);
//		}
//		int pos=i;
//		for(int j=20;j>=0;j--){
//			if(pos-(1<<j)<p) continue;
//			if(s.ask_max(p,pos-(1<<j))>a[i]) pos-=(1<<j);
//		}
//		if(pos!=i) s.reverse(pos,i),s.reverse(pos+1,i);
	}
	s.dfs(s.root);
	return 0;
}
```

顺便分享一组 hack。

```
5 1
6 4 3 2 1
```
```
6
3
4
1
2
```
