## Preface

李超树好题，抢个 First Sol。

## Sol

对于式子：

$$Ans=\sum_{i=1}^k \sum_{j=1}^m \left| x_{p_{i+1}}-x_{p_{i}}-t_j \right| - \sum_{i=1}^{k+1} c_{p_i}.$$

考虑转移方程，别被上面的东西唬住（虽然也不怎么可怕），记选了第 $i$ 个的最大值为 $dp_i$，从相邻的被选点转移有：

$$dp_i=\max_{j<i}\left\{dp_j+\sum_{k=1}^m \left|x_i-x_j-t_k\right|\right\}-c_i.$$

很明显瓶颈在于绝对值这坨东东。

注意到我们并不关心 $t_k$ 的顺序，把它排序后，对于固定的 $x_i-x_j$，必然存在 $pos$ 使 $k \in \left[1，pos\right]$ 时 $x_i-x_j-t_k$ 为正，$k \in \left[pos+1，m\right]$ 时 $x_i-x_j-t_k$ 为负，证明是容易的，因为这是个一次函数。

于是：

$$\sum_{k=1}^m\left|x_i-x_j-t_k\right|=\left(x_i-x_j\right)\times pos-\sum_{k=1}^{pos}t_k+\sum_{k=pos+1}^m t_k-(x_i-x_j)\times\left(m-pos\right)$$

又因为这是一次函数，所以**随着 $x_i-x_j$ 单调变化，$pos$ 也是单调变化的**。

于是 $pos$ 可以直接二分找到。

我们可以维护一种特殊的李超树（以 $x$ 为范围，所以要离散化），本质框架还是和普通李超树一样的，比如插入时：

::::info[insert 函数]
```cpp
void insert(int x,int l,int r,int id){
	if(!seg[x]){
		seg[x]=id;
		return ;
	}
	int mid=(l+r)/2;
	if(val(id,mid)>val(seg[x],mid))swap(seg[x],id);
	if(l==r)return ;
	if(val(id,l)>val(seg[x],l))insert(x<<1,l,mid,id);
	if(val(id,r)>val(seg[x],r))insert(x<<1|1,mid+1,r,id);
}
```
::::

我们没有显式地插入线段，但是我们知道了上面那个函数的单调性，$seg_x$ 存使区间中值  $dp_j+\sum_{k=1}^m\left|x_{id_{mid}}-x_j-t_k\right|$ 最大的 $j$，这样我们只需要把 val 函数（求当前位置的值）改成上面那个式子：

::::info[val 函数]
```cpp
ll val(int id,int x){
	ll v=lx[x]-lx[X[id]];//离散化要换回去
	int pos=upper_bound(T+1,T+1+m,v)-T-1;
	return dp[id]+(v*pos-sumT[pos])+((sumT[m]-sumT[pos])-v*(m-pos));
}
```
::::

就可以维护了。

但是，虽然好像关于 $x_i$ 的类线段单调性很显然，但不同的 $x_i$ 下 $pos$ 可能不同，斜率似乎也在变化，下面证明决策的正确性（也就是仍然满足李超树**单交叉**性质）：

设两个不同的候选决策点为 $i$ 和 $j$（对应坐标 $x_i$ 和 $x_j$），它们对应的函数为：

$$val_i(x) = dp_i + \sum_{k=1}^m |x - x_i - t_k|$$

$$val_j(x) = dp_j + \sum_{k=1}^m |x - x_j - t_k|$$

作差：

$$
h(x)=val_i(x)-val_j(x)=(dp_i-dp_j)+\sum_{k=1}^m \left(|x-(x_i+t_k)|-|x -(x_j+t_k)|\right)
$$

观察里面的每一项：$g_k(x)=|x-A_k|-|x-B_k|$。

其中 $A_k=x_i+t_k$，$B_k=x_j+t_k$。不妨令 $x_i>x_j$，那么 $A_k>B_k$。

- $x \le B_k$ 时，$g_k(x)=(A_k-x)-(B_k-x)=A_k-B_k$（常数）。
- 当 $B_k \le x \le A_k$ 时，$g_k(x)=(A_k-x)-(x-B_k)=A_k+B_k-2x$（斜率为 $-2$ 的下降直线）。
- 当 $x \geq A_k$ 时，$g_k(x)=(x-A_k)-(x-B_k)=B_k-A_k$（常数）。

每一个 $g_k(x)$ 都单调不增，$h(x)$ 也**单调不增**（加上常数 $dp_i - dp_j$ 后依然单调）。

$h(x)$ 是单调，那么 $h(x) = 0$ 的根**最多只有一个**。

所以李超树维护这个东西很正确嘛！

代码是好写的，难点就是为啥李超树可以维护。

::::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
#define ull unsigned long long
using namespace std;
const ll inf=2e18;
const int md=1e9+7;
const double eps=1e-12;
int n,s,m,t=0,N;
ll dp[300005],X[300005],C[300005],T[300005],sumT[300005];
ll lx[300005];
int seg[1200005];
ll val(int id,int x){
	ll v=lx[x]-lx[X[id]];
	int pos=upper_bound(T+1,T+1+m,v)-T-1;
	return dp[id]+(v*pos-sumT[pos])+((sumT[m]-sumT[pos])-v*(m-pos));
}
void change(int x,int l,int r,int id){
	if(!seg[x]){
		seg[x]=id;
		return ;
	}
	int mid=(l+r)/2;
	if(val(id,mid)>val(seg[x],mid))swap(seg[x],id);
	if(l==r)return ;
	if(val(id,l)>val(seg[x],l))change(x<<1,l,mid,id);
	if(val(id,r)>val(seg[x],r))change(x<<1|1,mid+1,r,id);
}
ll fd(int x,int l,int r,int pos){
	ll res=-inf;
	if(seg[x])res=val(seg[x],pos);
	if(l==r)return res;
	int mid=(l+r)/2;
	if(pos<=mid)res=max(res,fd(x<<1,l,mid,pos));
	else res=max(res,fd(x<<1|1,mid+1,r,pos));
	return res;
}
void work(){
	//dp[i]=max(dp[j]+sum(|X[i]-X[j]-T[?]|))-C[i]
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>X[i],lx[i]=X[i];
	for(int i=1;i<=n;i++)cin>>C[i];
	for(int i=1;i<=m;i++)cin>>T[i];
	sort(T+1,T+1+m);
	for(int i=1;i<=m;i++)sumT[i]=sumT[i-1]+T[i];
	sort(lx+1,lx+1+n);
	N=unique(lx+1,lx+1+n)-lx-1;
	for(int i=1;i<=n;i++)X[i]=lower_bound(lx+1,lx+1+N,X[i])-lx;
	dp[1]=-C[1]; 
	change(1,1,N,1);
	for(int i=2;i<=n;i++){
		dp[i]=fd(1,1,N,X[i])-C[i];
		change(1,1,N,i);
	}
	cout<<dp[n];
}
int main(){
	//freopen("ansin.in","r",stdin);
	//freopen("ansout.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	work();
	return 0;
}
```
::::
