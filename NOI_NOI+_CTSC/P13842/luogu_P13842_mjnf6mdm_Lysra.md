### [P13842 篱莘龙](https://www.luogu.com.cn/problem/P13842)

**标签：线段树，平衡树，ad-hoc**

### Solution

感觉难点在于注意到 $a_i>b_i$ 的 $i$ 最多选一个，其余的都很常规。

至于证明，考虑存在 $i,j$ 满足 $a_i>b_i,a_j>b_j$ 都被选了，枚举所有 $a,b$ 组合方式容易发现一定矛盾，证毕。

选择的所有 $a_i<b_i$ 的 $i$ 则需满足所有 $[a_i,b_i]$ 交集不为空，否则也不合法，证明方法同上。

因此对于不选择 $a_i>b_i$ 的 $i$ 的情况，直接将所有 $[a_i,b_i]$ 区间加到线段树上查询 $\max$ 即可。

若选择了一个 $a_i>b_i$ 的 $i$，那么这个区间不能包含任何 $a_j<b_j$ 的 $a_j,b_j$，也就是与其余区间要么被包含，要么交集为空。

这些都可以用线段树动态维护，由于每个 $a_i>b_i$ 的点最多被删除一次，均摊下来是 $O(n\log n)$ 的。

最后还要注意 $a_i>b_i$ 贡献的处理方式，直接将整个区间加到线段树里是不可取的，因为最多选一个这样的 $i$，而这些区间之间可能有交，那么一个点由 $a_i>b_i$ 获得的贡献可能 $>1$。

但我们可以对 $a_i$ 或者 $b_i$ 进行单点加来规避这个问题，正确性显然。

代码偷懒用了个 `set`，常数太大，数据分治了一下才过，但整体复杂度是稳定单 $\log$ 的（

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
namespace IO{
	template<typename T> inline void write(T x){
		if(x<0) putchar('-'),x=-x;
		if(x==0){
			putchar('0'); return ;
		}
		if(x>9) write(x/10);
		putchar(x%10+'0');
		return ;
	}
	template<typename T> inline void read(T &x){
		x=0; int w=1; char ch=getchar();
		while(!isdigit(ch)){
			if(ch=='-') w=-1; ch=getchar();
		}
		while(isdigit(ch))
			x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		x*=w; return ;
	}
}
using namespace IO;
using namespace std;
const int INF=1e18;
struct tree{
	int v,id,lz;
};
struct tree1{
	tree t[N<<3];
	void push_up(int p){
		t[p].v=max(t[p<<1].v,t[p<<1|1].v);
	}
	void push_down(int p){
		t[p<<1].lz+=t[p].lz,t[p<<1].v+=t[p].lz;
		t[p<<1|1].lz+=t[p].lz,t[p<<1|1].v+=t[p].lz;
		t[p].lz=0;
	}
	void add(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){t[p].v+=v,t[p].lz+=v;return;}
		int mid=l+r>>1; push_down(p);
		if(L<=mid) add(p<<1,l,mid,L,R,v);
		if(R>mid) add(p<<1|1,mid+1,r,L,R,v);
		push_up(p);
	}
}T1;
struct tree2{
	tree t[N<<3];
	void build(int p,int l,int r){
		t[p].id=l,t[p].v=INF;
		if(l==r) return;
		int mid=l+r>>1;
		build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	}
	void push_up(int p){
		if(t[p<<1].v<t[p<<1|1].v) t[p].v=t[p<<1].v,t[p].id=t[p<<1].id;
		else t[p].v=t[p<<1|1].v,t[p].id=t[p<<1|1].id;
	}
	void add(int p,int l,int r,int x,int v){
		if(l==r){t[p].v=v;return;}
		int mid=l+r>>1;
		if(x<=mid) add(p<<1,l,mid,x,v);
		else add(p<<1|1,mid+1,r,x,v);
		push_up(p);
	}
	tree query(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R) return t[p];
		int mid=l+r>>1; tree lt,rt;
		if(L<=mid) lt=query(p<<1,l,mid,L,R);
		if(R>mid) rt=query(p<<1|1,mid+1,r,L,R);
		if(L>mid) return rt; if(R<=mid) return lt;
		if(lt.v<rt.v) return lt; return rt;
	}
}T2;
int c,n;
set<int>s;
void solve(int x){
	if(c!=13&&c!=14) s.insert(x);
	while(true){
		tree t=T2.query(1,1,n,x,n);
		if(t.v>=x) return;
		T1.add(1,1,n,t.id,t.id,-1);
		T2.add(1,1,n,t.id,INF);
	}
}
signed main(){
	read(c),read(n),n<<=1,s.insert(INF),T2.build(1,1,n);
	for(int i=1,l,r;i<=n/2;i++){
		read(l),read(r);
		if(l<=r){
			solve(l),solve(r);
			T1.add(1,1,n,l,r,1),write(T1.t[1].v),putchar('\n');
		}else{
			swap(l,r);
			int k=*s.lower_bound(l);
			if(k<=r){
				write(T1.t[1].v),putchar('\n');
				continue;
			}
			T1.add(1,1,n,r,r,1),T2.add(1,1,n,r,l);
			write(T1.t[1].v),putchar('\n');
		}
	}
	return 0;
}
```
