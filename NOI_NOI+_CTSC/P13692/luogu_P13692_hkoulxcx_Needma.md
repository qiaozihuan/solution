假交互，真难题。

考虑一个显然的 $dp$，$f_{i,j}$  表示割完前 $i$ 个草坪剩下 $j$ 时间的最小时间。发现状态数很难下降，考虑如何快速转移。

考虑 $a _ { i } $, 设 $s u m$ 表 示初始箱子余量为0时只考虑打扫完 $a _ { i }$ 至少需要多少时间。 

当 $a _ { i }$ 为 $c$ 的倍数时，显然有 $d p _ { i - 1 , 0 } + s u m \rightarrow d p _ { i , 0 } 。$ 

对于 $1 \leq j \leq c - 1 $, 有 $d p _ { i - 1 , j } + s u m + a _ { i } \rightarrow d p _ { i , j } ,$ 因为相比与余量 $0$，需要多向草坪跑一次清完最后一点。 

当 $a _ { i }$ 不为 $c$ 的倍数时，对于 $0 \leq j \leq c - \left( v _ { i } \bmod c \right) - 1 ,$ 有 $dp_{i−1,j} + s⁢⁢⁢u⁢⁢⁢m\rightarrow dp_{i,j + (v_{i}~mod ~c)}$ , 因为清未割草次数相同。 对于 $j = c - \left( v _ { i } \bmod c \right) $，有 $d p _ { i - 1 , j } + s u m + b \to d p _ { i , 0 } $，相比上一项要多清理一次未割草。 

对于 $c - \left( v _ { i } \bmod c \right) + 1 \leq j \leq c - 1 ,$ 有 $d p _ { i - 1 , j } + s u m + b + a _ { i } \rightarrow d p _ { i , j-c - \left( v _ { i } \bmod c \right) } $，相比上一项多跑一次草坪。 最后就是 $\min \left\{ d p _ { i , j } \right\} + b \rightarrow d p _ { i , 0 } $，因为任意容量都可以清空。 

我们发现这个转移被分为了至多三段，于是可以动态偏移下标 的位置，再用上区间加，全局最小值和
单点查询操作。

然后这些用线段树就可以全部做完啦，时间复杂度$O(n\log V)$，因为要动态开点。

细节：

- 为什么可以动态开点，而且同时有些标记没有下传：
  - 因为那些目前没有出现在可能的答案时一定不优，证明为什么只在过完草坪后才清除未满的草最优即可。
  - 因为他有区间转移的大小是相同的特点，所以可以采用**优化转移**这种做法。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,c,b,sum,root=1,cnt=1;
const int N=1e6+10;
struct node{
	int ls,rs;
	long long minx,tag;
	inline node():minx(0x3f3f3f3f3f3f3f3f){}
	inline void addtag(long long x){
		minx+=x,tag+=x;
	}
}d[N<<2];
inline void push_down(int v){
	if(d[v].tag){
		if(d[v].ls)d[d[v].ls].addtag(d[v].tag);
		if(d[v].rs)d[d[v].rs].addtag(d[v].tag);
		d[v].tag=0;
	}
}
void modify1(int &v,int l,int r,int w,long long x){
	if(!v) v=++cnt;
	if(l==r){
		d[v].minx=min(x,d[v].minx);return;
	}int mid=(l+r)>>1;
	push_down(v);
	w<=mid?modify1(d[v].ls,l,mid,w,x):modify1(d[v].rs,mid+1,r,w,x);
	d[v].minx=min(d[d[v].ls].minx,d[d[v].rs].minx);
}
long long query(int &v,int l,int r,int w){
	if(l==r) return d[v].minx;	
	int mid=(l+r)>>1;push_down(v);
	if(w<=mid) return query(d[v].ls,l,mid,w);
	else return query(d[v].rs,mid+1,r,w);
}
inline void modify2(int L,int R,long long x,int v=1,int l=0,int r=c-1){
	if(!v) return;
	if(L==l&&R==r) return d[v].addtag(x),void();
	int mid=(l+r)>>1;
	push_down(v);
	if(L<=mid) modify2(L,min(R,mid),x,d[v].ls,l,mid);
	if(R>mid) modify2(max(L,mid+1),R,x,d[v].rs,mid+1,r);
	d[v].minx=min(d[d[v].ls].minx,d[d[v].rs].minx);
}
void modify(int l,int r,long long x){
	if(l>r) return;
	l=(l+sum)%c,r=(r+sum)%c;
	if(l>r) modify2(0,r,x),modify2(l,c-1,x);
	else modify2(l,r,x);
}
long long mow(int N,int C,int B,vector<int>&a,vector<int>&v){
	n=N,c=C,b=B;
	modify1(root,0,c-1,0,0);
	for(int i=0;i<n;i++){
		long long val=(v[i]-1)/c+1;
		if(v[i]%c==0){
			modify(0,0,val*(a[i]+b));
			modify(1,c-1,val*(a[i]+b)+a[i]);
		}else{
			modify(0,c-v[i]%c-1,val*(a[i]+b)-b);
			modify(c-v[i]%c,c-v[i]%c,val*(a[i]+b));
			modify(c-v[i]%c+1,c-1,val*(a[i]+b)+a[i]);
		}long long tmp=d[1].minx+b;sum=((sum-v[i])%c+c)%c;
		modify1(root,0,c-1,sum,tmp);
	}
    return query(root,0,c-1,sum);
}
```
