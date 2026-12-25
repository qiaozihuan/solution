大家好，我喜欢暴力数据结构，于是我就用 bitset（Au jzp 的最爱） 在 luogu 上过了这题。

观察得知求的是区间虚树点数，我们考虑将相邻点的路径上的**边**全部点亮，虚树大小就是边数加一。

考虑 bitset，我们先求出根到每个点的 bitset，然后将两点异或就得到了路径的 bitset。

接下来就是区间查询 bitset 或的 popcount。

首先，我们发现空间寄了，于是每次只算一个值域区间的 popcount。

其次，如果用分治/线段树等算法，我们发现时间寄了

这与区间最小值是类似的，可以使用 由乃救爷爷 那题的做法。

每 $\log n$ 个数分一块，块间 st 表，块内暴力，前缀后缀预处理。

两个点在一块是 $\mathcal{O}(\dfrac{n\log n}w)$ 的，但是此时区间长极小，我们可以暴力建虚树。

总时间复杂度 $\mathcal{O}(n\log n+\dfrac{n^2}w)$。

我的实现没写区间长极小的情况，直接暴力。

同时记得手写 bitset。

```cpp
mt19937 rnd(her1);
const int Lim = 10000;
const int maxn = 1e5+5;
const int MAX = Lim/64+2;
// ll B[65536];IV init(){F(i,0,65535)B[i]=B[i>>1]+(i&1);}
ll n,m,q,ans[maxn],l[maxn],r[maxn],c[maxn];vector<ll>g[maxn];
const int B = 30;
struct Bitset{
	ull w[Lim/64+5];
	IV reset(){mem(w,0);}
	IV reset(ll x){w[x>>6]|=(1ull<<(x&63ull));}
	I count(){
		ll cnt=0;
		F(i,0,MAX)cnt+=__builtin_popcountll(w[i]);
		//B[w[i]&65535]+B[w[i]>>16ull&65535]+B[w[i]>>32ull&65535]+B[w[i]>>48ull&65535];
		return cnt;
	}
}bit[maxn],tmp[maxn],pre[maxn],suf[maxn],st[maxn/B+5][17],orz;
Bitset operator|(const Bitset&A,const Bitset&B){
	Bitset nw;nw.reset();
	F(i,0,MAX)nw.w[i]=A.w[i]|B.w[i];
	return nw;
}
Bitset operator^(const Bitset&A,const Bitset&B){
	Bitset nw;nw.reset();
	F(i,0,MAX)nw.w[i]=A.w[i]^B.w[i];
	return nw;
}

struct node{ll l,r,id;};vector<node>V;
ll wl[maxn],wr[maxn],w[maxn];
IV dfs(ll u,ll F,ll l,ll r){
	for(ll v:g[u])if(v^F){
		bit[v]=bit[u];
		if(l<=v&&v<=r)bit[v].reset(v-l);dfs(v,u,l,r);
	}
}
ll lg[maxn];IV init(ll n){lg[0]=-1;F(i,1,n)lg[i]=lg[i>>1]+1;}
Bitset Q(ll l,ll r){if(l>r)return orz;ll k=lg[r-l+1];return st[l][k]|st[r-(1<<k)+1][k];}
IV solve(ll n){
	// F(i,1,q){
	// 	orz.reset();
	// 	F(j,l[i],r[i])orz=orz|tmp[j];
	// 	ans[i]+=orz.count();
	// }
	init(n);
	ll cB=(n-1)/B+1;F(i,1,n)w[i]=(i-1)/B+1;
	F(i,1,cB)wl[i]=wr[i-1]+1,wr[i]=i*B;wr[cB]=n;
	F(i,1,cB){
		st[i][0].reset();F(j,wl[i],wr[i])st[i][0]=st[i][0]|tmp[j];
		pre[wl[i]]=tmp[wl[i]];F(j,wl[i]+1,wr[i])pre[j]=pre[j-1]|tmp[j];
		suf[wr[i]]=tmp[wr[i]];D(j,wr[i]-1,wl[i])suf[j]=suf[j+1]|tmp[j];
	}
	F(j,1,16)F(i,1,cB-(1<<j)+1)st[i][j]=st[i][j-1]|st[i+(1<<j-1)][j-1];

	F(i,1,q)if(l[i]<=r[i]){
		ll x=l[i],y=r[i],wx=w[x],wy=w[y];orz.reset();
		if(wx==wy){F(j,x,y)orz=orz|tmp[j];ans[i]+=orz.count();}
		else ans[i]+=(Q(wx+1,wy-1)|suf[x]|pre[y]).count();
	}
}
IV calc(ll l,ll r){
	F(i,1,m)bit[i].reset();dfs(1,0,l,r);
	F(i,1,m-1)tmp[i]=bit[c[i]]^bit[c[i+1]];solve(m-1);
}
int main(){
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);
	n=read();m=read();q=read();//init();
	F(i,1,n-1){
		ll u=read(),v=read();
		g[u].push_back(v);g[v].push_back(u);
	}
	F(i,1,m)c[i]=read();
	F(i,1,q)l[i]=read(),r[i]=read()-1;
	for(ll l=1,r=0;l<=n;l=r+1)r=min(r+Lim,n),calc(l,r);
	F(i,1,q)printf("%d\n",ans[i]+1);return 0;
}
```
