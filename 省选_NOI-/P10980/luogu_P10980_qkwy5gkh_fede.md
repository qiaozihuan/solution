# 正文

## 分析

> ###### 题意
> 
> - $n$ 个任务必须按顺序分成若干连续批次；
> 
> - 每批开始前需要启动时间 $s$，同一批任务同时完成，完成时刻 $=$ 之前累计总时间 $+$ 本次启动 $s$ $+$ 本批任务总加工时间；
> 
> - 第 $i$ 个任务费用 $=$ 它的完成时刻 $\times$ 费用系数 $C_i$，求总费用最小值。

先定义两个前缀和数组：

- $sumT_i = T_1+T_2+\dots+T_i$：前 $i$ 个任务总加工时间；
- $sumC_i = C_1+C_2+\dots+C_i$：前 $i$ 个任务总费用系数。

我们考虑费用提前计算。   
如果直接定义 $dp_i$ 为前 $i$ 个任务的最小费用，转移时会遇到一个麻烦：每开新批次加的启动时间 $s$，会让后面所有任务的完成时刻都延后 $s$，如果我们要记录"已经开了多少批"就会变成二维 DP。

费用提前计算可以完美解决这个问题：当我们决定在 $j$ 之后开新批次时，这个启动时间 $s$ 会影响所有 $j$ 之后的任务（不管后面怎么分组），所以我们不用等到后面任务结算时再加，直接在开批的时候一次性把 $s$ 对所有后续任务的费用算进去：

> $s$ 带来的总增量 $= s \times$（$j$ 之后所有任务的费用系数和）$= s\times(sumC_n-sumC_j)$。

## 思路

### DP转移方程

定义 $dp_i$ 为处理完前 $i$ 个任务的最小总费用（包含所有启动时间对后续任务的提前计费）。枚举最后一批的起点 $j+1$，则：

$$
dp_i = \min_{0\le j<i}\left\{ dp_j + sumT_i\cdot(sumC_i-sumC_j) + s\cdot(sumC_n-sumC_j) \right\}
$$

- $dp_j$：前 $j$ 个任务的最小费用；
- $sumT_i\cdot(sumC_i-sumC_j)$：本批加工时间带来的费用（这批任务的完成时刻包含这段加工时间）；
- $s\cdot(sumC_n-sumC_j)$：本批启动时间 $s$ 对所有 $j$ 之后任务的总费用增量（提前计算）。

初始状态：$dp_0=0$（$0$ 个任务费用为 $0$），最终答案为 $dp_n$。

~~式子很不好看~~，我们把和 $j$ 无关的项提出来，就可以把方程整理成直线斜截式 $y=kx+b$ 的形状：
展开转移式：

$$
dp_i = \min_j\left\{ dp_j - sumC_j\cdot(sumT_i+s) \right\} + sumT_i\cdot sumC_i + s\cdot sumC_n
$$

对每个固定的决策点 $j$，我们把它看作平面上的一条直线：

|符号| 对应表达式| 含义|
| - | - | - |
|直线斜率 $k_j$ | $-sumC_j$ | 和 $i$ 无关，只由 $j$ 决定 |
|直线截距 $b_j$ | $dp_j$ | 和 $i$ 无关，只由 $j$ 决定 |
|查询横坐标 $x_i$ | $sumT_i+s$ | 对每个 $i$ 固定|
|直线在 $x_i$ 处的纵坐标 $y$ | $k_j x_i + b_j = dp_j-sumC_j\cdot(sumT_i+s)$ | 就是 $\min$ 里面的部分|

于是计算 $dp_i$ 的过程变成：

1. 查询当前所有直线在 $x=x_i$ 处的最小纵坐标值 $y_{min}$；
2. $dp_i = y_{min} + sumT_i\cdot sumC_i + s\cdot sumC_n$；
3. 把新的决策点 $i$ 对应的直线 $y=(-sumC_i)x + dp_i$ 插入平面，供后续查询使用。

这个时候我们引入李超线段树。

1. 线段树每个节点代表横坐标上的一个区间 $[l,r]$，每个节点只存一条直线：这条直线是在该区间中点 $mid$ 处取值最优（最小）的直线；
2. 插入新直线时：
   - 比较新直线和节点原有直线在区间中点 $mid$ 处的 $y$ 值，把中点处更优的直线留在当前节点；
   - 另一条没被留下的直线，如果它在左端点更优，就递归插入左子树；如果在右端点更优，就递归插入右子树（说明交点在某一侧，在那一侧它可能成为最优直线）；
3. 查询 $x$ 处最值时：从根节点走到 $x$ 对应的叶子节点，把路径上所有节点存的直线在 $x$ 处的 $y$ 值全部取一遍 $\min$，就是答案。

这个过程保证了：任何一个 $x$ 处的最优直线，一定会出现在根到叶子路径上的某个节点里，所以不会漏算。

## 代码

李超线段树使用动态开点即可。  

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
typedef pair<int,int> pii;
const int N=2e6+10;
const int M=1e3+10;
const int mod=1e9+7;
const int inf=1e18;
const int L=-1e8;
const int R=1e8;
inline int mm(int X,int MOD=mod){
	return (X%MOD+MOD)%MOD;
}
struct Line{
	int k,b;
	Line(int k=0,int b=inf):k(k),b(b){}
	int get(int x){
		return k*x+b;
	}
};
int tot,root;
struct node{
	Line line;
	int ls,rs;
}tr[N<<2];
int n,s;
int T[N],C[N];
int sumT[N],sumC[N],dp[N];
int new_node(){
    tot++;
    tr[tot].line=Line();
    tr[tot].ls=tr[tot].rs=0;
    return tot;
}
void update(int &p,int l,int r,Line X){
	if(!p){
		p=new_node();
	}
    int mid=(l+r)>>1;
    bool L=X.get(l)<tr[p].line.get(l);
    bool flag=X.get(mid)<tr[p].line.get(mid);
    bool R=X.get(r)<tr[p].line.get(r);
    if(flag){
    	swap(tr[p].line,X); 
	}
    if(l==r){
    	return;
	} 
    if(L!=flag){
        update(tr[p].ls,l,mid,X);
    }else if(R!=flag){
        update(tr[p].rs,mid+1,r,X);
    }
    return ;
}
int query(int p,int l,int r,int X){
	if(!p){
		return inf;
	}
    int res=tr[p].line.get(X);
    if(l==r){
    	return res;
	}
    int mid=(l+r)>>1;
    if(X<=mid){
        res=min(res,query(tr[p].ls,l,mid,X));
    } else {
        res=min(res,query(tr[p].rs,mid+1,r,X));
    }
    return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>s;
	for(int i=1;i<=n;i++){
		cin>>T[i]>>C[i];
		sumT[i]=sumT[i-1]+T[i];
		sumC[i]=sumC[i-1]+C[i];
	}
	tot=0;
	root=0;
	dp[0]=0;
	update(root,L,R,Line(-sumC[0],dp[0]));
	for(int i=1;i<=n;i++){
		int x=sumT[i]+s;
		int min_y=query(root,L,R,x);
		dp[i]=min_y+sumT[i]*sumC[i]+s*sumC[n];
		update(root,L,R,Line(-sumC[i],dp[i]));
	}
	cout<<dp[n]<<endl;
	return 0;
}
```
