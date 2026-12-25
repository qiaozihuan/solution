## 思路

线段树合并。

线段树 $s$ 维护左右儿子 $l,r$ 和四个信息。

$u$ 表示下标在 $[l,r]$ 内在当前集合内的最大 $A$。

$v$ 表示下标在 $[l,r]$ 内不在当前集合内的最大 $B$,若 $l$ 到 $r$ 全在集合内，设为 $-\infty$。

$h$ 表示当前集合中下标落在区间 $[l,r]$ 内的元素个数，辅助判断该区间是否已被当前集合完全覆盖。

$s$ 记录答案。

考虑左右儿子怎么更新当前点。

首先 $h$ 就是两儿子求和，$u$ 是两儿子求最大值，这些很好理解。

更新 $v$，若某儿子集合为空，即儿子不存在，用[st表](去普及组吧，这不是你该来的地方)求出原序列最大值，若存在，用儿子的 $v$ 去更新。

$s$ 肯定可以继承儿子的答案，其次，因为 $a<b$ 所以在与 $leftson_u+rightson_v$ 比较。注意判断左儿子是否存在。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int oo=1e8;
int cid,n,typ,a[500005],b[500005],B[500005][21],c[25],rt[500005],f[500005],tot,x,y,last;
int fd(int x){
	if(f[x]==x)return x;
	else return f[x]=fd(f[x]);
}
int Max(int l,int r){
	int k=log2(r-l+1);
	return max(B[l][k],B[r-c[k]+1][k]);
}
struct tree{
	int l,r,u,v,s,h;
}s[10000005];
void push_up(int x,int l,int r){
	int m=(l+r)>>1;
	s[x].h=s[s[x].l].h+s[s[x].r].h;
	s[x].s=max({s[s[x].l].s,s[s[x].r].s,(s[x].l!=0)*(s[s[x].l].u+s[s[x].r].v+(s[x].r==0)*Max(m+1,r))});
	s[x].u=max(s[s[x].l].u,s[s[x].r].u);
	if(s[x].h<r-l+1){
		if(s[x].l==0)s[x].v=Max(l,m);
		else s[x].v=s[s[x].l].v;
		if(s[x].r==0)s[x].v=max(s[x].v,Max(m+1,r));	
		else s[x].v=max(s[x].v,s[s[x].r].v);
	}
	else s[x].v=-oo;
	return ;
}
void upd(int &x,int l,int r,int q){
	if(x==0){
		tot++;
		x=tot;
	}
	if(l==r){
		s[x].u=a[l];
		s[x].h=1;
		s[x].v=-oo;
		return ;
	}
	int m=(l+r)>>1;
	if(q<=m)upd(s[x].l,l,m,q);
	else upd(s[x].r,m+1,r,q);
	push_up(x,l,r);
	return ;
}
void merge(int &x,int y,int l,int r){
	if(x==0||y==0){
		x=x+y;
		return ;
	}
	if(l==r)return ;
	int m=(l+r)>>1;
	merge(s[x].l,s[y].l,l,m);
	merge(s[x].r,s[y].r,m+1,r);
	push_up(x,l,r);
	return ;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>cid>>n>>typ;
	c[0]=1;
	for(int i=1;i<=21;i++)c[i]=c[i-1]*2;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++){
		cin>>b[i];
		B[i][0]=b[i];
		f[i]=i;
	}
	for(int j=1;c[j]<=n;j++){
		for(int i=1;i+c[j]-1<=n;i++){
			B[i][j]=max(B[i][j-1],B[i+c[j-1]][j-1]);
		}
	}
	for(int i=1;i<=n;i++){
		upd(rt[i],1,n,i);
	}
	for(int i=1;i<n;i++){
		cin>>x>>y;
		x=x^(last*typ);
		y=y^(last*typ);
		merge(rt[fd(x)],rt[fd(y)],1,n);
		f[fd(y)]=fd(x);
		last=s[rt[fd(x)]].s;
		cout<<last<<"\n";
	}
	return 0;
}
```
