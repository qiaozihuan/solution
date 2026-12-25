先说一下本题的离线做法：首先先把整个序列离散化一下使值域在 $\left[1,10^5\right]$。

答案就是 $r_3-l_3+r_2-l_2+r_1-l_1+3-3k$，其中 $k$ 表示区间共有的数的个数。

我们的想法是让最终的 `bitset` 中的每个数都落到不同的位置上，则在 $[pos,pos+cnt_i)$ 都用来统计 $i$ 这个数。每次直接对三个 `bitset` 求并在来个 `count` 即可，很容易就拆成 $3m$ 次询问上莫队。

考虑怎么转在线做法。例如你是从高往低放数，我们每次从整块转移：每次加数若你不知道一个数存了多少个 $1$，直接找到从你应该第一个放的数往前找第一个 $0$ 放，并且记录一下放的位置。

但是往前找第一个 $0$ 最劣复杂度不是 $O(\frac{n}{w})$ 的吗？慢着，我们仔细分析一下：每种数最多只会找 $1$ 次。若你加了这个数，则说明这个数的对应的位置没有填满，每次找最多为 $\frac{cnt_i}{w}+O(1)$ 次，假设块长为 $B$，总的复杂度最劣是 $O(\sum_{i=1}^n\frac{cnt_i}{w}+B)=O(\frac{n}{w}+B)$ 的。

其实还可以对于每个块在预处理时处理前面和后面每次加新数对应的位置，但是空间稍微劣一些。

空间给得有点不够，我们把块长开小点。

代码：

```cpp
//省略快读
#define pcnt(x) __builtin_popcountll(x)
struct bitst{
	unsigned long long a[1600];
	inline void reset(){__builtin_memset(a,0,sizeof(a));}
	inline bitst operator=(const bitst&b)noexcept{__builtin_memcpy(a,b.a,sizeof(a));return*this;}
	inline void reset(int x)noexcept{a[x>>6]&=~(1ull<<(x&63));}
	inline void set(int x)noexcept{a[x>>6]|=(1ull<<(x&63));}
	inline void flip(int x)noexcept{a[x>>6]^=(1ull<<(x&63));}
	inline bool operator[](int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline bool have(int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline int _Find_prev0(int pos)noexcept{
		unsigned long long tmp=(~a[pos>>6])<<(63-(pos&63));
		if(tmp)return((pos>>6)<<6)+(pos&63)-__builtin_clzll(tmp);
		for(int i=(pos>>6)-1;~i;--i)if(~a[i])return __lg(~a[i])+(i<<6);
		return -1;
    }
};
constexpr int N=1e5+50;
constexpr int block=500;
bitst bs[N/block+5][N/block+5],t,t1,t2,t3;
int n,m,a[N],b[N],cnt[N],fr[N],bl[N],L[N/block+5],R[N/block+5];
#define query(x,l,r)\
	if(bl[l]+1>=bl[r]){\
		t##x.reset();\
		for(int i=l;i<=r;++i){\
			t##x.set(fr[a[i]]--);\
		}\
		for(int i=l;i<=r;++i)fr[a[i]]=cnt[a[i]];\
	}else{\
		t##x=bs[bl[l]+1][bl[r]-1];\
		for(int i=R[bl[l]];i>=l;--i){\
			(fr[a[i]]!=cnt[a[i]])?(t##x.set(fr[a[i]]--)):(fr[a[i]]=t##x._Find_prev0(fr[a[i]]),t##x.set(fr[a[i]]--));\
		}\
		for(int i=L[bl[r]];i<=r;++i){\
			(fr[a[i]]!=cnt[a[i]])?(t##x.set(fr[a[i]]--)):(fr[a[i]]=t##x._Find_prev0(fr[a[i]]),t##x.set(fr[a[i]]--));\
		}\
		for(int i=R[bl[l]];i>=l;--i)fr[a[i]]=cnt[a[i]];\
		for(int i=L[bl[r]];i<=r;++i)fr[a[i]]=cnt[a[i]];\
	}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>a[i],b[i]=a[i];sort(b+1,b+n+1);int nb=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(b+1,b+nb+1,a[i])-b;
	for(int i=1;i<=n;++i)++cnt[a[i]];for(int i=1;i<=n;++i)cnt[i]+=cnt[i-1];
	fill(bl+1,bl+min(n,block)+1,1);for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	__builtin_memcpy(fr,cnt,sizeof(int)*(n+2));
	for(int i=1;i<=bl[n];++i)L[i]=(i-1)*block+1,R[i]=min(i*block,n);
	for(int i=1;i<=bl[n];++i){
		t.reset();
		for(int j=i;j<=bl[n];++j){
			for(int k=L[j];k<=R[j];++k)t.set(fr[a[k]]--);
			bs[i][j]=t;
		}
		__builtin_memcpy(fr,cnt,sizeof(int)*(n+2));
	}
	for(int p=1,l1,r1,l2,r2,l3,r3;p<=m;++p){
		cin>>l1>>r1>>l2>>r2>>l3>>r3;
		{query(1,l1,r1)};{query(2,l2,r2)};{query(3,l3,r3)};
		int ans=0;
		int ans0=0,ans1=0,ans2=0,ans3=0;
		int ans4=0,ans5=0,ans6=0,ans7=0;
		for(int i=0;i<1600;i+=8){
			ans0+=pcnt(t1.a[i]&t2.a[i]&t3.a[i]),
			ans1+=pcnt(t1.a[i^1]&t2.a[i^1]&t3.a[i^1]),
			ans2+=pcnt(t1.a[i^2]&t2.a[i^2]&t3.a[i^2]),
			ans3+=pcnt(t1.a[i^3]&t2.a[i^3]&t3.a[i^3]),
			ans4+=pcnt(t1.a[i^4]&t2.a[i^4]&t3.a[i^4]),
			ans5+=pcnt(t1.a[i^5]&t2.a[i^5]&t3.a[i^5]),
			ans6+=pcnt(t1.a[i^6]&t2.a[i^6]&t3.a[i^6]),
			ans7+=pcnt(t1.a[i^7]&t2.a[i^7]&t3.a[i^7]);
		}ans=ans0+ans1+ans2+ans3+ans4+ans5+ans6+ans7;
		cout<<r1-l1+1+r2-l2+1+r3-l3+1-3*ans<<'\n';
	}
	return 0;
}
```
