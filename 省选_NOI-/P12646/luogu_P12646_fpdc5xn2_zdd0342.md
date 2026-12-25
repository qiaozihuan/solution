## [KOI 2024 Round 1] 升序

首先，对于每个数肯定是一直操作直到大于等于上一个数。

如果已经满足条件，显然不会继续操作。

设每个数的操作次数为 $c_i$。

再观察一下，这个操作是较为“相对”的。也就是说 $c_i$ 只跟 $c_{i-1},a_{i-1},a_i$ 有关。

并且在 $a_{i-1},a_i$ 不变的情况下，$c_i-c_{i-1}$ 是较为固定的。

首先可以定义 $d_i$：

- 若 $a_{i-1}=a_i$，$d_i=0$。
- 若 $a_{i-1}<a_i$，$d_i=-x$，其中 $x$ 为最小的 $x$ 使得 $A\times 2^x\ge B$。
- 若 $a_{i-1}>a_i$，$d_i=x$，其中 $x$ 为最小的 $x$ 使得 $A\le B\times 2^x$。

那么，$c_i=\max(0,d_i+c_{i-1})$。

就是说，变化量为 $d_i$，但是如果 $a_{i-1}$ 特别小，$a_i$ 特别大，$d_i$ 可能是负数。所以要跟 $0$ 取 $\max$。

所以区间 $[l,r]$ 的答案就是初始 $c_l=0$，对于 $[l+1,r]$ 进行上述计算后 的 $\sum_{i=l}^{r} c_i$ 的值。

---

下面是我的无脑做法。

考虑扫描线，对于 $r$ 从小到大的顺序扫描，维护每一个 $l$ 的答案。

$r-1\rightarrow r$ 的操作就是添加一个 0，全局加，全局取 $\max$。

因为每次操作完会对 0 取 $\max$，所以添加的 0 其实就是可能的最小值。

并且全局加和全局取 $\max$ 不改变相对大小，所以 $r$ 固定时答案序列肯定是单调不增的。

所以，取 $\max$ 其实是后缀推平，然后求 $\sum_{i=l}^{r}c_i$ 其实就是历史和。

于是，随便上个线段树维护一下就完了。

