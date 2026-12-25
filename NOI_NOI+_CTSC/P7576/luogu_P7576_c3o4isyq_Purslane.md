# Solution

简单题。

设每个位置**被增加的次数为 $c_i$**（特别的，$c_0=c_{n+1}=0$），则最少要加 $\sum_{i=1}^n \max\{0,c_i-c_{i-1}\}$ 次。

因此每个位置实际有用信息只有二元组 $(i,j)$，表示当前位的增加量，和之前的总爬坡量。注：显然 $i \le j$，因此实际上有用的对数为 $\dfrac{(t+1)(t+2)}{2}$，极限数据下是 $10$。

容易写出 $(i,j)$ 之间的转移，发现这是一个矩阵的形式，那么就可以 DDP 了。这时候可能想用线段树优化了。

但是发现我们不能允许 $O(n \log n)$ 次矩阵乘法。

假设我们要计算矩阵 $M_1M_2M_3 \cdots M_k$，但是我们发现实际上我们要用一个行向量 $A$，求出 $AM_1M_2\cdots M_k$。那么行向量和矩阵相乘就只需要进行 $100$ 次操作，能够用线段树维护了。

所以复杂度为：$O(nt^6 + qt^4 \log n)$，实际上有较小的常数，足以通过本题。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MOD=1e4+7;
int n,q,t,a[MAXN],id[4][4];
struct MAT {int v[10][10];}ts[MAXN<<2];
struct VEC {int v[10];};
MAT operator *(MAT A,MAT B) {
	MAT res;memset(res.v,0,sizeof(res.v));
	ffor(i,0,9) ffor(j,0,9) ffor(k,0,9) res.v[i][k]=(res.v[i][k]+A.v[i][j]*B.v[j][k])%MOD;
	return res;
}
VEC operator *(VEC A,MAT B) {
	VEC res;memset(res.v,0,sizeof(res.v));
	ffor(i,0,9) ffor(k,0,9) res.v[k]=(res.v[k]+A.v[i]*B.v[i][k])%MOD;
	return res;
}
MAT gain(int a) {
	MAT res;
	memset(res.v,0,sizeof(res.v));
	ffor(i,0,t) ffor(j,i,t) ffor(dt,0,t) {
		int nj=j+max(0,dt-i);
		if(nj<=t) res.v[id[i][j]][id[dt][nj]]=a+dt;
	}
	return res;
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void build(int k,int l,int r) {
	if(l==r) return ts[k]=gain(a[l]),void();
	build(lson,l,mid),build(rson,mid+1,r);
	return ts[k]=ts[lson]*ts[rson],void();	
}
void query(int k,int l,int r,int x,int y,VEC &v) {
	if(x<=l&&r<=y) return v=v*ts[k],void();
	if(x<=mid) query(lson,l,mid,x,y,v);
	if(y>mid) query(rson,mid+1,r,x,y,v);
	return ;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q>>t;
	int tot=0;
	ffor(i,0,3) ffor(j,i,3) id[i][j]=tot++;
	ffor(i,1,n) cin>>a[i];
	build(1,1,n);
	ffor(i,1,q) {
		int l,r,res=0; cin>>l>>r;
		VEC ans; memset(ans.v,0,sizeof(ans.v));
		ans.v[id[0][0]]=1;
		query(1,1,n,l,r,ans);
		ffor(i,0,t) ffor(j,i,t) res=(res+ans.v[id[i][j]])%MOD;
		cout<<res<<'\n';
	}
	return 0;
}
```
