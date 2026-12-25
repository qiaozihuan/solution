# Sol
先考虑一个 $O(n^2)$ DP。

一个关键观察是可能的值个数不超过 $2n-1$ 个，因此可以考虑枚举最小值，然后跑一遍 $O(n)$ 的 DP 求最大值的最小可能值，$f_i$ 表示前缀到 $i$ 这个序列被填满的最小最大值。转移是简单的。

考虑升序枚举最小值，相当于每次有些转移状态不合法，具体的，自己值小于限定的最小值的块不允许使用，考虑把这些块的权值设做 $\infty$ 即可。

那么就简单的，不难发现 DP 转移可以使用 min-max 矩阵进行 DDP，钦定最小值变化时修改与其等值的所有块的价值为 $\infty$ 即可，总修改次数是 $2n-1$，于是就 $O(n\log n)$ 做完了。矩阵构造也是简单的，这里省略。

# Code
```cpp
const int N=2e5+5,M=4e5+5;

int n,m;
ll a[N],x[M],t[N];
ll f[N],ans;

struct matrix{
	ll dat[2][2];
	matrix(){rep(i,0,1)rep(j,0,1)dat[i][j]=INF;}
	inline ll* operator[](int x){return dat[x];}
	friend inline matrix operator*(matrix a,matrix b){
		matrix c;
		rep(i,0,1)rep(j,0,1)rep(k,0,1)chmin(c[i][j],max(a[i][k],b[k][j]));
		return c;
	}
};

matrix dat[N<<2];
void build(int x=1,int l=0,int r=n){
	if(l==r){
		if(l==0){
			dat[x].dat[0][0]=0;
		}else{
			dat[x].dat[0][0]=a[l];
			dat[x].dat[0][1]=-INF;
			dat[x].dat[1][0]=t[l];
		}
		return;
	}
	int m=l+r>>1;
	build(x<<1,l,m);
	build(x<<1|1,m+1,r);
	dat[x]=dat[x<<1]*dat[x<<1|1];
}
void update(int k,int x=1,int l=0,int r=n){
	if(l==r){
		dat[x].dat[0][0]=a[l];
		dat[x].dat[0][1]=-INF;
		dat[x].dat[1][0]=t[l];
		return;
	}
	int m=l+r>>1;
	if(k<=m)update(k,x<<1,l,m);
	else update(k,x<<1|1,m+1,r);
	dat[x]=dat[x<<1]*dat[x<<1|1];
}

vec<int> va[M],vt[M];

inline void Main(){
	cin>>n;m=0;
    rep(i,1,n)cin>>a[i],x[++m]=a[i];
    rep(i,2,n)t[i]=a[i]+a[i-1],x[++m]=t[i];
    sort(x+1,x+1+m),m=unique(x+1,x+1+m)-x-1;
	rep(i,1,m)va[i].clear(),vt[i].clear();
    rep(i,1,n)a[i]=lower_bound(x+1,x+1+m,a[i])-x,va[a[i]].pub(i);
    rep(i,2,n)t[i]=lower_bound(x+1,x+1+m,t[i])-x,vt[t[i]].pub(i);
	t[1]=INF;
    ans=INF;
	build();
    rep(v,1,m){
		if(dat[1].dat[0][0]<INF)chmin(ans,x[dat[1].dat[0][0]]-x[v]);
		for(auto i:va[v])a[i]=INF,update(i);
		for(auto i:vt[v])t[i]=INF,update(i);
    }
    put(ans);
}
```
