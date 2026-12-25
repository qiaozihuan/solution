线段树历史和 + 扫描线。

先离线下来，再扫过去，现在扫到了 $r$。维护一个序列，$b_l$ 表示以 $l$ 为左端点，区间 $[l,r]$ 是否可行。

考虑加入一个新数的影响。

设 $las_x$ 为 $x$ 上一次出现的位置。当加加入一个新数时，显然会对 $[las_{a_i}+1,i]$ 这一段区间的奇偶性会发生变化，其实就是区间异或 $1$。

因为为 $b$ 只有 $01$，所以异或等价于交换 $01$ 数量。

不难发现，答案就是区间 $1$ 的历史出现次数。

向量：

$$\begin{bmatrix}a\\b\\h\end{bmatrix}$$

$a$ 是 $1$ 的出现次数，$b$ 是 $0$ 的出现次数，$h$ 是 $1$ 的历史出现次数。

我们希望：

$$T\begin{bmatrix}a\\b\\h\end{bmatrix}=
\begin{bmatrix}b\\a\\h\end{bmatrix}
$$

不难发现：

$$T=
\begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix}
$$

我们希望：

$$T\begin{bmatrix}a\\b\\h\end{bmatrix}=
\begin{bmatrix}a\\b\\h+a\end{bmatrix}
$$

不难发现：

$$T=
\begin{bmatrix}1&0&0\\0&1&0\\1&0&1\end{bmatrix}
$$

不化简已能通过此题，但无法通过加强版，化简比较麻烦。

可以先写成这样：

```cpp
mat operator * (const mat &o){
		mat res;
		res.x11=x11*o.x11+x12*o.x21+x13*o.x31;
		res.x12=x11*o.x12+x12*o.x22+x13*o.x32;
		res.x13=x11*o.x13+x12*o.x23+x13*o.x33;
		
		res.x21=x21*o.x11+x22*o.x21+x23*o.x31;
		res.x22=x21*o.x12+x22*o.x22+x23*o.x32;
		res.x23=x21*o.x13+x22*o.x23+x23*o.x33;
		
		res.x31=x31*o.x11+x32*o.x21+x33*o.x31;
		res.x32=x31*o.x12+x32*o.x22+x33*o.x32;
		res.x33=x31*o.x13+x32*o.x23+x33*o.x33;
		return res;
	}
```

然后找常量化简。

```cpp
#include<bits/stdc++.h>
#define N 1000005
#define rd read()
#define int long long
using namespace std;
int n,m,p[N],a[N],ans[N],t,l,r,op,las[N];
vector<pair<int,int> >q[N]; 
stack<int>s;
inline int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-')
			f=-1;
		ch=getchar();
	}
	while(ch>='0' && ch<='9')
		x=x*10+ch-'0',ch=getchar();
	return x*f;
}
struct ver{
	int x11,x21,x31;
	ver operator + (const ver &o){return {x11+o.x11,x21+o.x21,x31+o.x31};}
}tr[N<<2];
struct mat{
	int x11,x12;
	int x21,x22;
	int x31,x32;
	mat operator * (const mat &o){
		mat res;
		res.x11=x11*o.x11+x12*o.x21;
		res.x12=x11*o.x12+x12*o.x22;
		
		res.x21=x21*o.x11+x22*o.x21;
		res.x22=x21*o.x12+x22*o.x22;
		
		res.x31=x31*o.x11+x32*o.x21+o.x31;
		res.x32=x31*o.x12+x32*o.x22+o.x32;
		return res;
	}
	ver operator * (const ver &o){return {x11*o.x11+x12*o.x21,x21*o.x11+x22*o.x21,x31*o.x11+x32*o.x21+o.x31};}
}tag[N<<2];
inline void pushup(int k){tr[k]=tr[k<<1]+tr[k<<1|1];}
inline void build(int k,int l,int r){
	tag[k]={1,0,0,1,0,0};
	if(l==r){return tr[k].x21=1,void();}
	int mid=l+r>>1;
	build(k<<1,l,mid);build(k<<1|1,mid+1,r);
	pushup(k);
}
inline void add(int k,mat v){
	tag[k]=v*tag[k];
	tr[k]=v*tr[k];
}
inline void pushdown(int k){
	add(k<<1,tag[k]);
	add(k<<1|1,tag[k]);
	tag[k]={1,0,0,1,0,0};
}
inline void modify(int k,int l,int r,int x,int y,mat v){
	if(x<=l&&r<=y){return add(k,v),void();}
	int mid=l+r>>1;
	pushdown(k);
	if(x<=mid) modify(k<<1,l,mid,x,y,v);
	if(y>mid) modify(k<<1|1,mid+1,r,x,y,v);
	pushup(k);
}
inline ver query(int k,int l,int r,int x,int y){
	if(x<=l&&r<=y){return tr[k];}
	int mid=l+r>>1;
	ver res={0,0,0};
	pushdown(k);
	if(x<=mid) res=res+query(k<<1,l,mid,x,y);
	if(y>mid) res=res+query(k<<1|1,mid+1,r,x,y);
	return res;
}
signed main(){
	n=rd;
	build(1,1,n);
	for(int i=1;i<=n;i++) a[i]=rd;
	m=rd;
	for(int i=1;i<=m;i++) l=rd,r=rd,q[r].push_back({i,l});
	for(int i=1;i<=n;i++){
		modify(1,1,n,las[a[i]]+1,i,{0,1,1,0,0,0});modify(1,1,n,1,n,{1,0,0,1,1,0});
		las[a[i]]=i;
		for(auto [id,l]:q[i]) ans[id]=query(1,1,n,l,i).x31;
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}	
```
