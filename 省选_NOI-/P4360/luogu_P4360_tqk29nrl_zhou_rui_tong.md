看到题解区没有李超线段树的做法，于是写一篇题解，希望工单能通过。

## 题目大意
有 $n$ 棵树，编号为 $1$ 到 $n$，第 $i$ 棵树有重量 $w_i$ 和到第 $i+1$ 棵树的距离 $d_i$。

运输费用为路程乘重量，需将每一棵树运至锯木厂。

山脚已有一个锯木厂,在山路上可以再建两个锯木厂，木材只能向山下运输，求最小运输总费用。

## 分析
注意以下 $w,d$ 的定义略有不同。

首先贪心地想到山路上的锯木厂一定是建在某一棵树的位置上，因为若在两树之间，上面的木头要运更远，下面的木头又不能运上去，不优。

发现山路上只有两个锯木厂，不妨分开考虑。

设 $h_i$ 为山路上只设一个锯木厂，且设在位置 $i$ 的花费，不用动态规划转移，可以直接算。$h_i$ 就是 $i+1$ 到 $n$ 运至山脚的花费与 $1$ 到 $i$ 运至 $i$ 的花费相加。

运算方法也很简单，先算出全部运到山脚的花费 $h_0$，显然答案是多算了的，因为 $1$ 到 $i$ 只需运至 $i$，却算到了山脚，多出的费用是 $1$ 到 $i$ 的重量和乘 $i$ 到山脚的距离。

定义 $w_i$ 为 $1$ 到 $i$ 的重量和，$d_i$ 为 $i$ 到山脚的距离。那么 $h_i=h_0-w_i \times d_i$。

算出了建一个锯木厂的花费，考虑用 $h$ 去转移 $f$，定义 $f_i$ 为山路上设两个锯木厂，且第二个锯木厂设在位置 $i$ 的花费。

先推导朴素转移。

考虑 $h_j$ 怎么更新 $f_i$。

首先，$i+1$ 到 $n$ 的运输费用不会有任何改变，而 $1$ 到 $i$ 从运到 $j$ 变为运到 $i$，多运的路程为 $i$ 到 $j$ 的距离，即 $d_i-d_j$。和 $h_i=h_0-w_i \times d_i$ 一样的思路，$f_i=h_j-w_i \times (d_i-d_j)$。

于是平方的转移得到了，进一步优化。

将式子展开 $f_i=h_j-w_i \times d_i+w_i \times d_j$。

整理 $f_i=(-w_i \times d_i)+(h_j+w_i \times d_j)$。

观察 $h_j+w_i \times d_j$，可以将 $d_j$ 看为斜率，$h_j$ 看为截距。于是每一个 $j$ 都可以看作一条直线 $y=d_j \times x+h_j$。为了让费用最小，$h_j+w_i \times d_j$ 也需最小，也就是查询在 $x=w_i$ 上的所有直线的最小值，用李超线段树就可以找到直线 $x=w_i$ 上 $y$ 最小的编号 $S$，那么 $f_i=-w_i \times d_i+h_S+w_i \times d_S$。

运算中 $f_i$ 可以与 $f_{i+1}$ 再取一遍最小值，这样 $f_1$ 即为答案。

:::info[实现细节]
1. 不要将李超线段树的横坐标范围直接定为 $w$ 的值域，要离散化，范围缩小至 $n$，不过 $w$ 严格不降，所以无需排序。
2. 李超线段树加直线是要比较实际值，而中点比较则为区间中的的实际值，不是两端点实际值的平均值。
:::

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll oo=1e15;
int n,s[80005],S;
ll d[20005],w[20005],h[20005],f[20005];
bool better(int x,int i,int j){
	if(i==0||j==0)return i>0;
	return d[i]*x+h[i]<d[j]*x+h[j];
}
void add(int x,int l,int r,int i){
	if(s[x]==0){
		s[x]=i;
		return ;
	}
	int m=(l+r)>>1;
	if(better(w[m],i,s[x]))swap(i,s[x]);
	if(l==r)return ;
	if(better(w[l],i,s[x]))add(x*2,l,m,i);
	if(better(w[r],i,s[x]))add(x*2+1,m+1,r,i);
	return ;
}
void ans(int x,int l,int r,int q){
	if(better(w[q],s[x],S))S=s[x];
	if(l==r)return ;
	int m=(l+r)>>1;
	if(q<=m)ans(x*2,l,m,q);
	else ans(x*2+1,m+1,r,q);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>w[i]>>d[i];
		w[i]=w[i-1]+w[i];
	}
	for(int i=n;i>=1;i--){
		d[i]=d[i+1]+d[i];
		h[0]=h[0]+(w[i]-w[i-1])*d[i];
	}
	for(int i=1;i<=n;i++)h[i]=h[0]-w[i]*d[i];
	f[n+1]=oo;
	for(int i=n;i>=1;i--){
		f[i]=f[i+1];
		S=0;
		ans(1,1,n,i);
		if(S!=0)f[i]=min(f[i],-w[i]*d[i]+h[S]+w[i]*d[S]);
		add(1,1,n,i);
	}
	cout<<f[1];
	return 0;
}
```
