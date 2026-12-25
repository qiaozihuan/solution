首先区间和、赋值、加、翻转都是平衡树基本操作，可以简单实现。

考虑区间交换：我们首先把两个区间分裂出来，这时我们发现我们不用真正意义上的交换，只需利用平衡树合并的性质，把每个区间和它交换后应该到达的位置的左、右平衡树合并即可。

于是区间复制可以使用同样的方法，但是有一个问题：如果被复制的区间直接使用复制区间的 `root`，那么修改其中一个，另一个也会被牵连。于是可持久化平衡树，每次使用拷贝出来的新节点即可。

::::warning[注意]

1. FHQ-Treap 可持久化时需要复制节点，如果直接把随机数复制过去就会出现相同的随机数，破坏随机性质，导致树退化，复杂度没有保证。\
所以有另一种替代方法：合并两个节点时现场产生一个随机数，并与这两个节点子树大小分别比较，决定哪个节点在上面。

2. 这题会卡空间，所以需要定期遍历平衡树得到当前的序列，然后重新建树（这样可以把复制出来没有用的节点处理掉）。

::::

代码因为操作没有函数封装可能有点难阅读，见谅。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls a[x].l
#define rs a[x].r
const int mo=1e9+7;
int n,m,cn,la,rt,tp[300001],nu;
mt19937 rnd(time(0));
int rd(int l,int r){
	return uniform_int_distribution<int>(l,r)(rnd);
}
struct T{
	int l,r,v,si,su;
	int l1,l2,l3;
}a[4000001];
int nw(int v){
	a[++cn]={0,0,v,1,v,-1,0,0};
	return cn;
}
int cl(int x){
	a[++cn]=a[x];
	return cn;
}
void pu(int x){
	a[x].si=a[a[x].l].si+a[a[x].r].si+1;
	a[x].su=((a[a[x].l].su+a[a[x].r].su)%mo+a[x].v)%mo;
}
void pd(int x){
	if(a[x].l3||a[x].l1!=-1||a[x].l2){
		if(a[x].l)a[x].l=cl(a[x].l);
		if(a[x].r)a[x].r=cl(a[x].r);
	}
	if(a[x].l1!=-1){
		if(a[x].l){
			a[ls].su=1ll*a[ls].si*a[x].l1%mo;
			a[ls].v=a[ls].l1=a[x].l1;
			a[ls].l2=a[ls].l3=0;
		}
		if(a[x].r){
			a[rs].su=1ll*a[rs].si*a[x].l1%mo;
			a[rs].v=a[rs].l1=a[x].l1;
			a[rs].l2=a[rs].l3=0;
		}
		a[x].l1=-1;
	}
	if(a[x].l2){
		if(a[x].l){
			a[ls].su+=(1ll*a[ls].si*a[x].l2%mo);
			a[ls].su%=mo,a[ls].v=(a[ls].v+a[x].l2)%mo;
			a[ls].l2=(a[ls].l2+a[x].l2)%mo;
		}
		if(a[x].r){
			a[rs].su+=(1ll*a[rs].si*a[x].l2%mo);
			a[rs].su%=mo,a[rs].v=(a[rs].v+a[x].l2)%mo;
			a[rs].l2=(a[rs].l2+a[x].l2)%mo;
		}
		a[x].l2=0;
	}
	if(a[x].l3){
		swap(ls,rs),a[x].l3=0;
		if(a[x].l)a[ls].l3^=1;
		if(a[x].r)a[rs].l3^=1;
	}
}
void spl(int no,int v,int&x,int&y){
	if(!no){x=y=0;return;}
	pd(no);int t=a[a[no].l].si+1;
	if(v>=t)x=cl(no),spl(a[x].r,v-t,a[x].r,y),pu(x);
	else y=cl(no),spl(a[y].l,v,x,a[y].l),pu(y);
}
int mg(int x,int y){
	if(!x||!y)return x+y;
	pd(x),pd(y);
	if(rd(0,a[x].si+a[y].si-1)<a[x].si){
		x=cl(x);
		a[x].r=mg(a[x].r,y),pu(x);
		return x;
	}else{
		y=cl(y);
		a[y].l=mg(x,a[y].l),pu(y);
		return y;
	}
}
int bd(int l,int r){
	if(l>r)return 0;
	int mi=(l+r)>>1;
	int no=nw(tp[mi]);
	a[no].l=bd(l,mi-1);
	a[no].r=bd(mi+1,r),pu(no);
	return no;
}
void dfs(int x){
	if(!x)return;pd(x),dfs(a[x].l);
	tp[++nu]=a[x].v,dfs(a[x].r);
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n>>m,srand(time(0));
	for(int i=1;i<=n;i++)cin>>tp[i];
	rt=bd(1,n);
	for(int i=1;i<=m;i++){
		int op,l,r,p,q,v,fl;cin>>op;
		if(op==1){
			cin>>l>>r;int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			cout<<a[y].su<<'\n';
			rt=mg(x,mg(y,z));
		}else if(op==2){
			cin>>l>>r>>v;int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			y=cl(y);
			a[y].l1=a[y].v=v,a[y].l2=0;
			a[y].su=1ll*a[y].si*v%mo;
			rt=mg(x,mg(y,z));
		}else if(op==3){
			cin>>l>>r>>v;int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			y=cl(y),a[y].l2+=v,a[y].l2%=mo;
			a[y].v+=v,a[y].v%=mo; 
			a[y].su=(a[y].su+1ll*a[y].si*v%mo)%mo;
			rt=mg(x,mg(y,z));
		}else if(op==4){
			cin>>l>>r>>p>>q,fl=0;
			if(l>p)swap(l,p),swap(r,q),fl=1; 
			int x,y,z,X,Y,Z;
			spl(rt,q,X,Z),spl(X,p-1,X,Y);
			spl(X,r,x,z),spl(x,l-1,x,y);
			if(!fl)rt=mg(mg(x,mg(y,z)),mg(y,Z));
			else rt=mg(mg(x,mg(Y,z)),mg(Y,Z));
		}else if(op==5){
			cin>>l>>r>>p>>q;
			if(l>p)swap(l,p),swap(r,q); 
			int x,y,z,X,Y,Z;
			spl(rt,q,X,Z),spl(X,p-1,X,Y);
			spl(X,r,x,z),spl(x,l-1,x,y);
			rt=mg(mg(x,mg(Y,z)),mg(y,Z));
		}else{
			cin>>l>>r;int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			y=cl(y),a[y].l3^=1,rt=mg(x,mg(y,z));
		}
		if(cn>=3600000){
			nu=0,dfs(rt),rt=cn=0;
			rt=bd(1,n);
		}
	}
	nu=0,dfs(rt);
	for(int i=1;i<=n;i++)cout<<tp[i]<<' ';
	return 0;
}
```
