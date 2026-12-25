我咋这么颓（

### 思路分析

先考虑平凡的暴力 dp，定义 $dp_{i,j}$ 表示对于前 $i$ 位，对第 $i$ 位操作了 $j$ 次的最大答案。

显然有转移：

$$
dp_{i,j}=\max_k\{dp_{i-1,k}-\max ( 0,j-k ) \times m\}+b_i\times [j\ge a_i]
$$

我们发现这个式子并不好求，因为有 $[j\ge a_i]$ 和 $\max (0,j-k)$ 两个限制，于是我们考虑分讨：

继续分讨另一个限制：
- 若 $j\ge a_i,k<a_i$，则我们要保证 $(j-k)m$ 尽可能的小，转化为 $j$ 要尽可能的小，所以当时的最优点显然位于 $j=a_i$，只进行更新这一位即可。

- 若 $j<a_i,k \ge a_i$，则没有 $k$ 的限制，考虑对于后续操作的贡献，显然 $j$ 越大越优，于是只更新 $j=a_i-1$ 这一位即可。

- 若 $j<a_i,k<a_i$，显然对于 $k$，为了不增加多余 $m$ 的贡献，最优的转移点是所有 $j\le k$，同第二点 $j$ 越大越优，故取最大转移点 $j=k$，所以不变。

- 若 $j\ge a_i,k\ge a_i$，同第三点，对于 $k$，最优的转移点只有 $j=k$，所以不变。

所以我们只用更新 $a_i,a_i-1$ 两个点即可，维护这个可以使用两个线段树，分别维护 $dp_{i,j}$ 和 $dp_{i,j}+jm$ 即可。

时间复杂度离散化之后就是 $O(n\log n)$，也可以写动态开点增加常数。
### 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5,inf=1e18;
int n,m,a[N],b[N],lsh[N*2],B=0;
struct sgt{
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	#define mid ((l+r)>>1)
	int tr[N<<3],f[N<<3];
	void up(int x){
		tr[x]=max(tr[ls(x)],tr[rs(x)]);
	}
	void Add(int x,int k){
		tr[x]+=k;
		f[x]+=k;
	}
	void lazy(int x){
		if(!f[x])return;
		Add(ls(x),f[x]);
		Add(rs(x),f[x]);
		f[x]=0;
	}
	void add(int x,int l,int r,int L,int R,int k){
		if(R<l||r<L)return;
		if(L<=l&&r<=R){
			Add(x,k);
			return;
		}
		lazy(x);
		add(ls(x),l,mid,L,R,k);
		add(rs(x),mid+1,r,L,R,k);
		up(x);
	}
	int get(int x,int l,int r,int L,int R){
		if(R<l||r<L)return -inf;
		if(L<=l&&r<=R)return tr[x];
		lazy(x);
		return max(get(ls(x),l,mid,L,R),get(rs(x),mid+1,r,L,R)); 
	}
	void ch(int x,int l,int r,int p,int k){
		if(!(l<=p&&p<=r))return;
		if(l==r){
			tr[x]=k;
			return;
		}
		lazy(x);
		ch(ls(x),l,mid,p,k);
		ch(rs(x),mid+1,r,p,k);
		up(x);
	}
	void build(int x,int l,int r,int v){
		f[x]=0;
		if(l==r){
			tr[x]=-lsh[l]*m*v;
			return;
		}
		build(ls(x),l,mid,v);
		build(rs(x),mid+1,r,v);
		up(x);
	}
}tr1,tr2;
void _main(){
	cin>>n>>m;
	B=0;
	lsh[++B]=0;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		lsh[++B]=a[i];
		lsh[++B]=a[i]-1;
	}
	sort(lsh+1,lsh+1+B);
	int pk=unique(lsh+1,lsh+1+B)-(lsh+1);
	tr1.build(1,1,pk,1);
	tr2.build(1,1,pk,0);
	int ans=0;
	for(int i=1;i<=n;i++){
		int x=lower_bound(lsh+1,lsh+1+pk,a[i])-(lsh);
        int X=tr1.get(1,1,pk,x-1,pk);
        int Y=tr2.get(1,1,pk,1,x);
        tr1.ch(1,1,pk,x-1,X);
        tr1.ch(1,1,pk,x,Y-a[i]*m);
        tr2.ch(1,1,pk,x-1,X+lsh[x-1]*m);
        tr2.ch(1,1,pk,x,Y);
        tr1.add(1,1,pk,x,pk,b[i]);
        tr2.add(1,1,pk,x,pk,b[i]);
        //cout<<X<<" "<<Y<<"\n";
	}
	cout<<tr1.tr[1]<<"\n";
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	// freopen("a.in","r",stdin);
	// freopen("a.out","w",stdout);
	int T;
	cin>>T;
	while(T--)_main();
	return 0;
}
```
