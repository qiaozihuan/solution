非常简单自然的做法，不知道这题凭啥有黑。

首先贪心一下，发现原题等价于求给定子矩形中每一行/列的 $\operatorname{mex}$ 的最小值，然后取两者的最大值。

我们回顾一下序列上区间 $\operatorname{mex}$ 的做法，对每个数 $v$ 的相邻两次出现 $(i,j)$，建一个点权为 $v$ 的点，然后查询 $[l,r]$ 相当于求所有 $i<l\leq r<j$ 的 $(i,j)$ 的点权最小值，二维数点即可。

那么这一题的做法就呼之欲出了，我们对每个数 $v$ 在第 $x$ 行的相邻两次出现 $(i,j)$ 建一个点 $(x,i,j)$，点权为 $v$，查询相当于找 $x_1\leq x\leq x_2\wedge i<l\leq r<j$ 的 $(x,i,j)$ 的点权最小值。

这看似是一个四位偏序，但是只要把 $x$ 放到最后一维，然后把三位偏序的树状数组改线段树就行了。

复杂度，$O((nm+q)\log(nm)\log (nm+q))$。

代码，人傻常数大，仅供参考。

```cpp
#include<bits/stdc++.h>
#define N 300009
#define ls (rt<<1)
#define rs (rt<<1|1)
using namespace std;
int n,m,q,tot;
vector<int> c[N],d[N];
struct node{
	int x,y,l,r,id;
	bool operator<(const node &b){
		return x<b.x||(x==b.x&&y>b.y)||(x==b.x&&y==b.y&&l>b.l)||(x==b.x&&y==b.y&&l==b.l&&id<b.id);
	}
} a[N<<2],b[N<<2];
int ans[N],res[N];
int tr[N<<2],Q[N][4];
inline void up(int rt){
	tr[rt]=min(tr[ls],tr[rs]);
}
void upd(int rt,int l,int r,int x,int v,bool flag){
	if(l==r){
		if(flag)tr[rt]=v;
		else tr[rt]=min(tr[rt],v);
	}
	else{
		int mid=l+r>>1;
		if(x<=mid)upd(ls,l,mid,x,v,flag);
		else upd(rs,mid+1,r,x,v,flag);
		up(rt);
	}
}
int qry(int rt,int l,int r,int ql,int qr){
	if(ql<=l&&qr>=r)return tr[rt];
	else{
		int mid=l+r>>1;
		if(ql<=mid&&qr>mid)return min(qry(ls,l,mid,ql,qr),qry(rs,mid+1,r,ql,qr));
		else if(ql<=mid) return qry(ls,l,mid,ql,qr);
		else return qry(rs,mid+1,r,ql,qr);
	}
}
void cdq(int l,int r){
	if(l==r)return;
	int mid=l+r>>1;
	cdq(l,mid);cdq(mid+1,r);
	for(int i=l,j=l,k=mid+1;i<=r;i++){
		if(j<=mid&&(k>r||a[j].y>=a[k].y)){
			b[i]=a[j++];
			if(b[i].id<=0)upd(1,1,n,b[i].l,-b[i].id,0);
		}
		else{
			b[i]=a[k++];
			if(b[i].id>0)ans[b[i].id]=min(ans[b[i].id],qry(1,1,n,b[i].l,b[i].r));
		}
	}
	for(int i=l;i<=r;i++){
		a[i]=b[i];
		if(a[i].id<=0)upd(1,1,n,a[i].l,m,1);
	}
}
int lst[N];
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=(n<<2);i++)tr[i]=m;
	for(int i=1;i<=n;i++){
		c[i].resize(m+1);
		for(int j=1;j<=m;j++)cin>>c[i][j];
		for(int j=1;j<=m;j++){
			if(c[i][j]>=m)continue;
			a[++tot]=node{lst[c[i][j]]+1,j-1,i,i,-c[i][j]};
			lst[c[i][j]]=j;
		}
		for(int j=0;j<m;j++){
			a[++tot]=node{lst[j]+1,m,i,i,-j};
			lst[j]=0;
		}
	}
	for(int i=1;i<=q;i++){
		cin>>Q[i][0]>>Q[i][1]>>Q[i][2]>>Q[i][3];
		a[++tot]=node{Q[i][1],Q[i][3],Q[i][0],Q[i][2],i};
		ans[i]=m;
	}
	sort(a+1,a+tot+1);
	cdq(1,tot);
	swap(ans,res);swap(n,m);tot=0;
	for(int i=1;i<=(n<<2);i++)tr[i]=m;
	for(int i=1;i<=n;i++){
		d[i].resize(m+1);
		for(int j=1;j<=m;j++)d[i][j]=c[j][i];
		for(int j=1;j<=m;j++){
			if(d[i][j]>=m)continue;
			a[++tot]=node{lst[d[i][j]]+1,j-1,i,i,-d[i][j]};
			lst[d[i][j]]=j;
		}
		for(int j=0;j<m;j++){
			a[++tot]=node{lst[j]+1,m,i,i,-j};
			lst[j]=0;
		}
	}
	for(int i=1;i<=q;i++){
		a[++tot]=node{Q[i][0],Q[i][2],Q[i][1],Q[i][3],i};
		ans[i]=m;
	}
	sort(a+1,a+tot+1);cdq(1,tot);
	for(int i=1;i<=q;i++)cout<<max(ans[i],res[i])<<"\n";
	return 0;
}
```
