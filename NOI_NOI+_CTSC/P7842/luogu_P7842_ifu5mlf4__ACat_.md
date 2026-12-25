# 题目大意

有 $n$ 个关卡，每个关卡有一个难度 $b_i$，同时有 $m$ 个成就。第 $i$ 个成就需要你恰好完成 $sum_i$ 个关卡，且**刚好**分别是 $a_{i_1}, a_{i_2}, \dots, a_{i_{sum_i}}$。完成第 $i$ 个成就可以得到 $v_i$ 的分数。

上一个获得第 $i$ 个成就接下来再获得第 $j$ 个成就的条件是 $i < j$ 且 $w + \sum\limits_{k=1}^{sum_i} b_{a_{i_k}} \ge \sum\limits_{k=1}^{sum_j} b_{a_{j_k}}$，其中 $w$ 是一个给定的常数。

第一次获得成就没有任何限制。求最多能得到多少分数。

# 解题思路

为了方便描述，令 $S_i$ 为成就 $i$ 所要完成的关卡集合，$Sum_i = \sum\limits_{k=1}^{sum_i} b_{a_{i_k}}$。

则上一个获得第 $i$ 个成就接下来再获得第 $j$ 个成就的条件为：
- $i < j$
- $w + Sum_i \ge Sum_j$
- $S_i \subseteq S_j$（即 $i$ 完成的关卡，$j$ 都要完成）

很容易想到一个 **DP**：设 $dp_i$ 表示前 $i$ 个成就且最后完成了成就 $i$ 时，所能获得的最大分数。转移方程为：
$$dp_i \gets dp_j + v_i \quad (j < i,\ w + Sum_j \ge Sum_i,\ S_j \subseteq S_i)$$

显然暴力转移的时间复杂度为 $O(m^2)$，无法通过。

这个转移的实质是一个三维偏序问题（$i < j$、$w + Sum_j \ge Sum_i$、$S_j \subseteq S_i$）。前两维可以用 CDQ 分治处理，第三维（集合包含关系）需要特殊处理。

对于第三维，我们有两种暴力维护的方法：
- **方法一**：在加入成就 $j$ 时，直接枚举所有超集 $T \supseteq S_j$，维护 $g_T$ 表示集合 $T$ 对应的最大 DP 值。查询成就 $i$ 时，直接访问 $g_{S_i}$ 即可。时间复杂度：加入 $O(2^n)$，查询 $O(1)$。
- **方法二**：在加入成就 $j$ 时，仅更新 $g_{S_j}$。查询成就 $i$ 时，枚举 $S_i$ 的所有子集 $T \subseteq S_i$，取 $\max(g_T)$。时间复杂度：加入 $O(1)$，查询 $O(2^n)$。

单独使用任一种方法，总时间复杂度为 $O(2^n m \log m)$，仍然无法通过。

考虑结合两种方法，采用**折半搜索**的思想：
将 $n$ 位二进制状态分成前 $k$ 位和后 $n-k$ 位。设 $g_{i,j}$ 表示前 $k$ 位为 $i$、后 $n-k$ 位为 $j$ 的集合对应的最大 DP 值。
- **加入成就**：枚举前 $k$ 位的超集 $I \supseteq i$，更新 $g_{I,j} = \max(g_{I,j}, dp)$。时间复杂度 $O(2^{n-k})$。
- **查询成就**：枚举后 $n-k$ 位的子集 $J \subseteq j$，查询 $\max(g_{i,J})$。时间复杂度 $O(2^k)$。

取 $k = \frac{n}{2}$，则单次操作时间复杂度为 $O(2^{n/2})$，总时间复杂度为 $O(2^{n/2} m \log m)$，可以通过。
## 注意
CDQ 优化 DP，需要用中序遍历，因为在转移时，要考虑到前面的状态。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+100;
int n,m,w,ans;
int b[N],f[N];
int g[(1<<9)][(1<<9)];
struct node{
	int id,s,sum,v;
};
node a[N];
bool cmp1(node x,node y){
	if(x.sum==y.sum) return x.id<y.id;
	return x.sum>y.sum;
}
bool cmp2(node x,node y){
	return x.id<y.id;
}
void add(int S,int x){
	int s=(S>>9),t=(S&(0x1FF)),u=(0x1FF)^s;
	for(int i=u;;i=(i-1)&u){
		int v=i^s;
		g[v][t]=max(g[v][t],x);
		if(!i) break;
	}
}
void del(int S){
	int s=(S>>9),t=(S&(0x1FF)),u=(0x1FF)^s;
	for(int i=u;;i=(i-1)&u){
		int v=i^s;
		g[v][t]=0;
		if(!i) break;
	}
}
int ask(int S){
	int s=(S>>9),t=(S&(0x1FF)),res=0;
	for(int i=t;;i=(i-1)&t){
		res=max(res,g[s][i]);
		if(!i) break;
	}
	return res;
}
void cdq(int tl,int tr){
	if(tl==tr) return ;
	int tm=(tl+tr)>>1;
	cdq(tl,tm);
	sort(a+tl,a+tm+1,cmp1);
	sort(a+tm+1,a+tr+1,cmp1);
	int l=tl;
	for(int i=tm+1;i<=tr;i++){
		while(l<=tm&&a[l].sum>=a[i].sum-w) add(a[l].s,f[a[l].id]),l++;
		f[a[i].id]=max(f[a[i].id],ask(a[i].s)+a[i].v);
	}
	while(l>tl) l--,del(a[l].s);
	sort(a+tl,a+tr+1,cmp2);
	cdq(tm+1,tr);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>w;
    for(int i=1;i<=n;i++)
    	cin>>b[i];
    for(int i=1;i<=m;i++){
    	int len;
    	cin>>a[i].v>>len;
    	a[i].id=i;
    	for(int j=1;j<=len;j++){
    		int x; cin>>x;
    		a[i].s|=(1<<(x-1));
    		a[i].sum+=b[x];
    	}
    	f[i]=a[i].v;
    }
    cdq(1,m);
    for(int i=1;i<=m;i++)
    	ans=max(ans,f[i]);
    cout<<ans;
	return 0;
}
```
