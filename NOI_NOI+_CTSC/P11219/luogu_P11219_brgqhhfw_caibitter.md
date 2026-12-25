[tp](https://www.luogu.com.cn/problem/P11219)

考时+考后总共写了 150+ 行的无用代码，被自己菜晕了。

为了方便我们认为题目是 A 和 B 在进行操作（对应 $c_1,w_1$ 和 $c_2,w_2$），A 的操作将区间内的数打上标记而 B 把区间内数的标记去除。

先考虑不带修改的情况。首先观察到 A 在 B 之前操作，则 A 做完操作之后 B 可能可以立刻将其中的一部分标记清除。那有没有某些位置的标记是永远无法被 B 清除的呢？答案是肯定的，我们不妨考察一个位置 $i$ 能被打标记但不能被清除的条件：

- 能被打标记：只考虑这个位置，A 操作区间尽量短显然是不劣的（即区间长为 $1$ 和为 $a_i$），则有条件 $\bold{a_i\le w_1}$。
- 不能被清除：此时 B 操作区间尽量长显然是不劣的。则有条件 **不存在一个长为 $\min(n,c_2)$ 的区间使得总和 $> w_2$ 且包含了位置 $i$**。

然而注意到如果存在 $a_i>w_1$ 则这个点永远打不了标记，我们特判掉这种情况，此后一个点不能被 B 操作到就是满足条件的。

那么 A 当然可以先把这些点打上标记。之后剩下一些点，A 给剩下的点打标记时有些会被 B 清掉。怎么样才能让 B 来不及清掉呢？

可以想到一个很容易让 B 清不掉的条件：A 能操作一个区间使得所有剩下的点被覆盖（这之后全部的点有标记，游戏直接结算了）。对于更弱的情况是否能做到呢？

**结论**：当且仅当 A 能操作一个区间使得所有剩下的点被覆盖时才能胜利。

**证明**：充分性显然。如果不能一次操作全部覆盖，我们考虑 B 的所有最优合法（即长为 $\min(n,c_2)$，总和 $> w_2$）操作区间，显然覆盖所有剩下的点就是覆盖这些区间。我们取其中最左边和最右边的区间，由于 A 不能一次全部覆盖，一次最多只能完全覆盖最左边和最右边中的一个，B 只要把被覆盖的那个区间的标记删除即可，此后又会回到最左边和最右边的区间都未被打标记的情况。只有一个区间也同理。

于是思路就明朗了。对于无修改的情况，我们可以先确保每个 $a_i\le w_1$，然后求出 B 当前的所有最优合法操作区间，检视 A 覆盖所有 B 操作区间需要的最小区间，检查区间是否合法即可。这会就可以做 $O(n^2)$ 了。

考虑优化。判断所有 $a_i\le w_1$ 是简单的，方法很多。至于求询问区间中的 B 的操作区间，由于单个数据内可能的长为 $c_2$ 的区间只有 $O(n)$ 个，排序后单点修改对其贡献是连续的，且在 $O(\log n)$ 的复杂度内找到一个符合条件的区间并加入复杂度是正确的，可以用线段树维护。我们把符合条件的区间加入一个 set，对于一个询问二分找出符合条件的区间有哪些即可。注意询问区间长度不足 $c_2$ 时 B 一次操作长度不能达到 $c_2$，需要特判！这样就知道了 B 能操作的区间的范围，用树状数组求和判断 A 能否操作这个范围即可。

复杂度 $O(n\log n)$。

```cpp
namespace{
//
const int N=3e5+3;
int n,m,num2;
ll c1,c2,w1,w2,a[N];
// st: B 能操作的区间的左端点的集合
// st2: 满足 ai > w1 的 i 的集合
set<int> st,st2;
struct bit{
	ll c[N];
	void write(int x,ll k){
		for(;x<=n;x+=x&-x) c[x]+=k;
	}
	ll query(int x,ll res=0){
		for(;x;x&=x-1) res+=c[x];
		return res;
	}
} T;
ll b[N];
struct seg2{// (max, +)
	struct node{
		ll v,lz;
	} t[N<<2];
	inline void pushup(int f){
		t[f].v=max(t[f<<1].v,t[f<<1|1].v);
	}
	inline void pend(int f,ll k){
		t[f].v+=k;t[f].lz+=k;
	}
	inline void pushdown(int f){
		if(t[f].lz){
			pend(f<<1,t[f].lz);pend(f<<1|1,t[f].lz);
			t[f].lz=0;
		}
	}
	void build(int f,int l,int r){
		if(l==r){
			t[f].v=b[l];
			return;
		}
		int mid=l+r>>1;
		build(f<<1,l,mid);build(f<<1|1,mid+1,r);
		pushup(f);
	}
	void write(int f,int l,int r,int x,int y,ll k){
		if(x<=l&&r<=y) return pend(f,k);
		pushdown(f);
		int mid=l+r>>1;
		if(x<=mid) write(f<<1,l,mid,x,y,k);
		if(y>mid) write(f<<1|1,mid+1,r,x,y,k);
		pushup(f);
	}
	int maxpos(int f,int l,int r){
		if(l==r) return l;
		pushdown(f);
		int mid=l+r>>1;
		if(t[f<<1].v==t[f].v) return maxpos(f<<1,l,mid);
		return maxpos(f<<1|1,mid+1,r);
	}
} T2;
void upd(){
	while(T2.t[1].v>w2){
		int p=T2.maxpos(1,1,num2);
		// 找到这个区间后将其值减去无穷也就是删除
		// 单次查找 O(log n)，区间共 O(n) 个
		T2.write(1,1,num2,p,p,-lnf);
		st.insert(p);
	}
}
void work(){
	n=read();m=read();c1=read();c2=read();w1=read();w2=read();
	c2=min(c2,1ll*n);
	num2=n-c2+1;
	F(i,1,<=n){
		a[i]=read();T.write(i,a[i]);
		if(a[i]>w1) st2.insert(i);
	}
	F(i,1,<=c2) b[1]+=a[i];
	// 计算每个区间的区间和
	F(i,2,<=num2) b[i]=b[i-1]-a[i-1]+a[c2-1+i];
	T2.build(1,1,num2);
	upd();
	F(i,1,<=m){
		int op=read(),x=read(),y=read();
		if(op==1){
			a[x]+=y;
			T.write(x,y);
			if(a[x]>w1) st2.insert(x);
			int l2=max(1ll,x-c2+1),r2=min(num2,x);
			T2.write(1,1,num2,l2,r2,y);
			upd();
		}else{
			auto it=st2.lower_bound(x);
			if(it!=st2.end()&&*it<=y){
				puts("tetris");continue;
			}
			int l=n+1,r=0;
			if(y-x+1>=c2){
				auto il=st.lower_bound(x),ir=st.upper_bound(y-c2+1);
				if(il!=ir){
					--ir;
					l=*il;r=*ir+c2-1;
				} 
			}else{
				if(T.query(y)-T.query(x-1)>w2) l=x,r=y;
			}
			bool b=0;
			if(l>r) b=1;
			else if(r-l+1<=c1&&T.query(r)-T.query(l-1)<=w1) b=1;
			else b=0;
			puts(b?"cont":"tetris");
		}
	}
}
}
```
