# [P11197](https://www.luogu.com.cn/problem/P11197)

思路：思路太牛了，[参考文献](https://www.cnblogs.com/YunQianQwQ/p/16364951.html)。首先手摸样例发现 $T$ 那条限制没用。

1. 当 $T_{i}<T_{j}$ 时，$a_{i}<a_{j}\wedge b_{i}<b_{j}\wedge c_{i}<c_{j}$
2. 当 $T_{i}<T_{j}$ 时，$a_{i}>a_{j}\wedge b_{i}>b_{j}\wedge c_{i}>c_{j}$ 等价于 $T_{i}>T_{j}$，$a_{i}<a_{j}\wedge b_{i}<b_{j}\wedge c_{i}<c_{j}$

所以我们只需要求上面那个三维偏序即可。观察这个式子，$\left | S_{1}\cap S_{2} \right |+\left | S_{2}\cap S_{3} \right |+\left | S_{1}\cap S_{3} \right |$。我们分类讨论一下：

1. 对于三维偏序的我们算了三次。
2. 对于二维偏序的我们算了一次。
3. 对于一维偏序的我们没算。
4. 对于没有偏序关系的我们没算。

对于 $1,4$ 来说他们的数量是相等的，因为交换一下 $i,j$，就可以得到另一对关系，$2,3$ 同理。所以我们要求的 $\left | S_{1}\cap S_{2}\cap S_{3} \right |$ 就等于 $\frac{\left | S_{1}\cap S_{2} \right |+\left | S_{2}\cap S_{3} \right |+\left | S_{1}\cap S_{3} \right |-\frac{n\times (n-1)}{2}}{2}$。于是做三次二维偏序就行了。时间复杂度 $\mathcal{O}(n\log n)$。

### code

```cpp
int n;
int a[N],b[N],c[N];
int d[N];
struct fenwick{
	int t[N];
	inline void clear(){
		fill0(t);
	}
	inline void add(int x,int v){
		for(;x<=n;x+=lowbit(x)) t[x]+=v;
	}
	inline int query(int x){
		int res=0;
		for(;x;x-=lowbit(x)) res+=t[x];
		return res;
	}
}BIT;
inline ll work(int *x,int *y){
	BIT.clear();
	ll res=0;
	for(int i=1;i<=n;++i) d[x[i]]=y[i];
	for(int i=1;i<=n;++i) res+=BIT.query(d[i]),BIT.add(d[i],1);
	return res;
}
inline void solve(){
	read(n);
	for(int i=1,x;i<=n;++i) read(x);
	for(int i=1,x;i<=n;++i) read(x),a[x]=i;
	for(int i=1,x;i<=n;++i) read(x),b[x]=i;
	for(int i=1,x;i<=n;++i) read(x),c[x]=i;
 	ll ans=(work(a,b)+work(b,c)+work(a,c)-1ll*n*(n-1)/2)/2; 
 	write(ans); 
}
```
