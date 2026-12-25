线段树优化 DP 好题。

考虑到一条线段 $[l,r]$ 时，令 $f_{i,j}$ 表示当前右端点在 $i$ 位置的方案数的 $j$ 次方和。转移：

$$f_{r,x}=\sum_{p=0}^{l-1}\sum_{y=0}^{x}\binom{x}{y}f_{p,y}+\sum_{p=l}^{r-1}\sum_{y=0}^{x}f_{p,y}(x\in[0,k])$$

$$f_{p,x}=2f_{p,x}(p\in[r+1,2n],x\in[0,k])$$

初始值为 $f_{0,0}=1$，转移用线段树维护即可，时间复杂度 $O(n(k\log n+k^2))$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 100005
#define MAXK 15
#define Mod 1000000007
int n,k,C[MAXK][MAXK];
void init(){
	For(i,0,k){
		C[i][0]=1;
		For(j,1,i){
			C[i][j]=(C[i-1][j-1]+C[i-1][j])%Mod;
		}
	}
}
struct Node{
	int l,r;
}a[MAXN];
struct Data{
	int sum[MAXK];
	Data(){
		memset(sum,0,sizeof(sum));
	}
	void print(){
		For(i,0,k){
			cout<<i<<' ';
		}
		cout<<endl;
	}
};
Data operator +(const Data &x,const Data &y){
	Data ans;
	For(i,0,k){
		ans.sum[i]=(x.sum[i]+y.sum[i])%Mod;
	}
	return ans;
}
Data operator +(const Data &x,const int &y){
	Data ans;
	For(i,0,k){
		int mul=1;
		For(j,0,i){
			ans.sum[i]=(ans.sum[i]+1ll*C[i][j]*mul%Mod*x.sum[i-j]%Mod)%Mod;
			mul=1ll*mul*y%Mod;
		}
	}
	return ans;
}
Data operator *(const Data &x,const int &y){
	Data ans;
	For(i,0,k){
		ans.sum[i]=1ll*x.sum[i]*y%Mod;
	}
	return ans;
}
struct Tree{
	int l,r,mul;
	Data d;
}tr[MAXN*8];
void update(int c){
	tr[c].d=tr[c*2].d+tr[c*2+1].d;
}
void build(int c,int l,int r){
	tr[c].l=l;tr[c].r=r;
	tr[c].mul=1;
	if(l==0){
		tr[c].d.sum[0]=1;
	}
	if(l==r) return ;
	int mid=(l+r)/2;
	build(c*2,l,mid);
	build(c*2+1,mid+1,r);
}
void down(int c);
void mul(int c,int l,int r,int x){
	if(tr[c].l==l&&tr[c].r==r){
		tr[c].d=tr[c].d*x;
		tr[c].mul=1ll*tr[c].mul*x%Mod;
		return ;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(r<=mid) mul(c*2,l,r,x);
	else if(l>mid) mul(c*2+1,l,r,x);
	else mul(c*2,l,mid,x),mul(c*2+1,mid+1,r,x);
	update(c);
}
void cov(int c,int x,const Data &d){
	if(tr[c].l==tr[c].r){
		tr[c].d=d;
		return ;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(x<=mid) cov(c*2,x,d);
	else cov(c*2+1,x,d);
	update(c);
}
void down(int c){
	if(tr[c].mul!=1){
		mul(c*2,tr[c*2].l,tr[c*2].r,tr[c].mul);
		mul(c*2+1,tr[c*2+1].l,tr[c*2+1].r,tr[c].mul);
		tr[c].mul=1;
	}
}
Data query(int c,int l,int r){
	if(tr[c].l==l&&tr[c].r==r){
		return tr[c].d;
	}
	down(c);
	int mid=(tr[c].l+tr[c].r)/2;
	if(r<=mid) return query(c*2,l,r);
	else if(l>mid) return query(c*2+1,l,r);
	else return query(c*2,l,mid)+query(c*2+1,mid+1,r);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	init();
	For(i,1,n){
		cin>>a[i].l>>a[i].r;
	}
	sort(a+1,a+n+1,[&](Node x,Node y){
		return x.l<y.l;
	});
	build(1,0,n*2);
	For(i,1,n){
		auto [l,r]=a[i];
		cov(1,r,query(1,0,l-1)+1+query(1,l,r-1));
		if(r<n*2) mul(1,r+1,n*2,2);
	}
	cout<<query(1,0,n*2).sum[k]<<endl;
	return 0;
}
```
:::
