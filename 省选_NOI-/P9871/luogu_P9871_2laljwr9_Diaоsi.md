[[NOIP2023] 天天爱打卡](https://www.luogu.com.cn/problem/P9871)

线段树优化 $\mathtt{dp}$ 

弱化版的题目：[CF115E Linear Kingdom Races](https://www.luogu.com.cn/problem/CF115E)

先不考虑 $k$ 的限制，设 $f_i$ 表示跑到第 $i$ 天时能量的最高值是多少，$c(l,r)$ 表示跑完 $l\sim r$ 天获得的能量值，$w(l,r)$ 表示跑完 $l\sim r$ 天花费的能量值，有如下转移：

$$f_i\leftarrow\max\left(f_{i-1},\max_{j=0}^{i-1}\big\{f_j+c(j+1,i)-w(j+1,i)\big\}\right)$$

若 $f_i\leftarrow f_{i-1}$ 则表示第 $i$ 天不跑步。令 $s_j=f_j+c(j+1,i)-w(j+1,i)$，考虑用线段树去维护 $s_j$，从 $i-1$ 转移 $i$ 时我们需要更新前面所有 $s_j$ 的状态。

首先将 $s_j\ (0 \leq j< i)$ 全部减去 $d$，因为从第 $i-1$ 天跑到第 $i$ 天需要花费 $d$ 的能量值。

然后找到以 $i$ 为右端点的所有区间（也就是题目中的挑战），假设其对应的左端点为 $l$，然后将 $s_j\ (0 \leq j< l)$ 全部加上 $v$。因为若从这些点转移，则会完成当前挑战而获得 $v$ 的能量值。

上述两个操作可以用线段树的区间加法实现，转移的时候只需要查询 $[0,i-1]$ 的最大值即可，最后需要更新 $s_i\ (s_i\leftarrow f_i)$。 



------------


接下来考虑 $k$ 的限制，首先有一个 naive 的想法，就是把直接最后查询的区间改成 $[i-k,i-1]$。

但这个做法是**错误的**，注意到一种情况，两个区间 $p,q$ 紧贴在一起（也就是 $r_p+1=l_q$，后文简称为贴边），$q$ 区间长度小于 $k$ 且两个区间长度之和大于 $k$ 时，$r_q$ 对应的 $f_i$ 可能从 $r_p$ 对应的 $f_j$ 转移而来，导致两个区间都跑了，从而使答案变大。

不难发现，只有上述的这种情况会导致答案变大，于是我们考虑单独处理一下上面的这种情况。

对于一个 $i$ ，要找到和以 $i$ 为右端点的区间的左端点贴边的所有区间非常困难，并且这样非常难转移。正难则反，直接考虑以 $i$ 为右端点的区间会不会和其他区间左贴边，也就是考虑 $i+1$ 是否是任意一个区间的左端点。

若 $i+1$ 是任意区间的左端点，则最后更新 $s_i$ 时直接将其赋值为 $f_{i-1}$，也就是说这个点的 $f_i$ 直接由 $f_{i-1}$ 转移而来，这样在后续的转移中若要从 $i$ 转移，则一定对应的是第 $i$ 天没跑的状态。

那要是两个贴边的区间之和小于 $k$ 怎么办呢？这时候 $l_{p}-1$ **一定**还落在区间 $[i-k,i-1]$ 内，也就是说此时两个区间都跑的情况是能够从 $l_p-1$ 对应的 $f$ 值转移的。

我们就得到了一个 $\mathcal{O}(n\log n)$ 的做法，需要继续优化。



------------



注意到 $m$ 非常小，而在上述讨论中我们发现转移只需要用到 $r$ 和 $l-1$，所以我们只需要把每个区间对应的 $r$ 和 $l-1$ 离散化一下丢到线段树上就行。

但是新的问题来了，上面的 $\mathtt{dp}$ 中我们的 $d$ 是逐天逐天减的，也就是每经过一天就将前面的 $s_j$ 全部减去 $d$，但是离散化之后可能一次就跳了很多天，而要在一个维护区间信息的线段树上实现区间加等差数列貌似比较困难，我们需要别的方法去维护 $d$。

还是考虑正难则反，对于位置 $i$ 我们发现当 $n$ 天都转移完后，$s_i$ 被减了 $n-i$ 次 $d$，而转移到 $i+k$ 时 $s_i$ 被减了 $(n-i)-(n-i-k)$ 次 $d$ 。

对于初始时所有的 $s_j$ 都减去 $d\cdot(n-j)$，转移到 $i$ 时只修改挑战区间带来的贡献，查询最大值时将得到的答案直接加上 $d\cdot(n-i)$ 进行转移即可。

时间复杂度 $\mathcal{O}(m\log m)$。

由于本题严重卡常，故此处只贴部分代码，建议使用较为精细的实现方式，**不要开** ```std::unordered_map```。

[完整代码](https://www.luogu.com.cn/paste/6lj66ay8)


```Code:```
```cpp
int c,t,n,m,k,d,tot,cnt,s[N],pre[N];
ll ans;
vector<pair<int,int> > h[N];
gp_hash_table<int,int> ls,rs;
struct SegmentTree{
	int l,r;
	ll dat,tag;
	#define l(x) tre[x].l
	#define r(x) tre[x].r
	#define dat(x) tre[x].dat
	#define tag(x) tre[x].tag
}tre[N<<2];
inline void pushup(int x){
	dat(x)=max(dat(x<<1),dat(x<<1|1))+tag(x);
}
inline void build(int x,int l,int r){
	l(x)=l;r(x)=r;
	dat(x)=-INFF;tag(x)=0;
	if(l==r){pre[l]=x;dat(x)=-1ll*d*(n-s[l]);return;}
	int mid=(l+r)>>1;
	build(x<<1,l,mid);
	build(x<<1|1,mid+1,r);
	pushup(x);
}
inline void insert(int pos,ll val){
	int x=pre[pos];dat(x)+=val;
	while(x>1){x>>=1;pushup(x);}
}
inline void change(int x,int L,int R,ll val){
	int l=l(x),r=r(x);
	if(L<=l&&r<=R){
		dat(x)+=val;tag(x)+=val;
		return;
	}
	int mid=(l+r)>>1;
	if(L<=mid)change(x<<1,L,R,val);
	if(R>mid)change(x<<1|1,L,R,val);
	pushup(x);
}
inline ll query(int x,int L,int R){
	int l=l(x),r=r(x);
	if(L<=l&&r<=R)return dat(x);
	int mid=(l+r)>>1;ll val=-INFF;
	if(L<=mid)val=max(val,query(x<<1,L,R));
	if(R>mid)val=max(val,query(x<<1|1,L,R));
	return val+tag(x);
}
inline void add(int x){
	if(x<=0)return;
	if(!rs[x])s[++tot]=x,rs[x]=tot;
}
int main(){
	qio>>c>>t;
	while(t--){
		ans=cnt=tot=0;
		ls.clear();rs.clear();
		qio>>n>>m>>k>>d;
		for(int i=1;i<=m;i++){
			int x,y,v;
			qio>>x>>y>>v;
			if(y<=k){
				ls[x-y+1]=1;
				add(x);add(x-y);
				h[rs[x]].push_back(make_pair(x-y+1,v));
			}
		}
		sort(s+1,s+tot+1);
		build(1,0,tot);
		int ql=0;
		for(int i=1;i<=tot;i++){
			ll r=s[i],lst=ans;
			for(pair<int,int> z:h[rs[r]])
				change(1,0,lower_bound(s,s+tot+1,z.fi-1)-s,z.se);
			while(ql<=tot&&s[ql]<r-k)ql++;
			ans=max(ans,query(1,ql,i-1)+1ll*d*(n-r));
			insert(i,ls[r+1]?lst:ans);
		}
		qio<<ans<<'\n';
		for(int i=1;i<=tot;i++)h[i].clear();
	}
	return 0;
}
```
