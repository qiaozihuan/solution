## 题意

在数轴上有 $n$ 个点 $-10^9<x_1<x_2<\cdots x_n<0$。现在有 $m$（保证 $m$ 是奇数）个动点，第 $i$ 个动点会从 $x_1,x_2,\cdots,x_n$ 中随机一个点作为起点，然后以 $c_i$ 每单位时间的速度向正方向移动。求从移动开始，到 $m$ 个动点的位置形成的序列的中位数恰好为 $0$ 的时间的期望，对 $10^9+7$ 取模。

$n,m\le 500$。

## 题解

题目所求的中位数，即为 $m$ 个点出发到 $0$ 点所需时间序列的中位数的期望值，这不难得到。而 $n$ 个起点 $m$ 种速度，可能的中位数值只有 $O(nm)$ 个。考虑枚举中位数是第 $i$ 个点从第 $j$ 个起点出发到 $0$ 的时间，那么限制就是剩下 $m-1$ 个点有恰好 $\frac{m-1}2$ 个点在 $i$ 之前到 $0$，剩下的都在 $i$ 之后到 $0$。由于可能有多个点同时到达 $0$，因此钦定同时到达的点编号更小的在前。

显然这 $m-1$ 个点在 $i$ 之前到达的起点数量互不干扰，设第 $p$ 个点会在 $i$ 之前到 $0$ 的起点数量为 $cnt_i$。考虑背包 dp，设 $f(x,y)$ 表示前 $x$ 中恰好有 $y$ 个点在 $i$ 之前到达 $0$ 的概率，转移分当前点是否在 $i$ 之前即可。若最开始枚举 $i,j$ 时按照中位数从小到大排序，那么 $cnt_i$ 单调不降，可以用指针移动的方式求解。现在唯一的问题是，若对于每轮枚举都重新做一遍背包，总复杂度是 $O(n^3m)$ 的，无法通过。

考虑对于每个 $i$，它的 $cnt_i$ 只会变化 $O(n)$ 次，也就是说它在总共 $O(nm)$ 轮背包中只有 $O(n)$ 种权值。考虑这是计数背包，每个物品的贡献可以被方便的删除，那不妨从所有 $cnt_i$ 都等于 $0$ 开始，在 $O(nm)$ 轮背包中每有一个 $i$ 的 $cnt_i$ 更新时，就删去 $i$ 的旧贡献、插入新贡献；对于当前枚举到的动点也类似的把它的贡献从背包中删掉，算完答案再插回去即可。

::::info[回退背包的具体 trick]

设共有 $n$ 个物品，对于状态是 $f(i,j)$ 表示前 $i$ 个物品中选择 $j$ 个（也不一定是个数，总体积等都可以）的总权值 / 总方案，且转移形如：
$$
f(i,j)=f(i-1,j)+f(i-1,j-1)w_i
$$
显然这种背包的答案和物品的插入顺序无关，所以在删掉第 $p$ 个物品的贡献时把他当作最后一个插入的物品即可。设删掉后背包的答案数组为 $g$，那么有
$$
g(j)=f(n,j)-f(n-1,j-1)w_p
$$
删掉一个物品的复杂度为 $O(n)$。

::::

每个物品最多被插删 $O(n+m)$ 次，总复杂度 $O(n^2(n+m))$，可以通过。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=505,P=1e9+7;
int n,m,a[maxn],b[maxn];
#define mk make_pair
typedef long long ll;
namespace ModOptions_Plus{
    template<typename T>T add(T x){return x;}
    template<typename T,typename...Args>T add(T x,Args...args){return(x+=add(args...))>=P?x-P:x;}
    void addto(int&x,int y){if((x+=y)>=P)x-=P;}
    template<typename T>T mul(T x){return x;}
    template<typename T,typename...Args>T mul(T x,Args...args){return 1ll*x*mul(args...)%P;}
    void multo(int&x,int y){x=1ll*x*y%P;}
    template<typename T>int qp(int x,T y){
        int res=1;for(;y;y>>=1,multo(x,x))
            if(y&1)multo(res,x);
        return res;
    }template<typename T,typename...Args>T divv(T x,Args...args){return 1ll*x*qp(mul(args...),P-2)%P;} 
    void divto(int&x,int y){x=divv(x,y);} 
    template<typename T,typename...Args>T sub(T x,Args...args){return(x=x+P-add(args...))>=P?x-P:x;}
    void subto(int&x,int y){if((x=x+P-y)>=P)x-=P;}
}using namespace ModOptions_Plus;
struct info{
	pair<int,int>frc;int i,j;
	info(int a=0,int b=0,int c=0,int d=0){frc=mk(a,b),i=c,j=d;}
	bool operator<(const info&oth)const{
		ll p=1ll*frc.first*oth.frc.second,q=1ll*oth.frc.first*frc.second;
		return p==q?(i==oth.i?j<oth.j:i<oth.i):p<q;
	}
}num[maxn*maxn],val[maxn][maxn];int cnt=0,ptr[maxn];
int g[maxn],h[maxn],k;
void add_obj(int p,int q){
	for(int j=0;j<=k;j++)h[j]=add(mul(g[j],q),j==0?0:mul(g[j-1],p));
	for(int j=0;j<=k;j++)g[j]=h[j];
}void del_obj(int p,int q){
	int iq=divv(1,q);for(int j=0;j<=k;j++)h[j]=g[j];
	g[0]=mul(iq,h[0]);for(int j=1;j<=k;j++)g[j]=mul(iq,sub(h[j],mul(g[j-1],p)));
}
int main(){
    scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=1;i<=m;i++)scanf("%d",&b[i]);
	k=m>>1;
	for(int i=1;i<=m;i++){
		ptr[i]=0;
		for(int j=1;j<=n;j++)
			num[++cnt]=val[i][j]=info(-a[j],b[i],i,j);
		sort(val[i]+1,val[i]+n+1);
	}sort(num+1,num+cnt+1),g[0]=1;
	int ans=0,coe=divv(1,n);
	for(int c=1;c<=cnt;c++){
		for(int i=1;i<=m;i++)
			for(;ptr[i]<n&&val[i][ptr[i]+1]<num[c];ptr[i]++){
				int p=divv(ptr[i],n),q=sub(1,p);
				del_obj(p,q);
				p=divv(ptr[i]+1,n),q=sub(1,p);
				add_obj(p,q);
			}
		int i=num[c].i,p=divv(ptr[i],n),q=sub(1,p);del_obj(p,q);
		addto(ans,mul(coe,divv(num[c].frc.first,num[c].frc.second),g[k]));
		add_obj(p,q);
	}printf("%d\n",ans);
	return 0;
}
```
