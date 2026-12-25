# Solution

所以这题和《【ZJOI2020】传统艺能》有任何区别吗。

注意到题目“复制”操作完全是一个噱头，问题可以转化为：设当前线段集合为 $S$，从 $S$ 中选一个子集 $T \subseteq S$ 将 $T$ 中元素按顺序操作到线段树上，定义 $f(T)$ 为带标记的节点数量。求 $\sum_{T \subseteq S} f(T)$ 的值。

还是考虑几种情况：记录 $0/1/2$ 三种点为一直没有、某个祖先有、自己有。考虑有哪些特殊的转移（显然有 $0\to 0$、$1 \to 1$、$2 \to 2$ 的转移，但是它们是平凡的；下文说的“有交”都指的是不包含且有重合）

1. 如果修改区间和父区间没有重合部分，那么 $0 \to 0$、$1 \to 1$、$2 \to 2$；
2. 如果修改区间包含父区间，那么 $0 \to 1$、$1 \to 1$、$2 \to 2$；
3. 如果修改区间和父区间有交。
   
     1. 如果修改区间包含这个区间，$0 \to 2$、$1 \to 2$、$2 \to 2$；
     2. 如果修改区间和这个区间无交，$0 \to 0$、$1 \to 2$、$2 \to 2$；
     3. 如果修改区间有交， $0 \to 0$、$1 \to 0$、$2 \to 0$。

时间空间管够，因此维护 $3 \times 3$ 的矩阵。现在只需要找到这五类点。

模拟线段树的 `update` 操作，可以把 $3.1$、$3.2$、$3.3$ 全扒拉出来。特别的，在 $3.1$ 部分，我们可以把所有 $2$ 类型的点找出来（他必定是一些子树构成的结构）；在 $3.2$ 部分，我们可以把所有 $1$ 类型的点找出来。那么矩阵 + 线段树维护 DP 即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10,MOD=998244353;
int n,m;
struct Matrix {int v[3][3];}e,upd[6],tval[MAXN<<2],sum[MAXN<<2],tag[MAXN<<2];
Matrix operator +(Matrix A,Matrix B) {
	ffor(i,0,2) ffor(j,0,2) A.v[i][j]=(A.v[i][j]+B.v[i][j])%MOD;
	return A;
}	
Matrix operator *(Matrix A,Matrix B) {
	Matrix C;
	memset(C.v,0,sizeof(C.v));
	ffor(i,0,2) ffor(j,0,2) ffor(k,0,2) C.v[i][k]=(C.v[i][k]+A.v[i][j]*B.v[j][k])%MOD;
	return C;	
}
Matrix operator ^(Matrix A,Matrix B) {
	Matrix C;
	memset(C.v,0,sizeof(C.v));
	ffor(i,0,0) ffor(j,0,2) ffor(k,0,2) C.v[i][k]=(C.v[i][k]+A.v[i][j]*B.v[j][k])%MOD;
	return C;	
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void push_up(int k) {return sum[k]=sum[lson]+tval[k]+sum[rson],void();}
void push_down(int k,int l,int r) {
	sum[lson]=sum[lson]^tag[k],sum[rson]=sum[rson]^tag[k],tval[lson]=tval[lson]^tag[k],tval[rson]=tval[rson]^tag[k];
	tag[lson]=tag[lson]*tag[k],tag[rson]=tag[rson]*tag[k],tag[k]=e;
	return ;	
}
void Add_tag(int k,int l,int r,int op) {
	tval[k]=tval[k]^upd[op];
	if(l==r) sum[k]=tval[k];
	else sum[k]=tval[k]+sum[lson]+sum[rson];
	return ;
}
void add_tag(int k,int op) {
	return tval[k]=tval[k]^upd[op],tag[k]=tag[k]*upd[op],sum[k]=sum[k]^upd[op],void();	
}
void update(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) {
		Add_tag(k,l,r,3);
		if(l!=r) push_down(k,l,r),add_tag(lson,2),add_tag(rson,2),push_up(k);
		return ;
	}
	if(x>r||y<l) {
		Add_tag(k,l,r,4);
		if(l!=r) push_down(k,l,r),add_tag(lson,1),add_tag(rson,1),push_up(k);
		return ;
	}
	push_down(k,l,r),Add_tag(k,l,r,5);
	update(lson,l,mid,x,y),update(rson,mid+1,r,x,y);
	return push_up(k),void();
}
void build(int k,int l,int r) {
	tag[k]=e,tval[k].v[0][0]=1;
	if(l==r) return sum[k].v[0][0]=1,void();
	build(lson,l,mid),build(rson,mid+1,r);
	return push_up(k),void();	
}
signed main() {
//	freopen("segment1.in","r",stdin);
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	e.v[0][0]=e.v[1][1]=e.v[2][2]=1;
	ffor(i,1,5) ffor(j,0,2) upd[i].v[j][j]=1;
	upd[1].v[0][0]++,upd[1].v[1][1]++,upd[1].v[2][2]++;
	upd[2].v[0][1]++,upd[2].v[1][1]++,upd[2].v[2][2]++;
	upd[3].v[0][2]++,upd[3].v[1][2]++,upd[3].v[2][2]++;
	upd[4].v[0][0]++,upd[4].v[1][2]++,upd[4].v[2][2]++;
	upd[5].v[0][0]++,upd[5].v[1][0]++,upd[5].v[2][0]++;
	build(1,1,n);
	ffor(i,1,m) {
		int op,l,r;
		cin>>op;
		if(op==2) cout<<sum[1].v[0][2]<<'\n';
		else cin>>l>>r,update(1,1,n,l,r);	
	}
	return 0;
}
```

调不出来上 LOJ 下数据就行了。
