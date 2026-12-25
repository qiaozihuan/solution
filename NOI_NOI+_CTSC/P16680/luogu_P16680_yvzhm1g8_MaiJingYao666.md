## $\texttt{P16680 [CSPro 27] 高维亚空间超频物质变压缩技术}$  
题面简要翻译就是 [玩具装箱](https://www.luogu.com.cn/problem/P3195)，但是决策点二维偏序。  

推式子的部分就不管了，和上面那道基本一模一样，就是 
$$
dp_i=\min_{0\le j <i} dp_j+(V_i-V_j-L)^2,V_i=\sum_{j=1}^i v_j
$$
即
$$
dp_j+(V_j-L)^2=(2\times V_i)(V_j)+\cdots
$$
反正先忽略二维偏序，可以斜率优化。  

考虑二维偏序的部分怎么处理，有若干种做法：

一开始考虑用 cdq 处理，处理是容易的，但是如果用 $m$ 排序那么点会被打乱，凸包的 x 坐标就不单调了，感觉能搞但比较难搞，可能会到 $O(n \log^2{n})$。

或者也许有李超树做法，没有去想。

二维偏序本来就是数据结构题，发现可以用线段树来维护。具体来说，就是对于节点 $[l,r]$ 维护 $m_i\in[l,r]$ 的所有 $i$ 的点的凸包，发现这样插入时在每一层中 x 坐标仍然是单调的，插入是单点插入，查询时对每一个区间都分别找出最大就可以了，斜率是单调的。  

分析一下，单次插入 $\log{n}$ 层，每层均摊 $O(1)$，查询 $\log{n}$ 层，每层均摊 $O(1)$，总时间复杂度就是 $O(n\log n)$。  
### AC 代码  
你可能会需要 `__int128`。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 LL;
const int N=1e5+50;
int n,x,m[N];
LL L,v[N],dp[N],W[N];
struct tree{
	vector<int> q;
	int head,tail;
}t[N<<2];
void build(int p,int l,int r){
	t[p].q.emplace_back(0);
	t[p].head=t[p].tail=0;
	if(l==r) return;
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
inline long double check(int x,int y){
	return (long double)(W[y]-W[x])/(long double)(v[y]-v[x]);
}
void insert(int p,int l,int r,int x,int id){
	while(t[p].head<t[p].tail){
		if(check(t[p].q[t[p].tail-1],t[p].q[t[p].tail])>=check(t[p].q[t[p].tail-1],id)) t[p].tail--;
		else break;
	}
	t[p].tail++;
	if(t[p].q.size()>t[p].tail) t[p].q[t[p].tail]=id;
	else t[p].q.emplace_back(id);
	if(l==r) return;
	int mid=l+r>>1;
	if(x<=mid) insert(p<<1,l,mid,x,id);
	else insert(p<<1|1,mid+1,r,x,id);
}
LL query(int p,int l,int r,int R,int id){
	while(t[p].head<t[p].tail){
		if(check(t[p].q[t[p].head],t[p].q[t[p].head+1])>2*v[id]) break;
		t[p].head++;
	}
	if(r<=R){
		int pos=t[p].q[t[p].head];
		return dp[pos]+(v[id]-v[pos]-L)*(v[id]-v[pos]-L);
	}
	int mid=l+r>>1;
	LL res=query(p<<1,l,mid,R,id);
	if(R>mid) res=min(res,query(p<<1|1,mid+1,r,R,id));
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>x;
	L=x;
	for(int i=1;i<=n;i++){
		cin>>x;
		v[i]=v[i-1]+x;
	}
	for(int i=1;i<=n;i++) cin>>m[i];
	W[0]=L*L;
	build(1,1,n);
	for(int i=1;i<=n;i++){
		if(m[i]==1) dp[i]=(v[i]-L)*(v[i]-L);
		else dp[i]=query(1,1,n,m[i]-1,i);
		W[i]=dp[i]+(v[i]+L)*(v[i]+L);
		insert(1,1,n,m[i],i);
	}
	cout<<(ll)dp[n];
}
```
