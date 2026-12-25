## 1.25Pts

暴力判断两个区间是否符合条件即可。

```c++
for(int i=1,res;i<=n;i++){
    res=0;
    for(int j=1;j<=n;j++){
        if(i==j)continue;
        if(cal(i,j)>=a[i].k)res++;
    }
    write(res),Nxt;
}	
```

## 2.55Pts

我们考虑当所有 $k$ 相等的时候怎么做。

我们知道求交集之长就是最小的右端点减去最大的左端点，因此我们考虑当 $(i,j)$ 为一对合法区间时，必然满足：$\min(r_i,r_j)-\max(l_i,l_j)\ge k$。

所以我们可以得到四条不等式：
$$
r_i-l_i\ge k\\
r_i-l_j\ge k\\
r_j-l_i\ge k\\
r_j-l_j\ge k\\
$$
而又因为所有的 $r_i-l_i \ge k$，所以我们可以认为第一条不等式和第四条不等式一定成立，那么我们只需要考虑二，三两条不等式即可。

我们对两条不等式做一次移项：
$$
r_i-k\ge l_j\\
l_i+k\le r_j
$$
也就说，我们建立一个虚点 $x_i=(r_i-k,l_i+k)$，我们只需要找到有多少个区间满足 $l_j$ 大于 $x_i$ 的左端点，$r_j$ 小于 $x_i$ 的左端点，就是 $i$ 这个区间的答案。

这很显然是一个二维数点问题，使用树状数组解决即可。

不过注意最后答案要减一，因为 $(i,i)$ 也会被记为一对合法区间，其实上是不合法的。

```c++
namespace Pts30{
	const int M=4e5+5;
	int totl,tot;
	int l[N],r[N],k[N],ans[N],tmpl[M];
	struct Node{
		int l,r,id,tp;
		bool operator <(const Node &a)const{
			if(r!=a.r)return r<a.r;
			return id<a.id;
		}
		bool operator >(const Node &a)const{
			if(r!=a.r)return r>a.r;
			return id<a.id;
		}
	}q[M];
	struct Bitnary_tree{
		int a[M];
		inline int lowbit(int x){
			return x&-x;
		}
		void add(int x,int v){
			for(int i=x;i<=totl;i+=lowbit(i))a[i]+=v;
		}
		int query(int x){
			int res=0;
			for(int i=x;i;i-=lowbit(i))res+=a[i];
			return res;
		}
		int query(int l,int r){
			return query(r)-query(l-1);
		}
	}bit;
	void main(){
		for(int i=1;i<=n;i++){
			read(l[i]),read(r[i]),read(k[i]);
			q[++tot]={l[i],r[i],0,0};
			q[++tot]={r[i]-k[i],l[i]+k[i],i,1};
		}
		sort(q+1,q+tot+1,greater<Node>());
		for(int i=1;i<=tot;i++)tmpl[i]=q[i].l;
		sort(tmpl+1,tmpl+tot+1);
		totl=unique(tmpl+1,tmpl+tot+1)-tmpl-1;
		for(int i=1;i<=tot;i++)q[i].l=lower_bound(tmpl+1,tmpl+totl+1,q[i].l)-tmpl;
		for(int i=1;i<=tot;i++){
			if(!q[i].id)bit.add(q[i].l,1);
			else ans[q[i].id]+=bit.query(q[i].l);
		}
		for(int i=1;i<=n;i++)write(ans[i]-1),Nxt;	
	}
}
```

## 3.100Pts

这个时候我们上面说到的四条不等式中：
$$
r_i-l_i\ge k\\
r_i-l_j\ge k\\
r_j-l_i\ge k\\
r_j-l_j\ge k\\
$$
第一条仍然恒成立，但是第四条变成了不一定成立的条件，怎么办呢？

我们考虑将这个问题转换成三维偏序问题，假设点 $x=(l_i,r_i,k_i)$，很显然，当我们将所有点按 $k$ 从大到小排序之后，第四条不等式又变成了恒成立的条件，所以我们就可以使用 CDQ 分治解决这个三维偏序问题。

建议先写：[三维偏序模板](https://www.luogu.com.cn/problem/P3810)。

我们就可以写出正解代码了。

```c++
#include<bits/stdc++.h>
#define Nxt puts("")
#define Spa putchar(32)
namespace FastIO{
	inline void read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		a*=f;
		return ;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		int a[20];
		a[0]=0;
		do{
		   a[++a[0]]=x%10;
		   x/=10;
		}while(x);
		for(int i=a[0];i;i--)putchar(a[i]+'0');
		return ;
	}
	inline bool tomax(int &a,int b){
		if(a<b){
			a=b;
			return true;
		}
		return false;
	}
	inline bool tomin(int &a,int b){
		if(a>b){
			a=b;
			return true;
		}
		return false;
	}
}
using namespace FastIO;
using namespace std;
const int N=2e5+5,M=4e5+5;
int n,tot,cntl;
int l[N],r[N],k[N],tmp[M],ans[N];
struct Bitnary_tree{
	int a[M],t[M],T=-1;
	inline int lowbit(int x){
		return x&-x;
	}
	void clear(){
		T++;
	}
	void add(int x,int v){
		for(int i=x;i<=cntl;i+=lowbit(i)){
			if(tomax(t[i],T))a[i]=v;
			else a[i]+=v;
		}
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))
			if(t[i]==T)
				res+=a[i];
		return res;
	}
	int query(int l,int r){
		return query(r)-query(l-1);
	}
}bit;
struct Node{
	int l,r,k,id;
	bool operator <(const Node &a)const{
		if(k!=a.k)return k>a.k;
		return id<a.id;
	}
	bool operator >=(const Node &a)const{
		return r>=a.r;
	}
}q[M],c[M];
void CDQ(int l,int r){
	if(l==r)return ;
	int mid=l+r>>1;
	CDQ(l,mid),CDQ(mid+1,r);
	bit.clear();
	for(int i=l,L=l,R=mid+1;i<=r;i++){
		if(R>r||(L<=mid&&q[L]>=q[R])){
			c[i]=q[L++];
			if(!c[i].id)bit.add(c[i].l,1);
		}else{
			c[i]=q[R++];
			if(c[i].id)ans[c[i].id]+=bit.query(c[i].l);
		}
	}
	for(int i=l;i<=r;i++)q[i]=c[i];
	return ;
}
signed main(){
	read(n);
	for(int i=1;i<=n;i++){
		read(l[i]),read(r[i]),read(k[i]);
		q[++tot]={l[i],r[i],r[i]-l[i],0};
		q[++tot]={r[i]-k[i],l[i]+k[i],k[i],i};
		tmp[++cntl]=l[i];
		tmp[++cntl]=r[i]-k[i];
	}
	sort(q+1,q+tot+1);
	sort(tmp+1,tmp+cntl+1);
	cntl=unique(tmp+1,tmp+cntl+1)-tmp-1;
	for(int i=1;i<=tot;i++)q[i].l=lower_bound(tmp+1,tmp+cntl+1,q[i].l)-tmp;
	CDQ(1,tot); 	
	for(int i=1;i<=n;i++)write(ans[i]-1),Nxt;
}
```
