## 前言

线段树维护矩阵又是哪个星球的科技啊。

[更可爱的阅读体验](https://misaka16172.github.io/solution-p10822.html)

## 思路

考虑把询问离线按右端点排序之后扫描线。

记录每个数 $i$ 上次出现的位置 $lst_i$，每次加入一个新数 $a_r$ 对于 $l\in [1,lst_{a_r}]$ 的区间 $[l,r]$ 是没有贡献的，而对于 $l\in (lst_{a_r},r]$ 的区间，出现不同数字的奇偶性会翻转。

我们考虑用线段树维护一个 01 串 $b$，每次遍历到右端点 $r$ 时，$b_l$ 的意义是区间 $[l,r]$ 内出现的不同数字个数是否为奇数。于是问题就转化成了对每个询问 $[l,r]$，求 $b_i(i\in [l,r])$ 的历史和，线段树需要支持的操作则是区间翻转、区间求历史和。

直接打标记非常不好维护，考虑直接无脑使用线段树维护矩阵。设一段区间 $[l,r]$ 内，$\sum_{i=l}^r b_i=x$，历史和为 $h$，当前时间（即遍历到的右端点 $r$）为 $t$，$y=h-tx$（使用这个值的原因是随着 $t$ 的增大，如果区间没有被翻转，$y$ 会维持不变），长度 $len=r-l+1$。

在线段树每个节点上维护一个矩阵：

$$\begin{bmatrix} x \\ y\\ len\end{bmatrix}$$

将这段区间进行翻转，相当于 $x\gets len-x,y\gets h+(len-x)-(t+1)(len-x)$。

$$\begin{bmatrix} -1 & 0 & 1 \\ 2t & 1 & -t\\ 0 & 0 & 1\end{bmatrix} \begin{bmatrix} x \\ y\\ len\end{bmatrix}=\begin{bmatrix} len-x \\ y+2tx-t\cdot len\\ len\end{bmatrix}$$

注意这里的 $t$ 是操作前的 $t$（即 $r-1$）。

这样一来，我们每次翻转区间时打标记，给区间乘上左边的矩阵，查询时返回 $x+ty$ 即可。

时间复杂度 $\mathcal{O}(n\log n+q\log q)$，带一个矩阵乘法的 $3^2$ 常数。

## 代码

这题比较卡空间，矩阵需要用 vector 或者模板类实现才不会 MLE。我这里使用了模板类，缺点是模板类没办法使用变量作为模板参数，不过这题因为矩阵大小都是定值所以不受影响。

```cpp
constexpr int N = 5e5+5;

template<int X,int Y>
struct mat{
	ll a[X][Y];
	mat(){}
	mat(int val){
		for(int y=0;y<Y;y++){
			for(int x=0;x<X;x++)	a[x][y] = val;
		}
	}
	mat(vector<vector<ll>> _a){
		for(int y=0;y<Y;y++){
			for(int x=0;x<X;x++)	a[x][y] = _a[x][y];
		}
	}
	template<int _X,int _Y>
	inline bool operator ==(const mat<_X,_Y> &m)const{
		if(X!=_X || Y!=_Y)	return 0;
		for(int y=0;y<Y;y++){
			for(int x=0;x<X;x++)	if(a[x][y]!=m.a[x][y])	return 0;
		}
		return 1;
	}
	template<int _X,int _Y>
	inline bool operator !=(const mat<_X,_Y> &m)const{return !(*this==m);}
	template<int _X,int _Y>
	inline mat<_X,Y> operator *(const mat<_X,_Y> &m)const{
		mat<_X,Y> res;
		for(int y=0;y<Y;y++){
			for(int x=0;x<_X;x++){
				res.a[x][y] = 0;
				for(int i=0;i<X;i++)	res.a[x][y]+=m.a[x][i]*a[i][y];
			}
		}
		return res;
	}
	inline mat<X,Y> operator +(const mat<X,Y> &m)const{
		mat<X,Y> res;
		for(int y=0;y<Y;y++){
			for(int x=0;x<X;x++)	res.a[x][y] = a[x][y]+m.a[x][y];
		}
		return res;
	}
	template<int x,int y>
	inline ll get(){return a[x-1][y-1];}
	template<int x,int y>
	inline void upd(ll v){a[x-1][y-1] = v;}
};

const mat<3,3> de = mat<3,3>({{1,0,0},{0,1,0},{0,0,1}});

int n,a[N];

struct node{
	mat<1,3> v;
	mat<3,3> t;
};

struct SGT{
	node tr[N<<2];
	inline void up(int p){tr[p].v = tr[p<<1].v+tr[p<<1|1].v;}
	inline void down(int p){
		if(tr[p].t!=de){
			tr[p<<1].t = tr[p].t*tr[p<<1].t,tr[p<<1|1].t = tr[p].t*tr[p<<1|1].t;
			tr[p<<1].v = tr[p].t*tr[p<<1].v,tr[p<<1|1].v = tr[p].t*tr[p<<1|1].v;
			tr[p].t = de;
		}
	}
	void build(int l,int r,int p){
		tr[p].t = de;
		if(l==r)	tr[p].v = mat<1,3>({{0,0,1}});
		else{
			int mid = (l+r)>>1;
			build(l,mid,p<<1),build(mid+1,r,p<<1|1);
			up(p);
		}
	}
	void mul(int l,int r,int nl,int nr,int p,mat<3,3> v){
		if(nl^nr)	down(p);
		if(nl>=l && nr<=r){
			tr[p].v = v*tr[p].v;
			if(nl^nr)	tr[p].t = v*tr[p].t;
		}
		else{
			int mid = (nl+nr)>>1;
			if(mid>=l)	mul(l,r,nl,mid,p<<1,v);
			if(mid+1<=r)	mul(l,r,mid+1,nr,p<<1|1,v);
			up(p);
		}
	}
	ll query(int l,int r,int nl,int nr,int p,int t){
		if(nl^nr)	down(p);
		if(nl>=l && nr<=r)	return tr[p].v.get<1,1>()*t+tr[p].v.get<1,2>();
		else{
			int mid = (nl+nr)>>1;
			ll res = 0;
			if(mid>=l)	res+=query(l,r,nl,mid,p<<1,t);
			if(mid+1<=r)	res+=query(l,r,mid+1,nr,p<<1|1,t);
			return res;	
		}
	}
}sgt;

struct Query{
	int l,r,id;
	inline bool operator <(const Query &q)const{return r<q.r;}
}Q[N];

int q,lst[N];
ll ans[N];

void solve(){
    read(n);
    for(int i=1;i<=n;i++)	read(a[i]);
    read(q);
	for(int i=1;i<=q;i++)	read(Q[i].l,Q[i].r),Q[i].id = i;
	sort(Q+1,Q+1+q);
	int p = 1;
	sgt.build(1,n,1);
	for(int r=1;r<=n;r++){
		mat<3,3> d = mat<3,3>({{-1,2*(r-1),0},{0,1,0},{1,-(r-1),1}});
		sgt.mul(lst[a[r]]+1,r,1,n,1,d);
		lst[a[r]] = r;
		while(p<=q && Q[p].r==r){
			ans[Q[p].id] = sgt.query(Q[p].l,r,1,n,1,r);
			p++;
		}
	}
	for(int i=1;i<=q;i++)	cout<<ans[i]<<"\n";
}
```
