高贵的 `bitset` 无人能挡。

先将离线下来将每个值进行一遍离散化使得其每个值互不相同。

考虑查询的情况：如果我们能取一个区间的位集合，那查询是可以直接 $O(\frac{n}{w})$ 做的（手写查询前驱，后继，第 $k$ 个 $1$ 的位置，前缀 $1$ 的个数）。

我们将整个序列分为 $B$ 个块，记录 $B$ 个 `bitset`，第 $i$ 个 `bitset` 记录的是第 $1$ 个到第 $i$ 个块所有数的位集合。因为每个数互不相同，加入一个数就相当于在一个位置上异或一下。由于异或的性质，我们可以再求出每个块所有数的位集合后再前缀异或就可以做到预处理 $O(\frac{nB}{w})$。

取一个区间的位集合的话通过整块差分一下，散块加入进去每次为 $O(\frac{n}{w}+\frac{n}{B})$。

修改的话：有 $B$ 个块，故每次只有 $O(B)$ 个块会被修改。

总复杂度为 $O(\frac{nB}{w}+\frac{n^2}{w}+\frac{n^2}{B}+nB)$。取 $B=\sqrt n$ 可以做到 $O(\frac{n\sqrt n}{w})$ 空间复杂度（本题中的空间只有将近 32MB），$O(\frac{n^2}{w})$ 的时间复杂度（设 $n,m$ 同阶）。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=2e5;
constexpr int block=500;
struct bitst{
	unsigned long long a[6400];
	inline void reset(){__builtin_memset(a,0,sizeof(a));}
	inline bitst operator=(const bitst&b)noexcept{__builtin_memcpy(a,b.a,sizeof(a));return*this;}
	friend inline bitst operator^(bitst a,const bitst&b)noexcept{
		for(int i=0;i<6400;++i)a.a[i]^=b.a[i];
		return a;
	}
	friend inline bitst operator^=(bitst&a,const bitst&b)noexcept{
		for(int i=0;i<6400;++i)a.a[i]^=b.a[i];
		return a;
	}
	inline void reset(int x)noexcept{a[x>>6]&=~(1ull<<(x&63));}
	inline void set(int x)noexcept{a[x>>6]|=(1ull<<(x&63));}
	inline void flip(int x)noexcept{a[x>>6]^=(1ull<<(x&63));}
	inline bool operator[](int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline bool have(int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline int _Find_prev(int pos)noexcept{
		if(pos==0)return -1;--pos;
		unsigned long long tmp=a[pos>>6]<<(63-(pos&63));
		if(tmp)return((pos>>6)<<6)+(pos&63)-__builtin_clzll(tmp);
		for(int i=(pos>>6)-1;~i;--i)if(a[i])return __lg(a[i])+(i<<6);
		return -1;
    }
    inline int _Find_next(int pos)noexcept{
		++pos;if(pos==(6400<<6))return 6400<<6;
		unsigned long long tmp=a[pos>>6]>>(pos&63);
		if(tmp)return __builtin_ctzll(tmp)+(pos&63)+((pos>>6)<<6);
		for(int i=(pos>>6)+1;i<6400;++i){
			if(a[i])return __builtin_ctzll(a[i])+(i<<6);
		}return 6400<<6;
	}
	inline int _Find_val(int pos)noexcept{
		for(int i=0;i<6400;++i){
			if((pos-=__builtin_popcountll(a[i]))<=0){
				i=((i+1)<<6)-1;
				while(1){
					if(have(i)&&!pos)return i;
					pos+=have(i--);
				}
			}
		}return 6400<<6;
	}
	inline int _Find_rank(int k)noexcept{
		int pos=0;
		for(int i=(k>>6)-1;~i;--i){
			pos+=__builtin_popcountll(a[i]);
		}
		for(int i=(k>>6)<<6;i<k;++i)pos+=have(i);
		return pos+1;
	}
};
bitst t[(N+5)/block+2],s1;
int pa[(N+5)<<1],sa[(N+5)<<1];
struct node{int x,id;}st[(N+5)<<1],st2[(N+5)<<1],st3[(N+5)<<1];int top;
struct node2{
	int op,l,r,k;
}q[N+5];
int n,m,a[N+5],bl[N+5],L[(N+5)/block+2],R[(N+5)/block+2],blcnt;
inline void query(int l,int r){
	if(bl[l]+1>=bl[r]){
		s1.reset();
		for(int i=l;i<=r;++i)s1.flip(a[i]);
		return;
	}
	s1=t[bl[r]-1]^t[bl[l]];
	for(int i=R[bl[l]];i>=l;--i)s1.flip(a[i]);
	for(int i=L[bl[r]];i<=r;++i)s1.flip(a[i]);
}
inline void solve_rank(int l,int r,int k){query(l,r);cout<<	  s1._Find_rank(k)   <<'\n';}
inline void solve_val (int l,int r,int k){query(l,r);cout<<st[s1._Find_val (k)].x<<'\n';}
inline void solve_prev(int l,int r,int k){query(l,r);cout<<(((top=s1._Find_prev(k))==(-1	 ))?-2147483647:st[top].x)<<'\n';}
inline void solve_next(int l,int r,int k){query(l,r);cout<<(((top=s1._Find_next(k))==(6400<<6))? 2147483647:st[top].x)<<'\n';}
inline void change(int p,int x){for(int i=bl[p];i<=blcnt;++i)t[i].flip(a[p]),t[i].flip(x);a[p]=x;}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i],st[++top]=node{a[i],i};
	for(int i=1;i<=m;++i){
		cin>>q[i].op;
		switch(q[i].op){
			case 1:cin>>q[i].l>>q[i].r>>q[i].k,st[++top]=node{q[i].k,i+n};break;
			case 2:cin>>q[i].l>>q[i].r>>q[i].k							 ;break;
			case 3:cin>>q[i].l		  >>q[i].k,st[++top]=node{q[i].k,i+n};break;
			case 4:cin>>q[i].l>>q[i].r>>q[i].k,st[++top]=node{q[i].k,i+n};break;
			case 5:cin>>q[i].l>>q[i].r>>q[i].k,st[++top]=node{q[i].k,i+n};break;
		}
	}
	sort(st+1,st+top+1,[](node&x,node&y){return x.x<y.x;});
	for(int i=1,now=1;i<=top;++i){if(st[now].x!=st[i].x)now=i;pa[i]=now;}
	for(int i=top,now=top;i>=1;--i){if(st[now].x!=st[i].x)now=i;sa[i]=now;}
	for(int i=1;i<=top;++i){
		if(st[i].id<=n){a[st[i].id]=i;continue;}
		st[i].id-=n;
		switch(q[st[i].id].op){
			case 1:q[st[i].id].k=pa[i];break;
			case 3:q[st[i].id].k=i;break;
			case 4:q[st[i].id].k=pa[i];break;
			case 5:q[st[i].id].k=sa[i];break;
		}
	}
	for(int i=1;i<=block;++i)bl[i]=1;for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	blcnt=bl[n];for(int x=1;x<=bl[n];++x){
		L[x]=(x-1)*block+1,R[x]=min(x*block,n);t[x]=t[x-1];
		for(int i=L[x];i<=R[x];++i)t[x].flip(a[i]);
	}
	for(int i=1;i<=m;++i){
		switch(q[i].op){
			case 1:solve_rank(q[i].l,q[i].r,q[i].k);break;
			case 2:solve_val (q[i].l,q[i].r,q[i].k);break;
			case 3:change	 (q[i].l,       q[i].k);break;
			case 4:solve_prev(q[i].l,q[i].r,q[i].k);break;
			case 5:solve_next(q[i].l,q[i].r,q[i].k);break;
		}
	}
	return 0;
}
```