复杂度 $O(n\log n)$。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define Pair pair<int,int>
using namespace std;
const int MAXN=2.5e5+5;
int n,q,a[MAXN],nd[MAXN];
struct mat{
	int z[3][3];
	mat(){memset(z,0,sizeof z);}
	mat(int k){
		z[0][0]=1,z[0][1]=0,z[0][2]=0;
		z[1][0]=0,z[1][1]=1,z[1][2]=0;
		z[2][0]=k,z[2][1]=0,z[2][2]=1;
	}
	int*operator[](int x){return z[x];}
	inline bool nd(){bool flg=0;for(int i=0;i<=2;i++)for(int j=0;j<=2;j++)flg|=z[i][j]!=(i==j);return flg;}
	inline void I(){for(int i=0;i<=2;i++)for(int j=0;j<=2;j++)z[i][j]=(i==j);}
	inline friend mat operator *(mat a,mat b){
		mat c;
		c[0][0]=a[0][0]*b[0][0]+a[0][1]*b[1][0]+a[0][2]*b[2][0];
		c[0][1]=a[0][0]*b[0][1]+a[0][1]*b[1][1]+a[0][2]*b[2][1];
		c[0][2]=a[0][0]*b[0][2]+a[0][1]*b[1][2]+a[0][2]*b[2][2];
		c[1][0]=a[1][0]*b[0][0]+a[1][1]*b[1][0]+a[1][2]*b[2][0];
		c[1][1]=a[1][0]*b[0][1]+a[1][1]*b[1][1]+a[1][2]*b[2][1];
		c[1][2]=a[1][0]*b[0][2]+a[1][1]*b[1][2]+a[1][2]*b[2][2];
		c[2][0]=a[2][0]*b[0][0]+a[2][1]*b[1][0]+a[2][2]*b[2][0];
		c[2][1]=a[2][0]*b[0][1]+a[2][1]*b[1][1]+a[2][2]*b[2][1];
		c[2][2]=a[2][0]*b[0][2]+a[2][1]*b[1][2]+a[2][2]*b[2][2];
		return c;
	}
}tag[MAXN<<2];
struct vec{
	int z[3];
	vec(){memset(z,0,sizeof z);}
	int&operator[](int x){return z[x];}
	inline void I(){z[0]=z[1]=0,z[2]=1;}
	inline friend vec operator *(vec a,mat b){
		vec c;
		c[0]=a[0]*b[0][0]+a[1]*b[1][0]+a[2]*b[2][0];
		c[1]=a[0]*b[0][1]+a[1]*b[1][1]+a[2]*b[2][1];
		c[2]=a[0]*b[0][2]+a[1]*b[1][2]+a[2]*b[2][2];
		return c;
	}
}tr[MAXN<<2];
int mn[MAXN<<2];
#define ls(x) ((x)<<1)
#define rs(x) ((x)<<1|1)
void build(int l,int r,int q){
	tag[q].I(),tr[q].I();mn[q]=0;
	if(l==r)return ;int mid=l+r>>1;
	build(l,mid,ls(q)),build(mid+1,r,rs(q));
}
void turn(int q,mat k){
	tr[q]=tr[q]*k,tag[q]=tag[q]*k;
	vec c;c.I();c[0]=mn[q];
	mn[q]=(c*k)[0];
}
void up(int q){
	mn[q]=min(mn[ls(q)],mn[rs(q)]);
}
void down(int q){
	if(tag[q].nd()){
		turn(ls(q),tag[q]);
		turn(rs(q),tag[q]);
		tag[q].I();
	}
}
void update(int l,int r,int ql,int qr,int q,mat k){
	if(ql<=l&&r<=qr)return turn(q,k);
	int mid=l+r>>1;down(q);
	if(ql<=mid)update(l,mid,ql,qr,ls(q),k);
	if(mid<qr)update(mid+1,r,ql,qr,rs(q),k);
    up(q);
}
int get(int l,int r,int ql,int q){
    if(ql<l||(r<=ql&&mn[q]>=0))return n+1;
	if(l==r)return (tr[q][0]>=0?n+1:l);
	int mid=l+r>>1;down(q);
    int x=get(l,mid,ql,ls(q));
    if(x!=n+1)return x;
    return get(mid+1,r,ql,rs(q));
}
vec qry(int l,int r,int ql,int q){
	if(l==r)return tr[q];
	int mid=l+r>>1;down(q);
	if(ql<=mid)return qry(l,mid,ql,ls(q));
	if(mid<ql)return qry(mid+1,r,ql,rs(q));
}
vector<Pair>G[MAXN];int ans[MAXN];
signed main(){
    cin.tie(0);
    cout.tie(0);
    ios::sync_with_stdio(false);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=2;i<=n;i++){
		int A=a[i-1],B=a[i];
		while(A<B)nd[i]--,A<<=1;
		while(A>B)nd[i]++,B<<=1;
	}
	for(int i=1;i<=q;i++){
		int l,r;cin>>l>>r;
		if(l<r)G[r].push_back(Pair(l+1,i));
	}
	build(1,n,1);
	mat C,D;
	C[0][0]=0,C[0][1]=0,C[0][2]=0;
	C[1][0]=0,C[1][1]=1,C[1][2]=0;
	C[2][0]=0,C[2][1]=0,C[2][2]=1;
	D[0][0]=1,D[0][1]=1,D[0][2]=0;
	D[1][0]=0,D[1][1]=1,D[1][2]=0;
	D[2][0]=0,D[2][1]=0,D[2][2]=1;
	for(int i=2;i<=n;i++){
		update(1,n,1,i,1,mat(nd[i]));
		int x=get(1,n,i,1);
		if(x<=i)update(1,n,x,i,1,C);
		update(1,n,1,i,1,D);
		for(auto [l,id]:G[i]){
			ans[id]=qry(1,n,l,1)[1];
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
}
```
