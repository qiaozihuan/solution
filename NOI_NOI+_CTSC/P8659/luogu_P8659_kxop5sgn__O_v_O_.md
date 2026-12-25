另一道类似的题：P5586。

上面那题需要支持区间复制和两个区间交换（但保证区间不重叠），我们使用 FHQ-Treap 把两个区间分裂出来，交换或复制后"拼回去"即可。注意区间复制时，我们不能直接让两个区间共用根节点，不然一个区间的修改会对另一个区间有影响。于是可以考虑可持久化平衡树，每次使用拷贝出来的新节点拼回去。

而这题多了一个区间可能重叠的问题，显然我们不能同时分裂出两个区间。但是稍作思考即可得到替代方案：先分裂一个区间，记录下来然后拼回去，接着再分裂另一个区间，对它进行操作即可。其实没有什么本质区别。

至于区间加、区间和，在平衡树上记录、打懒标记就能解决。

::::warning[注意]

1. FHQ-Treap 可持久化时需要复制节点，如果直接把随机数复制过去就会出现相同的随机数，破坏随机性质，导致树退化，复杂度没有保证。\
所以有另一种替代方法：合并两个节点时现场产生一个随机数，并与这两个节点子树大小分别比较，决定哪个节点在上面。

2. 这题会卡空间，所以需要定期遍历平衡树得到当前的序列，然后重新建树（这样可以把复制出来没有用的节点处理掉）。

::::

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls a[x].l
#define rs a[x].r
int n,m,cn,la,rt,tp[100001],nu,A;
mt19937 rnd(time(0));
int rd(int l,int r){
	return uniform_int_distribution<int>(l,r)(rnd);
}
struct T{
	int l,r,v,si,su,tg;
}a[1000001];
int nw(int v){
	a[++cn]={0,0,v,1,v,0};
	return cn;
}
int cl(int x){
	a[++cn]=a[x];
	return cn;
}
void pu(int x){
	a[x].si=a[a[x].l].si+a[a[x].r].si+1;
	a[x].su=a[a[x].l].su+a[a[x].r].su+a[x].v;
}
void pd(int x){
	if(!a[x].tg)return;
	if(a[x].l){
		a[x].l=cl(a[x].l);
		a[ls].su+=a[ls].si*a[x].tg;
		a[ls].v=a[ls].v+a[x].tg;
		a[ls].tg=a[ls].tg+a[x].tg;
	}
	if(a[x].r){
		a[x].r=cl(a[x].r);
		a[rs].su+=a[rs].si*a[x].tg;
		a[rs].v=a[rs].v+a[x].tg;
		a[rs].tg=a[rs].tg+a[x].tg;
	}
	a[x].tg=0;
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
	cin>>A>>n>>m;
	for(int i=1;i<=n;i++)cin>>tp[i];
	rt=bd(1,n);
	for(int i=1;i<=m;i++){
		int op,l,r,p,q,v,fl;cin>>op;
		if(op==1){
			cin>>l>>r>>v;
			int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			y=cl(y);
			a[y].tg+=v,a[y].v+=v;
			a[y].su+=a[y].si*v;
			rt=mg(x,mg(y,z));
		}else if(op==2){
			cin>>l>>r>>p>>q;
			int x,y,z,no;
			spl(rt,q,x,z),spl(x,p-1,x,y);
			no=cl(y);
			rt=mg(x,mg(y,z));
			spl(rt,r,x,z),spl(x,l-1,x,y);
			a[y]=a[no];
			rt=mg(x,mg(y,z));
		}else if(op==3){
			cin>>l>>r;
			int x,y,z;
			spl(rt,r,x,z),spl(x,l-1,x,y);
			cout<<a[y].su<<'\n';
			rt=mg(x,mg(y,z));
		}
		if(cn>=800000){
			nu=0,dfs(rt),rt=cn=0;
			rt=bd(1,n);
		}
	}
	return 0;
}
```
