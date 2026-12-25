考虑莫队 + 单点修改线段树维护答案，莫队模版不讲。

既然此题的 $a$ 数组不会有修改，我们不放现将 $a$ 数组排序。

那么我们用这个单点修改的线段树维护 $3$ 个变量：$t,suma,sumb$，表示最大匹配数量，还未匹配数量，匹配成功数量。

首先考虑初始化问题，开始肯定需要先把所有叶子结点的 $suma$ 初始化为 $1$。因为还没有开始并未开始匹配，所以都还是 $1$。考虑将两棵子树合并，设当前节点为 $id$，左儿子是 $ls$，右儿子是 $rs$，则 $sum1$ 和 $sum2$ 都应该等于两棵子树对应变量的和，$t$ 也应该如此，但仔细一想，不对啊，两棵子树和并肯定会产生新的匹配，而这个信的匹配也应该是 $\min\{suma_{ls},sumb_{rs}\}$，设此变量为 $p$，那么 $suma_{id}$ 和 $sumb_{id}$ 也应该需要减去对应的值，所以写出 $pushup$ 函数。

```cpp
void pushup(int id){
	int p=min(suma[ls],sumb[rs]);
	suma[id]=suma[ls]+suma[rs]-p;
	sumb[id]=sumb[ls]+sumb[rs]-p;
	t[id]=t[ls]+t[rs]+p;
	return;
}
```

接下来就是修改操作，首先线段树需要 $5$ 个变量，$l,r,id,pos,s$，当前线段树的左右端点，和编号，以及修改操作的位置，和当前操作是增加还是删除，由于我们对 $a$ 数组进行了排序，所以 $l$ 到 $r$ 是升序的，如果当 $a_r$+$b_{pos}$>$z$，说明这里没有我们需要的答案，一个都匹配不成功，直接 `return;`

当 $l$==$r$ 时说明找到了答案，此时分类讨论，如果是 $s$==$1$ 说明是增加操作。

- $suma_{id}$==$1$，则 $suma_{id}$=$0$，$t_{id}$+$1$。
- $suma_{id}$==$0$，则 $sumb_{id}$++。

如果当前 $s$==$0$，说明是删除操作。

- $sumb_{id}$==$0$，则 $t_{id}$=$0$,$suma_{id}$=$1$。
- $sumb_{id}$!=$0$ 则，$sumb_{id}$--，$t_{id}$=$1$，$suma_{id}$=$0$。

最后就是线段树往下搜了，肯定需要尽可能往大的跑，设 $mid$=$\frac{1}{2}$($l$+$r$)。如果 $a_{mid+1}$+$b_{pos}\le z$，则可以跑后面的，即 `check(mid+1,r,rs,pos,s);`，不然只能往前面跑，`check(l,mid,ls,pos,s);`

## Code

```cpp
#include<bits/stdc++.h>
#define ls id<<1
#define rs ls|1
using namespace std;
int n,m,z,f;
const int N=152505,M=52505;
int a[N],b[M];
int id[M];
int t[N*4],suma[N*4],sumb[N*4];
int ans[M];
struct no{
	int l,r,id;
}q[M];
bool cmp(no x,no y){
	if(id[x.l]==id[y.l]){
		if(id[x.l]&1){
			return x.r<y.r;
		}
		return x.r>y.r;
	}
	return id[x.l]<id[y.l];
}
void pushup(int id){
	int p=min(suma[ls],sumb[rs]);
	suma[id]=suma[ls]+suma[rs]-p;
	sumb[id]=sumb[ls]+sumb[rs]-p;
	t[id]=t[ls]+t[rs]+p;
	return;
}
void init(int l,int r,int id){
	if(l==r){
    	suma[id]=1;
		return;
	}
	int mid=(l+r)/2;
	init(l,mid,ls);
	init(mid+1,r,rs);
	pushup(id);
	return;
}
void check(int l,int r,int id,int pos,int s){
	if(a[l]+b[pos]>z){
		return;
	}
	if(l==r){
		if(s){
			if(suma[id]==1){
				suma[id]=0;
				t[id]=1;
			}else if(suma[id]==0){
				sumb[id]++;
			}
		}else{
			if(sumb[id]==0){
				t[id]=0;
				suma[id]=1;
			}else{
				sumb[id]--;
				t[id]=1;
				suma[id]=0;
			}
		}
		return;
	}
	int mid=(l+r)/2;
	if(b[pos]+a[mid+1]<=z){
		check(mid+1,r,rs,pos,s);
	}else{
		check(l,mid,ls,pos,s);
	}
	pushup(id);
	return;
}
void add(int x){
	check(1,n,1,x,1);
	return;
}
void del(int x){
	check(1,n,1,x,0);
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>z;
	f=sqrt(m);
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	sort(a+1,a+n+1);
	for(int i=1;i<=m;i++){
		cin>>b[i];
		id[i]=(i-1)/f+1;
	}
	int T;
	cin>>T;
	for(int i=1;i<=T;i++){
		cin>>q[i].l>>q[i].r;
		q[i].id=i;
	}
	sort(q+1,q+T+1,cmp);
	init(1,n,1);
	int x=1,y=0;
	for(int i=1;i<=T;i++){
		int ql=q[i].l,qr=q[i].r;
		while(x>ql){
			add(--x);
		}
		while(y<qr){
			add(++y);
		}
		while(x<ql){
			del(x++);
		}
		while(y>qr){
			del(y--);
		}
		ans[q[i].id]=t[1];
	}
	for(int i=1;i<=T;i++){
		cout<<ans[i]<<"\n";
	}
	return 0;
}
```
