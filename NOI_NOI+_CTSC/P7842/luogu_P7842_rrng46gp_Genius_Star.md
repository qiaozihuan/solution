~~神题，先膜拜……~~

### 思路：

~~是不是只有我每个分段的代码都打了一次……~~

先说一下概念：

- 若 $A$ 是 $B$ 的子集，则 $A \subseteq B$。

- 若 $B$ 是 $A$ 的超集，则 $A \subseteq B$。

首先发现 $\sum\limits_{k=1}^{sum_i} b_{a_i,k}$ 是一个固定的值，将第 $i$ 个成就的难度和记为 $t_i$。

然后因为对于每一个成就需要**恰好**完成这些关卡，即多完成一个或者少完成一个都不行，则只要成就 $i$ 要完成的关卡是成就 $j$ 要完成的关卡的子集且 $t_i + w \ge w_k$，那么就可以从成就 $i$ 跳到成就 $j$；则现在定义成就 $i$ 要完成的关卡的二进制形式为 $s_i$。

那么考虑动态规划算法，定义 $dp_i$ 表示完成第 $i$ 个成就得到的最大分数；初始 $dp_i=v_i$，状态转移方程为：

$$dp_i=\max\limits_{j=1}^{i-1} [t_j+w \ge t_i] [s_j \subseteq s_i] dp_j+v_i$$

算上枚举子集的 $2^N$，则时间复杂度为 $O(M^2 2^N)$，获得了 20pts。

[20pts 代码。](https://www.luogu.com.cn/paste/i0d10z34)

这是一个偏序最大值问题，考虑 cdq 分治，当 $j$ 可以被 $i$ 转移的条件为：

$$\begin{cases} j <i \\ t_j + w \ge t_i \\ s_j \subseteq s_i\end{cases}$$

设分治的区间为 $[l,mid]$ 和 $[mid+1,r]$，要求左区间对右区间的贡献，则需要按照 $t$ 从大到小排序，然后进行走指针。

现在主要是看如果计算子集的贡献，先考虑将符合条件的左区间的 $dp_j$ 加入集合 $s_j$ 中，然后查询的时候，可以枚举 $s_i$ 的子集，求每个子集集合答案的最大值。

时间复杂度为 $O(2^N M \log M)$。

[60pts 代码。](https://www.luogu.com.cn/paste/z497xr32)

现在时间瓶颈就在找子集上，考虑进行优化，定义 $a_{x,y}$ 表示前 $9$ 为位为 $x$ 后 $9$ 位为 $y$ 的最大值。

则每次插入 $s_j$ 时，设前 $9$ 位为 $x_2$ 后 $9$ 位为 $y_2$，后 $9$ 位不动，枚举 $x_2$ 的超集 $i$，将 $a_{i,y_2} \to \max(a_{i,y_2},dp_j)$。

每次查询 $s_i$ 的子集最大值时，枚举 $y_2$ 的子集 $i$，答案为 $\max\limits_{i \subseteq y_2} a_{x_2,i}$。

这样为什么正确的呢？因为插入时将前 $9$ 位的超集更新了，则前 $9$ 位为 $x_2$ 的答案中肯定是 $x_2$ 的子集；对于后 $9$ 位枚举子集，记录答案即可。

时间复杂度为 $O(2^{\frac{N}{2}} M \log M)$。

**注意因为是动态规划优化，要按中序遍历分治。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll M=100100,N=513;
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
ll n,m,w,l,x,ans;
ll a[M];
struct Node{
	ll id;
	ll v,s,t;
	ll ans;
	bool operator<(const Node&rhs)const{
		if(t!=rhs.t)
		  return t>rhs.t;
		return id<rhs.id;
	}
}A[M];
class Tree{
public:
	ll a[N][N];
	void add(ll x,ll y){
		ll X=x>>9,Y=x&511;
		if(n<=9){
			a[0][Y]=max(a[0][Y],y);
			return;
		}
		for(int i=X;;i=(i+1)|X){
			a[i][Y]=max(a[i][Y],y);
			if(i==511)
			  break;
		}
	}
	ll qurey(ll x){
		ll X=x>>9,Y=x&511,ans=0;
		for(int i=Y;;i=(i-1)&Y){
			ans=max(ans,a[X][i]);
			if(!i)
			  break;
		}
		return ans;
	}
	void clear(ll x){
		ll X=x>>9,Y=x&511;
		if(n<=9){
			a[0][Y]=0;
			return;
		}
		for(int i=X;i<512;i=(i+1)|X){
			a[i][Y]=0;
			if(i==511)
			  break;
		}
	}
}T;
bool cmp(const Node&a,const Node&b){
	return a.id<b.id;
}
void cdq(ll l,ll r){
	if(l==r)
	  return ;
	ll mid=(l+r)>>1;
	cdq(l,mid);
	sort(A+l,A+mid+1);
	sort(A+mid+1,A+r+1);
	int i=l,j=mid+1; 
	for(;j<=r;j++){
		while(i<=mid&&A[i].t+w>=A[j].t){
			T.add(A[i].s,A[i].ans);
			i++;
		}
		A[j].ans=max(A[j].ans,T.qurey(A[j].s)+A[j].v);
	}
	for(int j=l;j<i;j++)
	  T.clear(A[j].s);
	sort(A+l,A+r+1,cmp);
	cdq(mid+1,r);
}
int main(){
	n=read(),m=read(),w=read();
	for(int i=1;i<=n;i++)
	  a[i]=read();
	for(int i=1;i<=m;i++){
		A[i].v=read();
		l=read();
		for(int j=1;j<=l;j++){
			x=read();
			A[i].s|=1ll<<(x-1);
			A[i].t+=a[x];
		}
		A[i].id=i;
		A[i].ans=A[i].v;
	}
	cdq(1,m);
	for(int i=1;i<=m;i++)
	  ans=max(ans,A[i].ans);
	write(ans);
	return 0;
}
```
