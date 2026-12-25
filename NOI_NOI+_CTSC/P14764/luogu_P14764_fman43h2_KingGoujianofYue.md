月赛为啥能出这种题而且还能放到最后？

类似于题解区现有的 $O(n^\frac{5}{3})$ 的做法，本题可以使用分块套 `bitset` 做到 $O(n\sqrt n+\frac{n^2}{w})$。

整块用两种 `bitset` 存：一种存一个数次数，另一种存一个数次数出现的次数。注意一下这里存的顺序，此处我们以升序存为例。

散块每次加数若你不知道一个数存了多少个 $1$，直接找到从你应该第一个放的数往前找第一个 $0$ 放，并且记录一下放的位置。往前找第一个 $0$。总的复杂度是对的：每种数最多只会找 $1$ 次。若你加了这个数，则说明这个数的对应的位置没有填满，每次找最多为 $\frac{cnt_i}{w}+O(1)$ 次。单次复杂度是 $O(\frac{n}{w}+\sqrt n)$。

代码也是很好写的：

```cpp
struct bitst{
	unsigned long long a[800];
	inline void reset(){__builtin_memset(a,0,sizeof(a));}
	inline bitst operator=(const bitst&b)noexcept{__builtin_memcpy(a,b.a,sizeof(a));return*this;}
	inline void set(int x)noexcept{a[x>>6]|=(1ull<<(x&63));}
	inline void flip(int x)noexcept{a[x>>6]^=(1ull<<(x&63));}
	inline bool operator[](int x)noexcept{return (a[x>>6]>>(x&63))&1;}
	inline int _Find_prev0(int pos)noexcept{
		unsigned long long tmp=(~a[pos>>6])<<(63-(pos&63));
		if(tmp)return((pos>>6)<<6)+(pos&63)-__builtin_clzll(tmp);
		for(int i=(pos>>6)-1;~i;--i)if(~a[i])return __lg(~a[i])+(i<<6);
		return -1;
    }
    inline int _Find_prev1(int pos)noexcept{
		unsigned long long tmp=a[pos>>6]<<(63-(pos&63));
		if(tmp)return((pos>>6)<<6)+(pos&63)-__builtin_clzll(tmp);
		for(int i=(pos>>6)-1;~i;--i)if(a[i])return __lg(a[i])+(i<<6);
		return -1;
    }
};
constexpr int N=5e4+5;
constexpr int block=400;
constexpr int B=N/block+3;
int n,m,a[N],lastans;
bitst bs[B][B],ct[B][B],t,c;
int bl[N],L[B],R[B],cnt[N],fr[N],frct[N],ccnt[N],calc[N];
vector<int>vc[N];
#define solve(k) c.flip(vc[a[k]][cnt[a[k]]-fr[a[k]]]),t.set(fr[a[k]]--),c.flip(vc[a[k]][cnt[a[k]]-fr[a[k]]])
inline void work(int l,int r,int k){
	if(bl[l]+1>=bl[r]){
		t.reset(),c.reset();
		for(int i=l;i<=r;++i)solve(i);
		for(int i=l;i<=r;++i)fr[a[i]]=cnt[a[i]];
	}else{
		t=bs[bl[l]+1][bl[r]-1],c=ct[bl[l]+1][bl[r]-1];
		for(int i=R[bl[l]];i>=l;--i)(fr[a[i]]!=cnt[a[i]])?solve(i):(fr[a[i]]=t._Find_prev0(fr[a[i]]),solve(i));
		for(int i=L[bl[r]];i<=r;++i)(fr[a[i]]!=cnt[a[i]])?solve(i):(fr[a[i]]=t._Find_prev0(fr[a[i]]),solve(i));
		for(int i=R[bl[l]];i>=l;--i)fr[a[i]]=cnt[a[i]];
		for(int i=L[bl[r]];i<=r;++i)fr[a[i]]=cnt[a[i]];
	}
	lastans=c._Find_prev1(frct[k]),lastans=(lastans<=frct[k-1])?0:calc[lastans];
	cout<<lastans<<'\n';
}
int main(){
	cin>>n;for(int i=1;i<=n;++i)cin>>a[i];
	
	for(int i=1;i<=n;++i)++cnt[a[i]];
	for(int i=1;i<=n;++i)for(int j=1;j<=cnt[i];++j)++ccnt[j];
	for(int i=2;i<=n;++i)ccnt[i]+=ccnt[i-1];
	__builtin_memcpy(frct,ccnt,sizeof(int)*(n+2));
	
	for(int i=n,j;i>=1;--i)
	for(j=1,vc[i].reserve(cnt[i]+1),vc[i].emplace_back(n+1);j<=cnt[i];++j)
	vc[i].emplace_back(ccnt[j]),calc[ccnt[j]--]=i;
	for(int i=1;i<=n;++i)cnt[i]+=cnt[i-1];__builtin_memcpy(fr,cnt,sizeof(int)*(n+2));
	
	fill(bl+1,bl+min(n,block)+1,1);for(int i=block+1;i<=n;++i)bl[i]=bl[i-block]+1;
	for(int i=1;i<=bl[n];++i)L[i]=(i-1)*block+1,R[i]=min(i*block,n);
	
	for(int i=1;i<=bl[n];t.reset(),c.reset(),__builtin_memcpy(fr,cnt,sizeof(int)*(n+2)),++i)
	for(int j=i;j<=bl[n];bs[i][j]=t,ct[i][j]=c,++j)for(int k=L[j];k<=R[j];++k)solve(k);
	
	cin>>m;int l,r,k;while(m--)cin>>l>>r>>k,l^=lastans,r^=lastans,k^=lastans,lastans=0,work(l,r,k);
	return 0;
}
```
