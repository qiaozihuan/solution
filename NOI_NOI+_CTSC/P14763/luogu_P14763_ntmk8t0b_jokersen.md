枚举 $k$，前后缀是相似的问题，可以转化为给出 $T,a,b$，$x\in [0,T]$，求这个函数的最小值：

$$f(x)=\sum_{i=1}^k\max(xa_i,(T-x)b_i)$$

把 $\max$ 拆掉：

$$f(x)=\sum_{i=1,xa_i\ge(T-x)b_i}^k+\sum_{i=1,xa_i<(T-x)b_i}^k(T-x)b_i$$

转化限制条件：

$$
xa_i\ge(T-x)b_i\\
\Leftrightarrow xa_i\ge Tb_i-xb_i\\
\Leftrightarrow x(a_i+b_i)\ge Tb_i\\
\Leftrightarrow x\ge\dfrac{Tb_i}{a_i+b_i}
$$

设 $c_i=\dfrac{Tb_i}{a_i+b_i}$：

$$f(x)=\sum_{i=1,x\ge c_i}^kxa_i+\sum_{i=1,x<c_i}^k(T-x)b_i$$

将 $c_i$ 作为下标，$a_i,b_i$ 分别作为值维护前后缀和，这样可以快速求出 $f(x)$。

由于改变 $k$ 的时候要修改，考虑使用树状数组维护：

```cpp
class Fenwick{
	#define lb(i) ((i)&-(i))
	private:db tr[N],sum;
	public:
		void upd(int p,db v){
			for(sum+=v;p<=n;p+=lb(p)) tr[p]+=v;
		}
		db q1(int p){
			db res=0;
			for(;p;p-=lb(p)) res+=tr[p];
			return res;
		}
		db q2(int p){return sum-q1(p);}
	#undef lb
}A[2],B[2];
db f(db x,bool op){
	int pos=upper_bound(c+1,c+n+1,x)-c-1;
	return A[op].q1(pos)*x+B[op].q2(pos)*(T-x);
}
```

记代码中的 `A[op].q1(pos)`$=A$，`B[op].q2(pos)`$=B$。

那么有 $f(x)=Ax+B(T-x)=(A-B)x+BT$。

发现在 $A,B$ 不变的一段内是一个一次函数。

并且由于 $A$ 是前缀和，$B$ 是后缀和；所以 $A$ 随 $x$ 增大单调不降，$B$ 随 $x$ 增大单调不升。

即每一个 $A,B$ 不变的段都是一次函数，且随段的位置往右斜率单调递增。

这实际上就是一个单峰函数，于是可以三分求最值：

```cpp
db solve(bool op){
	for(db L=0,R=T;;){
		db mid=(L+R)/2;
		db x=f(mid-eps,op);
		db y=f(mid+eps,op);
		if(R-L<eps) return x;
		if(x>y) L=mid;else R=mid;
	}
}
```

:::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
using db=double;
const db eps=1e-6;
int n;
db T,a[N],b[N],c[N],p[N];
class Fenwick{
	#define lb(i) ((i)&-(i))
	private:db tr[N],sum;
	public:
		void upd(int p,db v){
			for(sum+=v;p<=n;p+=lb(p)) tr[p]+=v;
		}
		db q1(int p){
			db res=0;
			for(;p;p-=lb(p)) res+=tr[p];
			return res;
		}
		db q2(int p){return sum-q1(p);}
	#undef lb
}A[2],B[2];
db f(db x,bool op){
	int pos=upper_bound(c+1,c+n+1,x)-c-1;
	return A[op].q1(pos)*x+B[op].q2(pos)*(T-x);
}
db solve(bool op){
	for(db L=0,R=T;;){
		db mid=(L+R)/2;
		db x=f(mid-eps,op);
		db y=f(mid+eps,op);
		if(R-L<eps) return x;
		if(x>y) L=mid;else R=mid;
	}
}
int main(){
	scanf("%d%lf",&n,&T);
	for(int i=1;i<=n;i++)
		scanf("%lf%lf",a+i,b+i),
		c[i]=p[i]=T*b[i]/(a[i]+b[i]);
	sort(c+1,c+n+1);
	for(int i=1;i<=n;i++){
		int pos=lower_bound(c+1,c+n+1,p[i])-c;
		A[1].upd(pos,a[i]),B[1].upd(pos,b[i]);
	}
	db ans=solve(1);
	for(int i=1;i<=n;i++){
		int pos=lower_bound(c+1,c+n+1,p[i])-c;
		A[0].upd(pos,a[i]),B[0].upd(pos,b[i]);
		A[1].upd(pos,-a[i]),B[1].upd(pos,-b[i]);
		ans=min(ans,solve(0)+solve(1));
	}
	printf("%.2f",ans);
	return 0;
}
```
:::
