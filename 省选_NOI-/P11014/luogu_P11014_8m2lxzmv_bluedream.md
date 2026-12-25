模板题。

显然 $a(\text{lcm}(i,j))+a(\gcd(i,j))=a(i)+a(j)$，可以线性筛求，我们只需要求 $m_i=\max_{j<i}\left(\dfrac{m_j}{a(w_j)+a(w_i)}\right)+k$。

令 $f_i(x)=\dfrac{m_i}{x+a(w_i)}$，这是反比例型函数，它满足任意两个不重合的此类函数的交点数量不超过 $1$ 且具有单调性，于是可以使用广义李超树维护它。

时间复杂度 $O(n\log v)$。

核心代码：
```cpp
//...
struct Func{//a/(x+b)
	db a,b;
	Func(){}
	Func(db A,db B){ a=A,b=B; }
	inline db cal(int x){
		return 1.0*a/(x+b);
	} 
}f[N];
inline int cmp(db x,db y){
	if(x-y>eps) return 1;
	if(y-x>eps) return -1;
	return 0; 
}
struct Segment_Tree{
	#define ls (rt<<1)
	#define rs (rt<<1|1)
	int ans[N<<2];
	inline int cmp(int x,int y,int p){
		if(!x||!y) return x+y;
		db f1=f[x].cal(p),f2=f[y].cal(p);
		int cm=::cmp(f1,f2);
		return cm?(cm==1?x:y):min(x,y);
	}
	inline void insert(int rt,int l,int r,int d){
		if(!ans[rt]){
			ans[rt]=d;
			return ;
		}
		int mid=l+r>>1;
		Func a=f[ans[rt]],b=f[d];
		if(cmp(ans[rt],d,mid)==d) swap(ans[rt],d);
		int fl=cmp(ans[rt],d,l),fr=cmp(ans[rt],d,r); 
		if(fl==ans[rt]&&fr==ans[rt]) return ;
		if(fl==d&&fr==d){
			ans[rt]=d;
			return ;
		}
		if(fl==d) insert(ls,l,mid,d);
		if(fr==d) insert(rs,mid+1,r,d);
	}
	inline int query(int rt,int l,int r,int p){
		int h=0;
		h=cmp(h,ans[rt],p);
		if(l==r) return h;
		int mid=l+r>>1;
		if(p<=mid) h=cmp(h,query(ls,l,mid,p),p);
		else h=cmp(h,query(rs,mid+1,r,p),p);
		return h;
	}
}T;
int main(){
//...
	f[1]=Func(m,w[1]);
	T.insert(1,1,V,1);
	s=m;
	for(int i=2;i<=n;i++){
		m=f[T.query(1,1,V,w[i])].cal(w[i])+k;
		f[i]=Func(m,w[i]);
		T.insert(1,1,V,i),s+=m;
	}
	printf("%.8Lf",s);
	flush();
}
```
