## 题意
有 $m$ 条弦，一条弦可以抽象为一个二元组 $(u,v)$，你可以进行任意次切割操作，一次切割操作你将选择两个下标 $i$ 和 $j$ 满足 $i,j \in [1,n]$，然后所有满足 $u>i,v<j$ 的弦 $(u,v)$ 都将被破坏，同时你将付出 $a_i \times b_j$ 的代价。求破坏所有弦的最小代价和。

数据范围：$1 \leq n,m \leq 3\times 10^5$，$2 \leq u \leq n$，$1 \leq v \leq n-1$，$1 \leq a_i,b_i \leq 10^6$。

## 题解

斜率优化好题，斜率优化的一些细节都有所体现。

### 基本思想：

注意到如果有两个弦左右端点是“交错”的，那么一定有删掉其中某个另一个也会删掉。准确地讲，两个弦如果 $u < u'$ 但 $v' \leq v$，或者 $u=u'$ 但 $v'\leq v$，则删掉第一个（$(u,v)$）的同时可以删掉第二个，那么第二个就没有保留的必要。最后需要保留下来的弦是 $u,v$ 都单调递增的。

### $n,m \leq 10^3$ 做法

我们先预处理出有必要考虑的弦，可以按 $u$ 排序，保留每个 $u$ 有最大 $v$ 的那个弦，然后删去其他的弦，进而删去 $v$ 不增的。

之后考虑 dp。

设 $f_i$ 表示删除前 $i$ 根弦（删去后且保持排序）所需要的最小代价，转移显然：

$$f_i=\min^{i-1}_{j=0} f_j+\min_{k=1}^{u_{j+1}-1} a_j\times \min_{k=v_i+1}^{n} b_k$$

预处理 $a,b$ 的前后缀和可以做到 $O(m^2)$，可以通过 Sub1-6。

### 正解

稍微变化一下式子（用 $m1$ 表示 $a$ 的前缀和，用 $m2$ 表示 $b$ 的后缀和）：

$$f_j=f_i-m1_{u_{j+1}-1} \times m2_{v_i+1}$$

发现这是斜率优化的经典形式。

取 $f_j$ 为纵坐标，$-m1_{u_{j+1}-1}$ 为横坐标，$m2_{v_i+1}$ 单增符合上凸性可以直接单调队列无需二分。

注意进出队列时特判一下斜率不存在的情况，就算化为乘法判断也需要。

时间复杂度 $O(m\log m)$。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long 
#define ft first
#define sd second
using namespace std;
int n,m;
int min1[300005];
int min2[300005];
pair<int,int>pr[300005];
vector<int>xl,xl1;
int f[300005];
int dl[300005];
int a[300005];
int b[300005];
pair<int,int>np[300005];
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m;
	min1[0]=1e9;
	for(int i=1;i<=n;++i)cin>>a[i],min1[i]=min(min1[i-1],a[i]);
	for(int i=1;i<=n;++i)cin>>b[i];
	min2[n+1]=1e9;
	for(int i=n;i;--i)min2[i]=min(min2[i+1],b[i]);
	for(int i=1;i<=m;++i)cin>>pr[i].ft>>pr[i].sd;
	sort(pr+1,pr+m+1);
	int last=0;
	for(int i=1;i<=m;++i){
		if(pr[i+1].ft!=pr[i].ft){
			last=pr[i].ft;
			xl.push_back(i);
		}
	}
	xl1.push_back(0);
	for(int i=0;i<xl.size();++i){
		if(i and pr[xl[i]].sd<=pr[xl1[xl1.size()-1]].sd)continue;
		xl1.push_back(xl[i]);
	}
	sort(xl1.begin(),xl1.end());
	int l=1,r=0;
	dl[++r]=0;
	for(int i=1;i<xl1.size();++i)
		np[i]=pr[xl1[i]];
	for(int i=1;i<xl1.size();++i){
		while(l<r and (f[dl[l+1]]-f[dl[l]])<\
			min2[np[i].sd+1]*(-min1[np[dl[l+1]+1].ft-1]+min1[np[dl[l]+1].ft-1]))++l;
		f[i]=f[dl[l]]+min1[np[dl[l]+1].ft-1]*min2[np[i].sd+1];
		while(l<r and (-min1[np[dl[r]+1].ft-1]+min1[np[dl[r-1]+1].ft-1])==0)--r;//特判
		while(l<r and (f[i]-f[dl[r]])*(-min1[np[dl[r]+1].ft-1]+min1[np[dl[r-1]+1].ft-1])<\
				(f[dl[r]]-f[dl[r-1]])*(-min1[np[i+1].ft-1]+min1[np[dl[r]+1].ft-1]))--r;
		dl[++r]=i;
	}
	cout<<f[xl1.size()-1]<<'\n';
	return 0;
}

```
