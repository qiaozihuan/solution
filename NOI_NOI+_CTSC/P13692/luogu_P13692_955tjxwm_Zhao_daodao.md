# [CEOI 2025] lawnmower

补充一下另一篇题解的式子。

首先考虑我们肯定只会在一下两种情况清空收集箱。

- 收集箱满时。
- 一条草道被推完时。

于是可以 dp。设 $f_{i,j}$ 表示当前完成前 $i$ 道，此时收集箱剩余 $j$ 的最小时间。

先不考虑第二种情况。

设 $k=(j+v_i)\bmod C$，则 $f_{i-1,j}$ 只能转移到 $f_{i,k}$，带若干系数。

首先，显然每次在 $C$ 的倍数时需要清理收集箱，总共有 $\lfloor\frac{j+v_i}{C}\rfloor$ 次。

并且，如果第 $i$ 草道没有推完，我们就需要一直推，总共有 $\lceil\frac{j+v_i}{C}\rceil$ 次。

所以转移式子如下：
$$
f_{i,k}=\min(f_{i,k},f_{i-1,j}+\lfloor\frac{j+v_i}{C}\rfloor B+\lceil\frac{j+v_i}{C}\rceil a_i)
$$
再考虑收割完第 $i$ 条草道后可以清空，有转移：
$$
f_{i,0}=\min(f_{i,0},f_{i,j}+B)
$$
结合上面两个式子，有 $O(nC)$ 的做法。

发现第一个式子中，因为 $j\in [0,C)$，所以 $\lfloor\frac{j+v_i}{C}\rfloor$ 和 $\lceil\frac{j+v_i}{C}\rceil$ 都只有至多 $2$ 种取值。

于是，第一种转移就是 $O(1)$ 段区间加，之后整体下标在模意义下偏移 $-v_i$。

第二个转移就是区间取 $\min$，单点赋值。

显然可以线段树维护，记录偏移量，但是要动态开店，我不想写。

所以维护平衡树，就可以直接修改下标了。

注意：每一次转移至多会在下标 $0$ 处多插入一个值，所以最后整个平衡树大小是 $O(n)$ 的，直接维护就可以了。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=2e5+5;
int a[MAXN],v[MAXN];
inline int Nxt(int j,int V,int C){
	int res=min((j+V)/C*C+C-1,(j+V+C-1)/C*C)-V;
	return min(C-1,res);
}
mt19937 rnd(time(0));
struct Tree{
	#define ls(x) tr[x].ls
	#define rs(x) tr[x].rs
	#define pl(x) tr[x].pl	
	#define tag1(x) tr[x].tag1
	#define tag2(x) tr[x].tag2
	#define mn(x) tr[x].mn
	#define val(x) tr[x].val
	#define rd(x) tr[x].rd
	int ls,rs,pl,tag1,tag2,mn,val,rd;
}tr[MAXN*2];int tot,rt;
inline int New(int v,int i){
	int nw=++tot;
	mn(nw)=val(nw)=v,rd(nw)=rnd(),pl(nw)=i;
	return nw;
}
inline void turn1(int q,int k){
	if(q)pl(q)+=k,tag1(q)+=k;
}
inline void turn2(int q,int k){
	if(q)val(q)+=k,mn(q)+=k,tag2(q)+=k;
}
inline void up(int q){
	mn(q)=val(q);
	if(ls(q))mn(q)=min(mn(ls(q)),mn(q));
	if(rs(q))mn(q)=min(mn(rs(q)),mn(q));
}
inline void down(int q){
	if(tag1(q)){
		if(ls(q))turn1(ls(q),tag1(q));
		if(rs(q))turn1(rs(q),tag1(q));
		tag1(q)=0;
	}
	if(tag2(q)){
		if(ls(q))turn2(ls(q),tag2(q));
		if(rs(q))turn2(rs(q),tag2(q));
		tag2(q)=0;
	}
}
void split(int u,int ql,int&x,int&y){
	if(!u){x=y=0;return ;}
	down(u);
	if(pl(u)<=ql){
		x=u,split(rs(u),ql,rs(u),y);
	}else{
		y=u;split(ls(u),ql,x,ls(u));
	}
	up(u);
}
int merge(int x,int y){
	if(!x||!y)return x+y;
	down(x),down(y);
	if(rd(x)<rd(y)){
		rs(x)=merge(rs(x),y);
		up(x);return x;
	}else{
		ls(y)=merge(x,ls(y));
		up(y);return y;
	}
}
long long mow(signed n,signed C,signed B,vector<signed>&A,vector<signed>&V){
	for(int i=1;i<=n;i++)a[i]=A[i-1],v[i]=V[i-1];
	rt=New(0,0);
	for(int i=0;i<n;i++){
		int now=0,lft=0,rgt=rt;
		while(now<C){
			int nxt=Nxt(now,v[i+1],C),res;
			split(rgt,nxt,res,rgt);
			int del=(now+v[i+1])/C*B+(now+v[i+1]+C-1)/C*a[i+1];
			turn2(res,del);lft=merge(lft,res);
			now=nxt+1;
		}
		rt=lft;int x,y;
		split(rt,C-v[i+1]%C-1,x,y);
		turn1(x,v[i+1]%C),turn1(y,v[i+1]%C-C);
		rt=merge(y,x);
		int nw=mn(rt)+B;split(rt,0,x,y);
		if(x){
			if(nw<=mn(x))turn2(x,nw-mn(x));
		}else{
			x=New(nw,0);
		}
		rt=merge(x,y);
	}
	int x,y;split(rt,0,x,y);
	return mn(x);
}
```
