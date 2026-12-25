~~逛了一圈，发现唯一一篇二维偏序的题解的代码写的一坨 XX，于是来补一篇题解。~~

### 题意：

有 $n$ 个点，你需要选一个点 $x$，使得该点到其他点的最远距离与最近距离的差最小。

### 思路：

因为值域很大，所以首先先**离散化**。

题目明显是让我们求：

$$\min\limits_{i=1}^n (\max\limits_{j=1}^n([j \ne i] |x_i-x_j|+|y_i-y_j|) - \min\limits_{j=1}^n([j \ne i] |x_i-x_j|+|y_i-y_j|))$$

那么定义 $i$ 号点的贡献为：

$$a_i=(\max\limits_{j=1}^n([j \ne i] |x_i-x_j|+|y_i-y_j|) - \min\limits_{j=1}^n([j \ne i] |x_i-x_j|+|y_i-y_j|)$$

先考虑在 $i$ 点左下方的点，即要满足 $x_i \ge x_j$ 和 $y_i \ge y_j$，则两者曼哈顿距离为：

$$x_i-x_j+y_i-y_j=(x_i+y_i)-(x_j+y_j)$$

如果求偏序最小值要使得 $x_j+y_j$ 最大，求偏序最大值要使得 $x_j+y_j$ 最小；那么考虑将 $x$ 轴排序，然后树状数组维护即可。

对于其它方向的点都可以通过以 $x$ 为对称轴翻或者以 $y$ 轴为对称轴翻转过去。

时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&-x
using namespace std;
typedef long long ll;
typedef double db;
const ll N=100100,INF=3e9+10;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
struct Node{
	ll X,Y;
	ll x,y;
	ll id;
	bool operator<(const Node&rhs)const{
		if(x!=rhs.x)
		  return x<rhs.x;
		return y<rhs.y;
	}
}A[N],T[N];
ll n,Max,cnt,ans=INF;
ll a[N<<1],MAX[N],MIN[N];
class BIT{
public:
	ll a[N<<1];
	void init(){
		for(int i=1;i<=cnt;i++)
		  a[i]=-1;
	} 
	void add(ll x,ll v,bool f){
		for(int i=x;i<=cnt;i+=lowbit(i)){
			if(f)
			  a[i]=max(a[i],v);
			else{
				if(a[i]==-1)
				  a[i]=v;
				else
				  a[i]=min(a[i],v);
			}
		}
	}
	ll qurey(ll x,bool f){
		ll ans=0;
		if(!f)
		  ans=INF;
		for(int i=x;i;i-=lowbit(i)){
			if(f)
			  ans=max(a[i],ans);
			else{
				if(a[i]==-1)
				  continue;
				ans=min(a[i],ans);
			}
		}
		if(f&&!ans)
		  ans=-INF;
		return ans;
	}
}T1,T2;
void solve(bool x,bool y){
	cnt=0;
	for(int i=1;i<=n;i++){
		A[i]=T[i];
		if(x) 
		  A[i].X=Max-A[i].X;
		if(y) 
		  A[i].Y=Max-A[i].Y;
		a[++cnt]=A[i].X;
		a[++cnt]=A[i].Y;
	}
	sort(a+1,a+cnt+1);
	cnt=unique(a+1,a+cnt+1)-(a+1);
	T1.init(),T2.init();
	for(int i=1;i<=n;i++){
		A[i].x=lower_bound(a+1,a+cnt+1,A[i].X)-a;
		A[i].y=lower_bound(a+1,a+cnt+1,A[i].Y)-a;
	}
	sort(A+1,A+n+1);
	T1.add(A[1].y,A[1].X+A[1].Y,1);
	T2.add(A[1].y,A[1].X+A[1].Y,0);
	for(int i=2;i<=n;i++){
		MIN[A[i].id]=min(MIN[A[i].id],A[i].X+A[i].Y-T1.qurey(A[i].y,1));
		MAX[A[i].id]=max(MAX[A[i].id],A[i].X+A[i].Y-T2.qurey(A[i].y,0));
//		cerr<<T1.qurey(A[i].y,1)<<' '<<T2.qurey(A[i].y,0)<<'\n';
		T1.add(A[i].y,A[i].X+A[i].Y,1);
		T2.add(A[i].y,A[i].X+A[i].Y,0);		
	}
}
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		MAX[i]=0,MIN[i]=INF;
		A[i].X=read();
		A[i].Y=read();
		A[i].id=i;
		Max=max({Max,A[i].X,A[i].Y});
		T[i]=A[i];
	}
	solve(0,0);
	solve(0,1);
	solve(1,0);
	solve(1,1);
	for(int i=1;i<=n;i++){
		ans=min(ans,MAX[i]-MIN[i]);
//		write(MAX[i]);
//		putchar(' ');
	}
//	putchar('\n');
//	for(int i=1;i<=n;i++){
//		write(MIN[i]);
//		putchar(' ');
//	}
//	putchar('\n');
	write(ans);	
	return 0;
}
```
